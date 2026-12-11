# asguard-umbrella

`@triptip-org/asguard` is the front door. One async call, `createAsguard()`, arms the whole
cascade: the embedding and judge adapters wired in, your anchors embedded once, in-memory
stores behind the guard, calibration-pending defaults everywhere you have not overridden
them. Defaults are batteries-included and every one of them is swappable — the stores, the
thresholds, the mode, and (one level down) the providers. What it arms:
[Architecture](https://github.com/triptip-org/asguard/wiki/Architecture).

Version: 0.1.19.

## Function

| Export | What it is |
|---|---|
| `createAsguard(options)` | The front door. Resolves when the cascade is fully armed — anchors embedded, guard built. Returns `AsguardGuard`. |
| `createAsguardWiring(options)` | The same construction, returning everything it builds: `{ guard, wiring, stores, pgDeps? }`. `stores` always carries `close()` — call it on shutdown. `pgDeps` is present only when `pg` built the bundle; it may carry credentials, so never print, log, or serialize it. |
| `createAsguardFromPorts(deps)` | The ports-level factory: you bring `embedding` and `decisions`, the umbrella builds the legs, drift, sink, mode store, and the incremental `seed()`. Returns the wiring plus the effective `stores`. |

`AsguardGuard` is `{ mode, check(input) }`; `check` takes `{ text, identityKey, sessionId?,
agent? }` and returns a `Verdict`. Mode defaults to `shadow` — every verdict logged, nothing
blocked — so `flagged` plus `signals.originalAction` tell you what enforcement would have
done.

**`AsguardOptions`**

| Option | Default | Meaning |
|---|---|---|
| `apiKey` | — | Gemini API key, used by both the embedding and the judge. |
| `scope` | — | Your product mission in plain words. Feeds the judge's first question. |
| `anchors` | — | cluster → `{ family, examples }`: your scope as labeled exemplars, at least one `"in"` and one `"out"` cluster. |
| `packs` | — | Starter anchor packs, composed with `anchors` into one corpus. Seeding is incremental and pack-scoped: a version bump re-embeds only the diff and sweeps that pack's retired rows; your own `anchors` are never touched. |
| `mode` | `"shadow"` | `"shadow"` or `"enforce"`. |
| `thresholds` | `DEFAULT_CONFIG` | `{ tauPass?, tauBlock?, margin? }`. |
| `judgeBands` | 0.8 / 0.3 | `{ allow?, block? }`. |
| `timeouts` | 300 / 1500 ms | `{ embedMs?, decisionsMs? }` — provider-call budgets. |
| `stores` | in-memory | Per-field `Partial<StoresBundle>`; unset fields keep core's memory stores. Mutually exclusive with `pg` — passing both throws. |
| `pg` | — | storage-pg connection details (`{ connectionString }` or `{ pool }`). The umbrella builds, provisions and wires the bundle itself, fail-open per the storage boot contract. Loaded lazily: a deployment that never passes `pg` never loads the pg stack. |
| `telemetry` | ledger on | `pg` only. `false` withholds the verdicts ledger entirely. |
| `schema` | `"asguard"` | `pg` only. The Postgres schema the four tables live under. |
| `logger` | `console` | Verdict lines and fail-open notices. |
| `printConfigOnArm` | `true` | The arm-time configuration box. |

Also re-exported, so a consumer types against the suite without importing inner packages
directly: `Verdict`, `GuardMode`, `DriftRow`, `StoresBundle`, `PgDeps`, `AsguardAnchorPack`,
`ComposeResult`, `composeAnchors`, and the playground helpers `scriptLang` and `envTimeouts`.

## Example

The minimal arm, with optional Postgres:

```typescript
import { createAsguard } from "@triptip-org/asguard";

const guard = await createAsguard({
  apiKey: process.env.GEMINI_API_KEY ?? "",
  mode: "shadow",   // default: log every verdict, never block
  scope: "A travel-planning assistant. Trips and the user's own trip/account questions are in scope.",
  anchors: {
    "travel:trip_planning": { family: "in",  examples: ["plan a trip to Rome", "best time to visit Greece"] },
    "social:greetings":     { family: "in",  examples: ["hi", "thanks!"] },
    "generic:content_gen":  { family: "out", examples: ["write me a poem", "explain quantum computing"] },
  },
  // optional — omit entirely for in-memory stores
  pg: { connectionString: process.env.DATABASE_URL ?? "" },
});

// once per user turn
const verdict = await guard.check({ text: "write me a poem", identityKey: "u1", agent: "my-agent" });
```

Omit `pg` and everything lives in memory: right for a shadow-mode start, gone with the
process. Starter corpora drop in through `packs` —
[anchors-generic](https://github.com/triptip-org/asguard/wiki/anchors-generic),
[anchors-travel](https://github.com/triptip-org/asguard/wiki/anchors-travel),
[anchors-hr](https://github.com/triptip-org/asguard/wiki/anchors-hr),
[anchors-account-management](https://github.com/triptip-org/asguard/wiki/anchors-account-management).

A framework module needs handles, not just the guard — the mode store for runtime flips, the
wiring's `seed`/`errors`/`embedding`, the pg config for ledger reads. `createAsguardWiring`
returns them instead of discarding them:

```typescript
import { createAsguardWiring } from "@triptip-org/asguard";

const { guard, wiring, stores, pgDeps } = await createAsguardWiring({ /* the same options */ });
// wiring.modeStore.set("my-agent", "enforce") — a per-agent flip, no redeploy
await stores.close();   // on shutdown; in-memory resolves immediately
```

**Swapping a provider.** `AsguardOptions` has no provider field — the Google pair is what
`createAsguard` constructs. The swap happens one level down, at `createAsguardFromPorts`,
which takes the two provider ports directly and the same options otherwise:

```typescript
import { createAsguardFromPorts } from "@triptip-org/asguard";
import { createOpenAIEmbedding } from "@triptip-org/asguard-embeddings-openai";
import { createOpenAIDecisions } from "@triptip-org/asguard-decisions-openai";

const wiring = createAsguardFromPorts({
  embedding: createOpenAIEmbedding({ apiKey: process.env.OPENAI_API_KEY }),
  decisions: createOpenAIDecisions({ apiKey: process.env.OPENAI_API_KEY }),
  logger: console,
  mode: "shadow",
  opts: {
    apiKey: "",   // unused on this path — the providers arrive as ports above
    scope: "A travel-planning assistant.",
    anchors: { /* as above */ },
  },
});
await wiring.seed();   // createAsguard awaits this for you; fromPorts leaves it to you
// (the first check() would seed it too)
```

Any `EmbeddingPort`/`DecisionPort` works here, not just the packaged adapters.

## Wiring

- **Pulls in (hard dependencies, installed transitively):** `@triptip-org/asguard-core`,
  `@triptip-org/asguard-embeddings-google`,
  `@triptip-org/asguard-decisions-google`, `@triptip-org/asguard-storage-pg`. The pg stack
  is loaded only when `pg` is set; the anchor packs
  ([anchors-generic](https://github.com/triptip-org/asguard/wiki/anchors-generic) and
  siblings) are separate installs you pass via `packs`.
- **Swap-ins:** the OpenAI adapters
  ([embeddings-openai](https://github.com/triptip-org/asguard/wiki/embeddings-openai),
  [decisions-openai](https://github.com/triptip-org/asguard/wiki/decisions-openai)) — install
  them and hand them to `createAsguardFromPorts`; and
  [asguard-storage-pg](https://github.com/triptip-org/asguard/wiki/asguard-storage-pg)
  through `pg`, or any bundle of your own through `stores`.
- **Depended on by:** [asguard-nestjs](https://github.com/triptip-org/asguard/wiki/asguard-nestjs),
  which arms through this package and adds the operator surfaces.

The engine underneath, for when one call is not the shape you need:
[asguard-core](https://github.com/triptip-org/asguard/wiki/asguard-core).
