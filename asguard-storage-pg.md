# asguard-storage-pg

`@triptip-org/asguard-storage-pg` implements core's four storage ports on Postgres + pgvector:
the anchor corpus, per-agent modes, drift windows, and the verdicts ledger, on four tables
under a dedicated schema. It is persistence beyond process memory — anchors and drift windows
that survive a restart. It is opt-in: the umbrella defaults to core's in-memory reference
stores and nothing in the suite requires Postgres. The contracts it implements:
[Architecture](https://github.com/triptip-org/asguard/wiki/Architecture).

Version: 0.1.1.

## Function

One factory, four ports, four tables — `createPgStores(deps, opts?)` → `Promise<PgStores>`.

**`deps`** — where the connection comes from, one shape:

| Shape | Behavior |
|---|---|
| `{ connectionString }` | The factory builds the `Pool` and owns it — `statement_timeout: 5000`, ended by `close()`. Absent, non-string, or blank throws `MISSING_CREDENTIALS` at construction: the one throw the factory performs for credentials. |
| `{ pool }` | Your `Pool`, used exactly as given — never configured, never ended; `close()` resolves and leaves it open, because you may share it with other code. |

**`opts`** — every field optional:

| Option | Default | Meaning |
|---|---|---|
| `schema` | `"asguard"` | The schema the four tables live under — never `public`. Must be a plain identifier (`/^[A-Za-z_][A-Za-z0-9_]*$/`, it interpolates into statement text); anything else is a plain `Error` at construction, before any connection opens. |
| `telemetry` | `true` | The verdicts ledger. `false` withholds it entirely — no table, no index, a quiet no-op sink, and one boot line saying calibration data will not accumulate. |
| `logger` | quiet | Receives the boot-time provisioning failure and the telemetry opt-out line. Absent → both are swallowed; pass `console` in production. |
| `defaultMode` | `"shadow"` | Mode fallback for agents with no stored override. |
| `anchorFilter` | — | `{ modelVersion?, corpusVersion? }` — narrows every anchor load to the versions your legs expect. |

`PgStores` carries the four port stores plus:

| Member | Meaning |
|---|---|
| `info` | `PgStorageInfo` — `{ kind: "pg", host, port, database, schema }`, derived at construction. No user, no password: absent by shape, not redacted, so it is safe to print, log, or serialize. |
| `provision()` | Re-runs the DDL and reports `{ ok: true }` or `{ ok: false, error }` — never throws, never logs. The check-and-retry handle. |
| `runRetention({ verdictsDays = 30 })` | Deletes verdicts older than the window, returns `{ deleted }`. You schedule it; the bundle carries it so the job runs on the pool the factory built. |
| `close()` | Ends the pool only if the factory created it. |

Provisioning runs at construction and is **fail-open**: a database that is down, mid-migration,
or missing pgvector yields a working bundle that logs the failure and reports it through
`provision()` — the stores surface the real problem per operation, which is the moment an
operator is looking at the right thing. Errors are `AsguardPgError` with five codes, and only
these: `MISSING_CREDENTIALS`, `DIMENSION_MISMATCH`, `NON_UNIT_VECTOR`, `PG_UNREACHABLE`,
`PGVECTOR_MISSING` — that last one reserved, never thrown in `src`: a missing pgvector
extension surfaces as the provisioning attempt's raw pg error, not this code. Stores never
swallow and never retry.

The DDL is exported (`ANCHORS_DDL`, `VERDICTS_DDL`, …, plus per-schema builders like
`anchorsDdl(schema)`) so a consumer's migration system runs the exact statements instead of
forking the schema. It is idempotent — `IF NOT EXISTS` throughout, `CREATE EXTENSION IF NOT
EXISTS vector` first — and additive: `CREATE TABLE IF NOT EXISTS` cannot widen an existing
table, so boot also runs `ADD COLUMN IF NOT EXISTS` for newer verdicts columns.

The ledger's read side lives here too, for operator surfaces that need it without the bundle:
`ledgerStats`, `recentVerdicts`, `getVerdict`, `corpusModelVersions` — all taking the same
`{ connectionString } | { pool }` deps. No raw text in statements or rows.

## Example

Stand-alone, against a local pgvector instance:

```typescript
import { createPgStores } from "@triptip-org/asguard-storage-pg";

const stores = await createPgStores(
  { connectionString: process.env.DATABASE_URL },  // postgres://user:pass@localhost:5432/mydb
  { logger: console },                            // provisioning failures must be visible
);

console.log(stores.info);
// { kind: 'pg', host: 'localhost', port: 5432, database: 'mydb', schema: 'asguard' }

await stores.provision();                         // { ok: true } on a healthy database
await stores.runRetention({ verdictsDays: 30 });  // your cron, your schedule
await stores.close();                             // ends the pool it built
```

The umbrella passes pg options straight through, and this is the shape most deployments use:

```typescript
import { createAsguard } from "@triptip-org/asguard";

const guard = await createAsguard({
  apiKey: process.env.GEMINI_API_KEY,
  scope: "A travel-planning assistant. Trips and the user's own trip/account questions are in scope.",
  anchors: { /* cluster → family + examples */ },
  pg: { connectionString: process.env.DATABASE_URL },  // the umbrella builds, provisions, wires
  schema: "myapp_asguard",   // pg only — forwarded verbatim; omit for "asguard"
  telemetry: true,           // pg only — false withholds the verdicts ledger
});
```

Omit `pg` (and `stores`) and everything stays in memory — right for a shadow-mode start, gone
with the process. `pg` and `stores` are mutually exclusive; the umbrella throws when both
arrive. To keep the bundle's handle yourself — custom schema, retention on your schedule —
build it first and pass `stores: createPgStores(...)`, or take it back from
`createAsguardWiring`, which returns the armed `stores` (with `close()`) and the `pgDeps` it
was built from.

## Wiring

- **Pulls in:** `pg` (^8.16) and `@triptip-org/asguard-core`. Hard dependency of
  [asguard-umbrella](https://github.com/triptip-org/asguard/wiki/asguard-umbrella) — installed
  transitively by it — but *used* only when `pg` is set, and loaded lazily: a deployment that
  never passes `pg` never loads the pg stack.
- **Required by:** the pg-backed operator reads in
  [asguard-nestjs](https://github.com/triptip-org/asguard/wiki/asguard-nestjs) —
  `anchors/near`, `anchors/promote-preview`, a verdict-seeded `anchors/promote`, and all of
  `observability` throw `AdminRequiresPgError` on a boot with no pg, while anchors CRUD, drift,
  and the modes routes run on any boot. It is a declared peer of that package (npm 7+
  auto-installs it).
- **Swap-out:** any bundle implementing the same four ports, passed as `stores` — the cascade
  never learns which storage is behind it.
