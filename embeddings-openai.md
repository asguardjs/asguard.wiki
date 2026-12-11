# embeddings-openai

`@triptip-org/asguard-embeddings-openai` maps the `openai` SDK onto core's `EmbeddingPort`:
one `embeddings.create` call against `text-embedding-3-small` at 1536 dimensions by default,
every vector L2-normalized into a `Float32Array`. It is the encoder swap for deployments
standardizing on OpenAI — the umbrella constructs the Google pair, so this adapter arrives
through the ports-level factory. The port contract and the leg it feeds:
[Architecture](https://github.com/triptip-org/asguard/wiki/Architecture).

Version: 0.1.4 — versions are per package, so this adapter's number does not track the
Google pair's (0.1.20).

## Function

| Export | What it is |
|---|---|
| `createOpenAIEmbedding(opts)` | The factory. Returns an `EmbeddingPort` plus `embedMany(contents)` — a native batch (one `embeddings.create` call, order-preserving) for seeding a corpus in bulk. |
| `OpenAIEmbeddingOptions` | `apiKey` (used only when `client` is absent), `client` (wins over `apiKey` — the structural slice fakes implement, so tests need no SDK), `model` (default `"text-embedding-3-small"`), `dimensions` (default `1536`). |
| `OpenAIEmbeddingClient` | The minimal structural slice of the OpenAI client (`embeddings.create`) an injected fake implements. |
| `AsguardAdapterError` | The only error thrown, with a `code`: `EMPTY_CONTENT`, `UNSUPPORTED_MODALITY` (text only), `ZERO_VECTOR`, `MISSING_EMBEDDING`, `MISSING_CREDENTIALS`. No retries, no swallowing. |

**`modelVersion` is the encoder's identity** — `` `${model}@${dims}` `` from the *resolved*
options, so the default reads `text-embedding-3-small@1536`. OpenAI has no task-type knob,
so the identity is shorter than the Gemini adapter's; the dimensions term is what makes a
configuration change read as a new encoder. Anchor rows and cached verdicts record it, so
vectors embedded under one configuration cannot be compared against a corpus embedded under
another — pin one configuration per corpus and re-embed when it changes.

OpenAI does not unit-normalize its embeddings upstream — `text-embedding-3-*` vectors come
back with arbitrary magnitude. The adapter L2-normalizes every vector before returning it,
which is what makes OpenAI and Gemini vectors interchangeable behind the same port.

Missing credentials throw `MISSING_CREDENTIALS` at construction — a missing key is a
configuration error, so it fails loud at boot instead of surfacing later as a port failure
the cascade would fail open on. The adapter never reads the environment itself; you hand it
the key:

```bash
export OPENAI_API_KEY=…
```

## Example

```typescript
import { createOpenAIEmbedding } from "@triptip-org/asguard-embeddings-openai";

const embedding = createOpenAIEmbedding({ apiKey: process.env.OPENAI_API_KEY });

const { vector, modelVersion } = await embedding.embed("best time to visit Greece", {
  modality: "text",
});
// vector: Float32Array(1536), L2-normalized
// modelVersion: "text-embedding-3-small@1536"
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
  (the `EmbeddingPort` it implements) and `openai`. The SDK is loaded lazily, via dynamic
  `import()`, on first use — an injected `client` means it never loads at all.
- **Pulled in by:** nothing — you install it. [@triptip-org/asguard](https://github.com/triptip-org/asguard/wiki/asguard-umbrella)
  hard-deps the Google pair, so choosing OpenAI is an explicit install plus a port hand-off.
- **Swaps:** [embeddings-google](https://github.com/triptip-org/asguard/wiki/embeddings-google)
  — both implement the same `EmbeddingPort` and both L2-normalize, so vectors stay
  comparable across the swap.
- **Judge leg pairing:** [decisions-openai](https://github.com/triptip-org/asguard/wiki/decisions-openai).
