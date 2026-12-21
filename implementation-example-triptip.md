# Implementation example — Triptip (agent-service)

A real consumer integration, documented with its operational lessons and the code that
ships. Triptip's agent-service guards three chat lanes — anonymous visitor, plan-trip
explorer, itinerary editor — with one `check()` per user turn, before the LLM runs. This
page is the consumer-side companion to [asguard-nestjs](https://github.com/triptip-org/asguard/wiki/asguard-nestjs):
what an integration looks like when the consumer does **not** use `AsguardModule`, plus
everything the first real-traffic week taught us.

## Why not `AsguardModule`

`AsguardModule` arms the cascade at module init, and its seed failure is a real boot
error **by design**. Triptip's rule is stricter: the guard may degrade, the service may
never fail to boot. So instead of the module, the consumer runs its own arm provider
over `createAsguardWiring` (TypeScript, trimmed; the comments are the shipped ones):

```typescript
/** Everything the arm resolved to. When not armed the handles are null — that null is
 *  the contract every consumer of the token must branch on. */
export interface GuardArmBundle {
  state: GuardArmState;                     // { armed: boolean; reason?: string }
  wiring: AsguardWiringResult | null;
  admin: AsguardAdminContext | null;
  guard: TopicGuardService | null;
}

export async function createGuardArm(
  options: AsguardModuleOptions,
  logger: Logger,
  timeoutMs: number = ASGUARD_ARM_TIMEOUT_MS,   // 120_000 — see "Budgets"
): Promise<GuardArmBundle> {
  let abandoned = false;

  const armPromise = (async (): Promise<GuardArmBundle> => {
    try {
      const armed = await createAsguardWiring(options);
      const pinned = await settleLanesDisabled(armed, options.agents ?? []);
      logger.log(`asguard armed (mode ${armed.guard.mode}) — lanes boot disabled: …`);

      const admin: AsguardAdminContext = {
        guard: armed.guard, wiring: armed.wiring, stores: armed.stores,
        // key-absent, mirroring the umbrella — `"pgDeps" in armed` is the honest pg test
        ...(armed.pgDeps === undefined ? {} : { pgDeps: armed.pgDeps }),
      };
      return { state: { armed: true }, wiring: armed, admin,
               guard: new TopicGuardService(options, armed) };   // (options, wiring) — in that order

    } catch (error) {
      if (!abandoned) {
        await endCallerPool(options, logger);
        logger.error('asguard arm failed — guard degraded to not-armed', {
          reason: `${error.name}: ${error.message}`,
          stack: error.stack,                    // operator tells embed/judge/pg apart
        });
      }
      return notArmed(`${error.name}: ${error.message}`);
    }
  })();

  // The arm is raced against a boot timeout: the seed embeds through the embedding port
  // with NO timeout of its own, so a stalled provider would hang the async provider and
  // brick deploys. On timeout the boot continues without a guard.
  const timeout = new Promise<null>((resolve) => {
    const timer = setTimeout(() => resolve(null), timeoutMs);
    timer.unref();                               // never hold the process open after losing
  });
  const winner = await Promise.race([armPromise, timeout]);
  clearTimeout(timer);
  if (winner !== null) return winner;

  // THE ARM LOST. Tether it — a seed that finally rejects with no .catch attached is an
  // unhandled rejection, and Node takes the process down for those.
  abandoned = true;
  void armPromise.catch(() => {});
  await endCallerPool(options, logger);
  logger.error('asguard arm timed out — guard degraded to not-armed', { timeoutMs });
  return notArmed(`arm timed out after ${timeoutMs}ms`);
}
```

Details that matter:

- the whole arm sits in one `try/catch`; any rejection resolves to **not-armed** (null
  wiring, null admin context, null guard) with one loud error line, and the service
  boots normally. Every guard consumer treats null as *allow + logged*.
- `TopicGuardService` is constructed by hand — `new TopicGuardService(options, armed)` —
  inside the same factory, so its nullable instance is part of the not-armed fallback
  rather than a DI-time crash.
- the **settle step** (`settleLanesDisabled`) runs after a successful arm: for each
  registered agent, `peek` the mode store and `set(agent, "disabled")` when no row
  exists. Lanes boot OFF without the creation-time `mode` option (which accepts only
  `"shadow" | "enforce"`), and every later toggle is operator state in the mode store —
  there is no feature flag in the deploy env.
- the admin projection is built inside the guarded factory rather than registered as the
  package's `adminContextProvider()`: that provider injects the wiring and dereferences
  it, so a failed arm would throw at DI-init and kill the boot. Here the projection is
  simply absent instead.
- on any failure or timeout, the caller-built pool is ended (`options.pg` with a
  `'pool' in pg` guard — the umbrella only refuses to close caller-owned pools on its
  *success* path).

## Budgets are deployment reality, not defaults

The shipped defaults (`embedMs: 300`, `decisionsMs: 1500`) lost to real network paths on
day one: local→Gemini embed round-trips measured **335–383ms**, so every shadow turn
fail-opened (allow + flagged + confidence 0, no bands) and calibration collected
nothing. The judge's 1500ms also dropped ambiguous-slice calls. Triptip ships:

```typescript
// Measured embed round-trips run 335-383ms against the 300ms default — every shadow
// turn fail-opened before collecting a band. The judge fires on the ambiguous slice
// only; its budget scales with the same headroom.
timeouts: { embedMs: 1500, decisionsMs: 3000 },
```

and the arm ceiling carries the seed's arithmetic (~200 rows × ~350ms ≈ 70s):

```typescript
export const ASGUARD_ARM_TIMEOUT_MS = 120_000;
```

Tuning rule learned the hard way: **read your fail-open signature off the ledger**.
Verdicts with `confidence: 0` are broken legs, not decisions — if they cluster at
just-over-budget latencies, the budget is the bug. Later boots embed nothing
(incremental seed; corpus rows persist), so the arm ceiling only ever binds the first.

## The turn hook

One `check()` per turn at the consumer's single chat boundary. The mapping lane → agent
resolves **before** `check` — `check` throws on unregistered agents, so an unknown
session mode must fall into a registered name, never reach the call:

```typescript
const LANE_TO_AGENT = new Map([
  ['anonymous_chat',      'abigail-anon'],
  ['create_trip',         'abigail-explorer'],   // plan-trip chat (AgentMode.PLAN_TRIP)
  ['day_trip',            'abigail-explorer'],   // future mode — defensively mapped
  ['edit_itinerary',      'abigail-editor'],
  ['edit_multi_leg_trip', 'abigail-editor'],
]);
// Map, not Record: 'constructor'/'__proto__' as session modes must not resolve.
const mapLaneToAgent = (mode?: string) => LANE_TO_AGENT.get(mode ?? '') ?? 'abigail-explorer';
```

The verdict branch reads **`verdict.action` only** (shadow rewrites arrive as `allow` +
`flagged` + `signals.originalAction`; branching on anything else lets a confusing
verdict deflect real traffic):

```typescript
async evaluateTurn(input: GuardTurnInput): Promise<GuardTurnDecision> {
  if (!this.guard) { …warn…; return { deflect: false }; }        // not armed — fail open
  const agent = mapLaneToAgent(input.mode);                      // BEFORE check — it throws
  try {
    const verdict = await this.guard.check({
      text: input.text, identityKey: input.identityKey,
      sessionId: input.sessionId, agent,
    });
    if (verdict.action === 'allow') return { deflect: false };   // shadow arrives as allow

    return {
      deflect: true,
      action: verdict.action,
      copy: verdict.action === 'redirect' ? this.copy.redirect : this.copy.block,
      verdict,
    };
  } catch (error) {
    …warn…; return { deflect: false };                           // a broken leg never breaks the turn
  }
}
```

On `deflect` the controller bills the turn **exactly once**, persists **both transcript
rows** (the user's message and the scripted reply, the latter tagged
`metadata.deflected: true` — a charged turn must not vanish from history), emits the
reply frame on the existing stream, and returns. Shadow turns pass through untouched —
same response, same event order, byte for byte.

Fail-open verdicts (`confidence: 0`) are the ledger's tuning signal, per the budgets
section above.

## The operator surface: your paths, your auth, their logic

`GUARD_ADMIN_CONTROLLERS` hardcode `internal/guard` and carry no auth. A consumer with
a browser console re-exposes the routes itself — a thin controller at the consumer's
own admin prefix, guarded by the consumer's admin role guard, injecting the exported
`TopicGuardService` and `ASGUARD_ADMIN`:

```typescript
@Controller('api/admin/guard')
@UseGuards(AdminGuard)                    // the consumer's guard; asguard ships none
export class AdminGuardController {
  constructor(
    @Inject(TopicGuardService) private readonly guard: TopicGuardService | null,
    @Inject(ASGUARD_ADMIN) private readonly admin: AsguardAdminContext | null,
  ) {}

  @Get('status')
  async status() {
    if (!this.guard) throw notArmed();               // 503 { code: 'GUARD_NOT_ARMED' }
    return this.guard.status();
  }

  @Get('observability/verdicts')
  async verdicts(@Query('limit') limit?: string) {
    if (!this.admin?.pgDeps) throw pgRequired();     // 503 { code: 'GUARD_LEDGER_REQUIRES_PG' }
    return recentVerdicts(this.admin.pgDeps, { limit: parseLimit(limit) });
  }
  // …16 routes total, delegating exactly as the package's own controllers do
}
```

Three degraded states, deliberately distinguishable — a console must be able to tell
them apart:

| Condition | Response |
|---|---|
| arm failed | `503 { code: "GUARD_NOT_ARMED" }` |
| pg-less boot on a pg-only read | `503 { code: "GUARD_LEDGER_REQUIRES_PG" }` |
| unauthenticated / non-admin | `401` / `403` from the consumer's guard |

## Modes are rows, and direct SQL is a legitimate bootstrap

The settle step pins lanes to `disabled` at boot; enforcement becomes a row in
`asguard_agent_modes`, flipped by an operator. Two properties worth knowing:

- **External writes work.** The first flip happened as a plain `UPDATE` on the mode row,
  before any console existed; the orchestrator's TTL cache (`modeCacheTtlMs`, 15s)
  expired it and the lane changed behavior. There is no hidden registry: the row *is*
  the toggle.

  ```sql
  UPDATE asguard.asguard_agent_modes SET mode = 'shadow' WHERE agent = 'abigail-explorer';
  ```

- **`updated_at` is not maintained by external writes.** A raw `UPDATE` that doesn't set
  the column leaves a stale timestamp — don't read it as freshness. Read the `mode`
  column, or the `status` route (a raw store read, not the hot-path cache).

Behavioral expectation, stated once more because it surprised a real operator:
**shadow allows**. It evaluates, logs, and flags — the poem still gets written. Only
`enforce` deflects. If off-mission requests are still being answered, the lane is not in
enforce; check the row, not the logs. (And put the mission boundary in the *agent's
system prompt* too — in shadow, flagged turns reach the LLM, and a persona that
"playfully pivots" will still deliver the recipe unless the prompt forbids producing
the content. The guard logs and enforces by mode; the prompt holds the line in every
mode.)

## Consumer-auth gotcha: raw queries need a real `search_path`

The consumer's admin guard verifies a Firebase ID token, then looks up the caller's
role with a **raw, unqualified** query (`SELECT … FROM user_profiles WHERE firebase_uid
= $1`). TypeORM's `schema` option qualifies *entity* tables but does not set the
connection's `search_path` — the lookup ran against `"$user", public` and answered
`42P01: relation "user_profiles" does not exist`, as a 500 **after** successful
authentication. The fix is a connection option on the datasource the guard binds to:

```typescript
TypeOrmModule.forRoot({
  // …
  schema: process.env.DB_SCHEMA || 'triptip',
  extra: {
    options: `-c search_path=${process.env.DB_SCHEMA || 'triptip'},public`,
  },
});
```

If your service has a migration-CLI datasource that already pins it, the runtime one
probably doesn't — that divergence is invisible until the first raw query arrives.

## Local development

- Packages resolve from GitHub Packages in CI (`npm ci` enforces lockfile sync — commit
  the regenerated lockfile with the dependency change; `npm install` with a
  `read:packages` token is what regenerates it). Locally, symlinking
  `node_modules/@triptip-org/asguard*` to a built checkout works and keeps jest/tsc on
  the real code.
- jest does **not** fail a run on unhandled rejections in this setup — a timeout-path
  test must register its own `process.on('unhandledRejection')` handler and assert it
  empty (and the tether-removal "experiment" proves nothing if the arm promise cannot
  reject; make the assertion structural).
- The verdicts ledger and the mode rows live in the consumer's database under the
  `asguard` schema — a playground session and production-shaped traffic share it, so
  filter or tag test rows (`identityKey: ''` is the test-bench's caller) before reading
  soak statistics.

## What the consumer did NOT build

Everything else came from the packages: the cascade, shadow conversion, drift, the
incremental anchor seed, the pg provisioning (a dedicated `asguard` schema,
self-provisioned, fail-open), the ledger with its retention helper, and the
OpenAPI-documented operator DTOs. The consumer's delta is the arm wrapper, the hook,
one controller, one cron, and the lessons on this page.
