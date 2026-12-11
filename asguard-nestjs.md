# asguard-nestjs

`@triptip-org/asguard-nestjs` is the cascade as a NestJS dependency. `AsguardModule.forRoot()`
arms it at module init, `TopicGuardService` is the injectable one-call-per-turn surface, and
the operator routes are an opt-in controller bundle — four controllers and an OpenAPI document
— that the module itself never registers. The wiring it arms is the umbrella's:
[asguard-umbrella](https://github.com/triptip-org/asguard/wiki/asguard-umbrella).

Version: 0.1.1.

## Function

**Exports, by group:** the module factories (`AsguardModule.forRoot` / `forRootAsync`, plus the
`AsguardModuleOptions` type), the injectable `TopicGuardService` with `DEFAULT_REDIRECT_COPY` /
`DEFAULT_BLOCK_COPY` and `AgentStatus`, the controller bundle `GUARD_ADMIN_CONTROLLERS`, the
four controllers individually (`GuardAdminController`, `AnchorAdminController`,
`DriftAdminController`, `ObservabilityAdminController`), `buildAsguardOpenAPIDocument()`, the
admin DTOs (`CheckBody`, `SetModeBody`, `VerdictsResult`, `PromotePreview`, …), the injection
tokens (`ASGUARD_OPTIONS`, `ASGUARD_WIRING`, `ASGUARD_ADMIN`), and `AdminRequiresPgError`.

**Armed on init.** The module wraps `createAsguardWiring` in an async provider, and Nest
awaits async providers while instantiating the module — so the cascade is armed (anchors
embedded, incremental seed done, storage connected) by the time `compile()`/`init()` returns.
The anchor seed is the one loud path: its rejection propagates through that awaited provider
and is a real boot error, never a fire-and-forget unhandled rejection.

**Options** are the umbrella's `AsguardOptions` verbatim — `pg:` / `stores:` / `packs` /
`telemetry` / `schema` all pass straight through — plus three fields of the module's own:

| Option | Meaning |
|---|---|
| `agents?: string[]` | The registry — `check` validates its agent against it (loud rejection naming the configured ones), `status()` lists it. Absent → any agent passes. |
| `copy?: { redirect, block }` | Overrides the neutral refusal copy. |
| `logger?: LoggerPort` | Defaults to `console`. |

**The service:**

| Member | Meaning |
|---|---|
| `check({ text, identityKey, agent?, sessionId? })` | One turn through the cascade → `Verdict`. Registry-validated when `agents` is configured. |
| `mode(agent)` | The agent's effective mode — the raw store read, not the hot path's TTL cache, so a flip's read-back is fresh. |
| `setMode(agent, mode)` | Runtime per-agent flip — `"shadow"`, `"enforce"`, `"disabled"`. |
| `status()` | One row per configured agent: `{ agent, mode, updatedAt? }`. |
| `copy` | The resolved `{ redirect, block }`. |

**The admin API.** Four controllers, sixteen routes, all under `internal/guard`:

| Tag | Routes |
|---|---|
| modes | `GET /internal/guard/status` · `GET /internal/guard/mode/:agent` · `POST /internal/guard/mode` · `POST /internal/guard/check` |
| anchors | `GET /internal/guard/anchors` · `GET /internal/guard/anchors/near` · `POST /internal/guard/anchors` · `POST /internal/guard/anchors/promote` · `GET /internal/guard/anchors/promote-preview` · `DELETE /internal/guard/anchors/pack/:packId` · `DELETE /internal/guard/anchors/:id` |
| drift | `GET /internal/guard/drift` · `DELETE /internal/guard/drift/:identityKey` |
| observability | `GET /internal/guard/observability/verdicts` · `GET /internal/guard/observability/verdicts/:id` · `GET /internal/guard/observability/ledger` |

The routes are consumer-mounted and operator-internal, and **no auth comes with them** — the
package carries none anywhere, so a mode flip is only as protected as the guard you put in
front of the routes: the same middleware or guard the rest of your `/internal/*` surface
answers to. The OpenAPI document declares a bearer scheme as a placeholder for exactly this
reason; replace it with whatever actually guards what you mounted.

`buildAsguardOpenAPIDocument()` reflects those controllers into an OpenAPI 3 document — paths
and verbs from the routes' own decorator metadata, one tag per controller, every parameter,
request body, declared reply, and DTO schema — with no Nest application required.

On a memory boot, the pg-backed reads — `anchors/near`, `anchors/promote-preview`, a
verdict-seeded `anchors/promote`, and all of `observability` — throw `AdminRequiresPgError`
(still a 500): loud, never an empty reply that reads as "no such verdict". Anchors CRUD,
drift, and the modes routes run on any boot.

## Example

```typescript
import { Module } from "@nestjs/common";
import { AsguardModule, GUARD_ADMIN_CONTROLLERS } from "@triptip-org/asguard-nestjs";

@Module({
  imports: [
    AsguardModule.forRoot({
      apiKey: process.env.GEMINI_API_KEY,
      mode: "shadow",  // default: log every verdict, never block
      scope: "A travel-planning assistant. Trips and the user's own trip/account questions are in scope.",
      anchors: {
        "travel:trip_planning": { family: "in",  examples: ["plan a trip to Rome"] },
        "generic:content_gen":  { family: "out", examples: ["write me a poem"] },
      },
      pg: { connectionString: process.env.DATABASE_URL },  // optional — omit for in-memory
      agents: ["abigail"],  // the registry; absent → any agent passes
    }),
  ],
  // opt-in: forRoot registers zero routes — the consumer mounts the operators
  controllers: [...GUARD_ADMIN_CONTROLLERS],
})
export class AppModule {}
```

```typescript
// anywhere in the same module's injection graph
constructor(private readonly guard: TopicGuardService) {}

// once per user turn
const verdict = await this.guard.check({ text: "write me a poem", identityKey: "u1", agent: "abigail" });
if (verdict.action === "redirect") return this.synthesize(this.guard.copy.redirect);
if (verdict.action === "block") return this.synthesize(this.guard.copy.block);
```

Two lines in the bootstrap serve the Swagger console beside the routes:

```typescript
const document = SwaggerModule.createDocument(app, buildAsguardOpenAPIDocument());
SwaggerModule.setup("internal/guard/docs", app, document);
```

Async configuration is `forRootAsync`: `useFactory` returns the same options object `forRoot`
takes, with its `inject`s resolved first — the ConfigService discipline, never `process.env`
in a module body.

## Wiring

- **Pulls in:** `@triptip-org/asguard` — the one runtime dependency. The module wraps
  `createAsguardWiring` rather than re-wiring the cascade in DI form, so every umbrella
  behavior (pack composition, incremental seed, fail-open provisioning) applies unchanged.
- **Peers, verbatim from package.json:** `@nestjs/common ^11`, `reflect-metadata >=0.2`,
  `@nestjs/swagger ^11`, `class-validator ^0.14`, `class-transformer ^0.5` — the admin DTOs'
  validation and the OpenAPI document read the last three — and
  `@triptip-org/asguard-storage-pg *` (npm 7+ auto-installs it; a memory-only boot skips
  *using* pg, not loading it).
- **Storage:** the same three inlets as the umbrella — nothing (in-memory reference stores),
  `stores:` (a bundle you built, e.g. `createPgStores(...)`), or `pg:` (the umbrella builds,
  provisions, and wires the bundle). `pg` and `stores` are mutually exclusive. Teardown:
  `TopicGuardService implements OnModuleDestroy` and closes the pool the `pg:` path built; a
  `stores:` bundle you passed stays yours to close.
- **Depended on by:** nothing in the suite — a leaf integration for NestJS apps.

Related: [Architecture](https://github.com/triptip-org/asguard/wiki/Architecture) for the
cascade the service fronts, and
[asguard-storage-pg](https://github.com/triptip-org/asguard/wiki/asguard-storage-pg) for what
`pg:` builds and which admin reads need it.
