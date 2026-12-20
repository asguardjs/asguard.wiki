# Implementation example — Triptip (agent-service)

A real consumer integration, documented with its operational lessons. Triptip's
agent-service guards three chat lanes — anonymous visitor, plan-trip explorer,
itinerary editor — with one `check()` per user turn, before the LLM runs. This
page is the consumer-side companion to [asguard-nestjs](https://github.com/triptip-org/asguard/wiki/asguard-nestjs):
what an integration looks like when the consumer does **not** use `AsguardModule`,
plus everything the first real-traffic week taught us.

## Why not `AsguardModule`

`AsguardModule` arms the cascade at module init, and its seed failure is a real
boot error **by design**. Triptip's rule is stricter: the guard may degrade, the
service may never fail to boot. So instead of the module, the consumer runs its
own arm provider over `createAsguardWiring`:

- the whole arm sits in a `try/catch`; any rejection (missing key, seed error)
  resolves to **not-armed** — null wiring, null admin context, null guard — with
  one loud error line, and the service boots normally. Every guard consumer
  treats null as *allow + logged*.
- the arm is raced against a boot timeout (`120s`). The seed embeds through the
  embedding port with **no timeout of its own** — the `timeouts` budgets bound
  the check-time legs only — so a stalled provider would otherwise hang the
  async provider and brick deploys. On timeout: not-armed, the caller-built pool
  is ended, and the losing promise is tethered (`void armPromise.catch(() => {})`)
  so its eventual settlement can never surface as an unhandled rejection.
- a **settle step** runs after a successful arm: for each registered agent,
  `peek` the mode store and `set(agent, "disabled")` when no row exists. Lanes
  therefore boot OFF without using the creation-time `mode` option (which
  accepts only `"shadow" | "enforce"`), and every later toggle is operator
  state in the mode store — there is no feature flag in the deploy env.
- `TopicGuardService` is constructed by hand — `new TopicGuardService(options,
  armed)` — inside the same factory, so its nullable instance is part of the
  not-armed fallback rather than a DI-time crash. The consumer registers its own
  operator controller (see below) instead of `GUARD_ADMIN_CONTROLLERS`.

## Budgets are deployment reality, not defaults

The shipped defaults (`embedMs: 300`, `decisionsMs: 1500`) lost to real network
paths on day one: local→Gemini embed round-trips measured **335–383ms**, so
every shadow turn fail-opened (allow + flagged + confidence 0, no bands) and
calibration collected nothing. The judge's 1500ms also dropped ambiguous-slice
calls. Triptip ships `timeouts: { embedMs: 1500, decisionsMs: 3000 }`.

Tuning rule learned the hard way: **read your fail-open signature off the
ledger**. Verdicts with `confidence: 0` are broken legs, not decisions — if
they cluster at just-over-budget latencies, the budget is the bug. And size the
arm ceiling to the seed's arithmetic: first boot embeds the whole corpus
through the same unbounded port (~200 rows × ~350ms ≈ 70s), hence the 120s
race. Later boots embed nothing (incremental seed; corpus rows persist).

## The turn hook

One `check()` per turn at the consumer's single chat boundary. The mapping
lane → agent resolves **before** `check` — `check` throws on unregistered
agents, so an unknown session mode must fall into a registered name, never
reach the call. The verdict branch reads **`verdict.action` only** (shadow
rewrites arrive as `allow` + `flagged` + `signals.originalAction`; branching on
anything else lets a confusing verdict deflect real traffic):

- `allow` → pass through; the surrounding turn flow is untouched, byte for byte.
- `redirect` / `block` (enforce) → the scripted reply replaces the LLM: bill the
  turn exactly once, **persist both transcript rows** (the user's message and
  the scripted reply, tagged so resume/analytics can tell a deflection from an
  answer — a charged turn must not vanish from history), emit the reply frame
  on the existing stream, and return.
- not-armed / thrown `check` → `allow` + one warn. Never rethrow into the turn.

Fail-open verdicts (`confidence: 0`) are the ledger's tuning signal, per the
budgets section above.

## The operator surface: your paths, your auth, their logic

`GUARD_ADMIN_CONTROLLERS` hardcode `internal/guard` and carry no auth. A
consumer with a browser console re-exposes the routes itself: a thin controller
at the consumer's own admin prefix (`api/admin/guard/*` in Triptip), guarded by
the consumer's admin role guard, injecting the exported `TopicGuardService` and
`ASGUARD_ADMIN` and mirroring the package controllers' delegation verbatim.
Three degraded states, deliberately distinguishable — a console must be able to
tell them apart:

| Condition | Response |
|---|---|
| arm failed | `503 { code: "GUARD_NOT_ARMED" }` |
| pg-less boot on a pg-only read | `503 { code: "GUARD_LEDGER_REQUIRES_PG" }` |
| unauthenticated / non-admin | `401` / `403` from the consumer's guard |

## Modes are rows, and direct SQL is a legitimate bootstrap

The settle step pins lanes to `disabled` at boot; enforcement becomes a row in
`asguard_agent_modes`, flipped by an operator. Two properties worth knowing:

- **External writes work.** The first flip happened as a plain `UPDATE` on the
  mode row, before any console existed; the orchestrator's TTL cache
  (`modeCacheTtlMs`, 15s) expired it and the lane changed behavior. There is no
  hidden registry: the row *is* the toggle.
- **`updated_at` is not maintained by external writes.** A raw `UPDATE` that
  doesn't set the column leaves a stale timestamp — don't read it as freshness.
  Read the `mode` column, or the `status` route (a raw store read, not the
  hot-path cache).

Behavioral expectation, stated once more because it surprised a real operator:
**shadow allows**. It evaluates, logs, and flags — the poem still gets written.
Only `enforce` deflects. If off-mission requests are still being answered, the
lane is not in enforce; check the row, not the logs.

## Consumer-auth gotcha: raw queries need a real `search_path`

The consumer's admin guard verifies a Firebase ID token, then looks up the
caller's role with a **raw, unqualified** query (`SELECT … FROM user_profiles
WHERE firebase_uid = $1`). TypeORM's `schema` option qualifies *entity* tables
but does not set the connection's `search_path` — the lookup ran against
`"$user", public` and answered `42P01: relation "user_profiles" does not
exist`, as a 500 **after** successful authentication. The fix is a connection
option on the datasource the guard binds to:
`extra: { options: "-c search_path=<schema>,public" }`. If your service has a
migration-CLI datasource that already pins it, the runtime one probably doesn't
— that divergence is invisible until the first raw query arrives.

## Local development

- Packages resolve from GitHub Packages in CI (`npm ci` enforces lockfile sync —
  commit the regenerated lockfile with the dependency change; `npm install`
  with a `read:packages` token is what regenerates it). Locally, symlinking
  `node_modules/@triptip-org/asguard*` to a built checkout works and keeps
  jest/tsc on the real code.
- jest does **not** fail a run on unhandled rejections in this setup — a
  timeout-path test must register its own `process.on('unhandledRejection')`
  handler and assert it empty (and the tether-removal "experiment" proves
  nothing if the arm promise cannot reject; make the assertion structural).
- The verdicts ledger and the mode rows live in the consumer's database under
  the `asguard` schema — a playground session and production-shaped traffic
  share it, so filter or tag test rows (`identityKey: ''` is the test-bench's
  caller) before reading soak statistics.

## What the consumer did NOT build

Everything else came from the packages: the cascade, shadow conversion, drift,
the incremental anchor seed, the pg provisioning (a dedicated `asguard` schema,
self-provisioned, fail-open), the ledger with its retention helper, and the
OpenAPI-documented operator DTOs. The consumer's delta is the arm wrapper, the
hook, one controller, one cron, and the lessons on this page.
