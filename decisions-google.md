# decisions-google

`@triptip-org/asguard-decisions-google` maps `@google/genai` onto core's `DecisionPort`:
the native `gemini-decision-1` judge, one `decisions.create` call per `ask`. It answers the
three calibrated yes/no questions over the ambiguous slice of turns — the band the embed
fast path could not decide. It is the umbrella's default judge. The decision leg and the
banded thresholds it feeds:
[Architecture](https://github.com/triptip-org/asguard/wiki/Architecture).

Version: 0.1.20.

## Function

| Export | What it is |
|---|---|
| `createGeminiDecisions(opts)` | The factory. Returns a `DecisionPort`: one `decisions.create` call per `ask` — no batching across messages, no caching, no retry. |
| `GeminiDecisionsOptions` | `apiKey` (used only when `client` is absent), `client` (wins over `apiKey` — the structural slice fakes implement, so tests need no SDK), `model` (default `"gemini-decision-1"`). |
| `SUGGESTED_THRESHOLDS` | Frozen `{ llmAllow: 0.8, llmBlock: 0.3 }` — today equal to core's `DEFAULT_CONFIG` values, so a native `gemini-decision-1` needs no re-tuning. Calibration-pending: a starting point to re-derive from real traffic. The leg reads thresholds from `config`, not from this export. |
| `GeminiDecisionsClient` | The minimal structural slice of the GenAI client (`decisions.create`) an injected fake implements. |
| `AsguardAdapterError` | The only error thrown, with a `code`: `ANSWER_COUNT_MISMATCH` (the judge must answer every question — a reply missing an answer for a question the adapter asked is refused), `MALFORMED_ANSWER`, `MISSING_CREDENTIALS`. Port errors throw; core fails open on them. |

**`p` is calibrated.** `DecisionAnswer.p` is the API's `noul` — the calibrated P(true) the
SDK documents in `[0.01, 0.99]`, clamped at the edges if the API ever drifts off that
promise. That is the number the funnel's `llmAllow`/`llmBlock` cut is written against. The
reply's other number, `confidence`, is deliberately ignored: the SDK defines it as
`max(noul, 1 − noul)`, so it is direction-blind — a confident NO scores like a confident
YES, and reading it as P(true) would turn a confident block into a confident allow. An
answer without a numeric `noul` is `MALFORMED_ANSWER`, never a guess.

Questions reach the API verbatim, keyed `q0..qN` — the adapter never rewords one: these are
the strings the current defaults were written against, and those defaults stay
calibration-pending (a starting point to re-derive from real traffic). The context turns go
oldest-first and the current message last, as ordered text blocks (the API has no role
envelope).

**Availability.** The Decisions API exists on the `v1alpha`/`v1beta` surfaces only; the
adapter pins its client to `v1beta`, because the SDK defaults AIza keys to `v1`, where
`/decisions` 404s with an HTML body. An injected `client` bypasses construction, so
operators bringing their own client set the version themselves. The package's `smoke.mjs`
proves the model is reachable for your key before you wire anything.

Missing credentials throw `MISSING_CREDENTIALS` at construction — a missing key is a
configuration error, so it fails loud at boot instead of surfacing later as a port failure
the cascade would fail open on. The adapter never reads the environment itself; you hand it
the key:

```bash
export GEMINI_API_KEY=…
```

## Example

```typescript
import { createGeminiDecisions } from "@triptip-org/asguard-decisions-google";

const decisions = createGeminiDecisions({ apiKey: process.env.GEMINI_API_KEY });

const answers = await decisions.ask(
  {
    modality: "text",
    content: "best time to visit Greece",
    meta: { identityKey: "u1", sessionId: "s1" },
  },
  ["Is this message within the assistant's scope?" /* your question trio */],
);
// one { p } per question — calibrated P(true) in 0..1
```

On the umbrella path you never construct it: `createAsguard` builds
`createGeminiDecisions({ apiKey })` from your `apiKey`. Construct it yourself — a different
`model`, or a `client` in tests — through the ports-level factory:

```typescript
import { createAsguardFromPorts } from "@triptip-org/asguard";
import { createGeminiEmbedding } from "@triptip-org/asguard-embeddings-google";
import { createGeminiDecisions } from "@triptip-org/asguard-decisions-google";

const wiring = createAsguardFromPorts({
  embedding: createGeminiEmbedding({ apiKey: process.env.GEMINI_API_KEY }),
  decisions: createGeminiDecisions({ apiKey: process.env.GEMINI_API_KEY }),
  logger: console,
  mode: "shadow",
  opts: {
    apiKey: "",   // unused on this path — the providers arrive as ports above
    scope: "A travel-planning assistant.",
    anchors: { /* your scope as labeled exemplars */ },
  },
});
await wiring.seed();   // createAsguard awaits this for you; fromPorts leaves it to you
```

## Wiring

- **Pulls in (hard dependencies):** [asguard-core](https://github.com/triptip-org/asguard/wiki/asguard-core)
  (the `DecisionPort` it implements) and `@google/genai`. The SDK is loaded lazily, via
  dynamic `import()`, on first use — an injected `client` means it never loads at all.
- **Pulled in by:** [@triptip-org/asguard](https://github.com/triptip-org/asguard/wiki/asguard-umbrella),
  which constructs it from `AsguardOptions.apiKey`.
- **Swap:** [decisions-openai](https://github.com/triptip-org/asguard/wiki/decisions-openai)
  implements the same `DecisionPort` — the structured-output judge for keys without
  `gemini-decision-1`, or OpenAI-only deployments.
- **Encoder leg pairing:** [embeddings-google](https://github.com/triptip-org/asguard/wiki/embeddings-google)
  — the umbrella's default pair.
