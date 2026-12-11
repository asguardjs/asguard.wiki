# embeddings-google

`@triptip-org/asguard-embeddings-google` maps `@google/genai` onto core's `EmbeddingPort`:
one `models.embedContent` call against `gemini-embedding-001`, every vector L2-normalized
into a `Float32Array`. It is the encoder behind the embed fast path and the umbrella's
default — installing [@triptip-org/asguard](https://github.com/triptip-org/asguard/wiki/asguard-umbrella)
pulls it and arms it from your `apiKey`. The port contract and the leg it feeds:
[Architecture](https://github.com/triptip-org/asguard/wiki/Architecture).

Version: 0.1.20.

## Function

| Export | What it is |
|---|---|
| `createGeminiEmbedding(opts)` | The factory. Returns an `EmbeddingPort` plus `embedMany(contents)` — a native batch (one `embedContent` call, order-preserving) for seeding a corpus in bulk. |
| `GeminiEmbeddingOptions` | `apiKey` (used only when `client` is absent), `client` (wins over `apiKey` — the structural slice fakes implement, so tests need no SDK), `model` (default `"gemini-embedding-001"`), `outputDimensionality` (default `768`), `taskType` (default `"CLASSIFICATION"`). |
| `GeminiEmbeddingClient` | The minimal structural slice of the GenAI client (`models.embedContent`) an injected fake implements. |
| `AsguardAdapterError` | The only error thrown, with a `code`: `EMPTY_CONTENT`, `UNSUPPORTED_MODALITY` (text only), `ZERO_VECTOR`, `MISSING_EMBEDDING`, `MISSING_CREDENTIALS`. No retries, no swallowing. |

**`modelVersion` is the encoder's identity** — `` `${model}@${dims}/${taskType}` `` from the
*resolved* options, so the default reads `gemini-embedding-001@768/CLASSIFICATION`. Anchor
rows record it. Nothing downstream enforces it: the verdict cache keys on content hash
alone, anchor loads filter by modality only, and the in-memory stores compare mismatched
dimensions silently — mixing configurations does not fail, it mis-scores. (The pg store is
the exception: it pins 768 dims and fails loud with `DIMENSION_MISMATCH` instead.) Pin one
configuration per corpus;
when it must change, re-embed the corpus under the new identity.

Missing credentials throw `MISSING_CREDENTIALS` at construction — a missing key is a
configuration error, so it fails loud at boot instead of surfacing later as a port failure
the cascade would fail open on. The adapter never reads the environment itself; you hand it
the key:

```bash
export GEMINI_API_KEY=…
```

## Example

```typescript
import { createGeminiEmbedding } from "@triptip-org/asguard-embeddings-google";

const embedding = createGeminiEmbedding({ apiKey: process.env.GEMINI_API_KEY });

const { vector, modelVersion } = await embedding.embed("best time to visit Greece", {
  modality: "text",
});
// vector: Float32Array(768), L2-normalized — cosine math needs no re-normalizing
// modelVersion: "gemini-embedding-001@768/CLASSIFICATION"
```

On the umbrella path you never construct it: `createAsguard` builds
`createGeminiEmbedding({ apiKey })` from your `apiKey`. Construct it yourself when you want
a non-default `outputDimensionality` or `taskType`, through the ports-level factory:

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
  (the `EmbeddingPort` it implements) and `@google/genai`. The SDK is loaded lazily, via
  dynamic `import()`, on first use — an injected `client` means it never loads at all.
- **Pulled in by:** [@triptip-org/asguard](https://github.com/triptip-org/asguard/wiki/asguard-umbrella),
  which constructs it from `AsguardOptions.apiKey`.
- **Swap:** [embeddings-openai](https://github.com/triptip-org/asguard/wiki/embeddings-openai)
  implements the same `EmbeddingPort` and normalizes its vectors the same way. Same port is
  not the same encoder: a swap is a configuration change, so re-seed the corpus under the new
  encoder's identity before you enforce on it.
- **Judge leg pairing:** [decisions-google](https://github.com/triptip-org/asguard/wiki/decisions-google)
  — the umbrella's default pair.
