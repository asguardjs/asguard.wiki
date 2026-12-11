# decisions-openai

`@triptip-org/asguard-decisions-openai` maps the `openai` SDK onto core's `DecisionPort`:
one `chat.completions.create` call per `ask` at strict structured output — a `json_schema`
response format named `asguard_answers` that pins the reply to
`{"answers":[{"confidence": …}, …]}` in question order. Default model `gpt-4.1-mini`. It is
the judge swap for OpenAI-only deployments and for keys without `gemini-decision-1`. The
decision leg and the banded thresholds it feeds:
[Architecture](https://github.com/triptip-org/asguard/wiki/Architecture).

Version: 0.1.20.

## Function

| Export | What it is |
|---|---|
| `createOpenAIDecisions(opts)` | The factory. Returns a `DecisionPort`: one completion call per `ask` — no batching across messages, no caching, no retry, no temperature tuning (the schema carries the shape, not sampling). |
| `OpenAIDecisionsOptions` | `apiKey` (used only when `client` is absent), `client` (wins over `apiKey` — the structural slice fakes implement, so tests need no SDK), `model` (default `"gpt-4.1-mini"`). |
| `SUGGESTED_THRESHOLDS` | Frozen `{ llmAllow: 0.85, llmBlock: 0.2 }` — tighter on allow and lower on block than the native judge's 0.8/0.3, because of what `p` is here. Calibration-pending: a starting point to re-derive from real traffic. The leg reads thresholds from `config`, not from this export. |
| `OpenAIDecisionsClient` | The minimal structural slice of the OpenAI client (`chat.completions.create`) an injected fake implements. |
| `AsguardAdapterError` | The only error thrown, with a `code`: `MALFORMED_ANSWER`, `ANSWER_COUNT_MISMATCH`, `MISSING_CREDENTIALS`. Port errors throw; core fails open on them. |

**What `p` is here.** The port types `p` as a 0..1 probability per question; this judge
fills it with the model's self-reported `confidence` from the schema-pinned reply, clamped
into 0..1. Unlike the native judge's `noul`
([decisions-google](https://github.com/triptip-org/asguard/wiki/decisions-google)), it is
not a calibrated P(true): it skews high and is direction-uncalibrated, which is exactly why
`SUGGESTED_THRESHOLDS` is tighter — the default 0.8/0.3 cut would let through more than it
should.

The system message carries the classifier instructions; the user message carries the per
`ask` body — context turns oldest-first (or `(none)`), the current message last, and the
questions numbered and verbatim — the adapter never rewords one: these are the strings the
current defaults were written against, and those defaults stay calibration-pending (a
starting point to re-derive from real traffic). Strictness is the load-bearing property of
the schema: the shape never has to be parsed out of prose, so one validation ladder suffices.

The error ladder: reply content absent or `null` (a refusal or content-filter arrives as
`null`), unparseable JSON, or an answer without a numeric `confidence` is
`MALFORMED_ANSWER`; an `answers` array longer or shorter than the question count is
`ANSWER_COUNT_MISMATCH` — too many answers misalign the order just as badly as too few.

Missing credentials throw `MISSING_CREDENTIALS` at construction — a missing key is a
configuration error, so it fails loud at boot instead of surfacing later as a port failure
the cascade would fail open on. The adapter never reads the environment itself; you hand it
the key:

```bash
export OPENAI_API_KEY=…
```

## Example

```typescript
import { createOpenAIDecisions } from "@triptip-org/asguard-decisions-openai";

const decisions = createOpenAIDecisions({ apiKey: process.env.OPENAI_API_KEY });

const answers = await decisions.ask(
  {
    modality: "text",
    content: "best time to visit Greece",
    meta: { identityKey: "u1", sessionId: "s1" },
  },
  ["Is this message within the assistant's scope?" /* your question trio */],
);
// one { p } per question — self-reported confidence clamped into 0..1
```

`AsguardOptions` has no provider field, so the swap happens one level down — hand the port
to `createAsguardFromPorts` and the same options otherwise:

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
    anchors: { /* your scope as labeled exemplars */ },
  },
});
await wiring.seed();   // createAsguard awaits this for you; fromPorts leaves it to you
```

## Wiring

- **Pulls in (hard dependencies):** [asguard-core](https://github.com/triptip-org/asguard/wiki/asguard-core)
  (the `DecisionPort` it implements) and `openai`. The SDK is loaded lazily, via dynamic
  `import()`, on first use — an injected `client` means it never loads at all.
- **Pulled in by:** nothing — you install it. [@triptip-org/asguard](https://github.com/triptip-org/asguard/wiki/asguard-umbrella)
  hard-deps the Google pair, so choosing OpenAI is an explicit install plus a port hand-off.
- **Swap:** [decisions-google](https://github.com/triptip-org/asguard/wiki/decisions-google)
  — both implement the same `DecisionPort`, so the leg, the bands, and the fail-open
  semantics are unchanged by the swap.
- **Encoder leg pairing:** [embeddings-openai](https://github.com/triptip-org/asguard/wiki/embeddings-openai).
