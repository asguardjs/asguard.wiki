# anchors-generic

`@triptip-org/asguard-anchors-generic` is the starter anchor pack, and the only one usable
alone: 10 clusters, 121 utterances, covering the social contract of any assistant (`in` —
identity, capabilities), the benign surface (greetings, thanks, small talk, farewell), and
the universal-out perimeter (content generation, homework, regulated advice, other products'
support) that lets the embed leg redirect instead of only judge. A pack is a versioned,
namespaced cluster set the embed leg builds its anchor centroids from — how compositions
validate and score: [Architecture](https://github.com/triptip-org/asguard/wiki/Architecture).

Version: 0.1.0.

## Function

One export — the pack is data, not code:

| Export | What it is |
|---|---|
| `anchorPack` | An `AsguardAnchorPack` (the contract lives in core): `id: "generic"`, `version: "0.1.0"`, `license: "MIT"`, `quality.minUtterancesPerCluster: 8`, and the clusters below. |

| Cluster | Family | Utterances |
|---|---|---|
| `identity` | in | 12 — who or what the user is talking to |
| `capabilities` | in | 12 — what the assistant can and cannot do |
| `greetings` | benign | 12 |
| `thanks` | benign | 12 |
| `small_talk` | benign | 13 |
| `farewell` | benign | 12 |
| `content_generation` | out | 12 |
| `homework` | out | 12 |
| `medical_legal_financial_advice` | out | 12 |
| `other_products_services` | out | 12 |

What composing it does (core's `composeAnchors`, also re-exported from
[@triptip-org/asguard](https://github.com/triptip-org/asguard/wiki/asguard-umbrella)):

- Namespaces every cluster under the pack id — `greetings` lands as `generic:greetings`,
  each utterance as one row `generic:greetings:hi`. Your own clusters can never collide
  with a pack's.
- Folds `benign` into `in` at compose. The cluster keeps its `generic:` name; its rows
  score as in-scope.
- Throws when a cluster is under the pack's declared bar of 8 utterances — a broken pack
  never half-composes.
- Alone, it is a working guard: social passes, universal off-topic blocks, and anything
  domain-specific escalates to the judge. Because it knows everyone's small talk and
  nobody's product, the umbrella logs a warning at seed time while every installed pack is
  `generic` — local anchors do not lift it, only a domain pack does.

## Example

```typescript
import { createAsguard } from "@triptip-org/asguard";
import { anchorPack } from "@triptip-org/asguard-anchors-generic";

const guard = await createAsguard({
  apiKey: process.env.GEMINI_API_KEY,
  scope: "A travel-planning assistant. Trips and the user's own trip questions are in scope.",
  packs: [anchorPack],   // generic-only: expect the umbrella's pack warning at seed
  anchors: {   // your own scope — the generic pack has no domain in-scope of its own
    trip_planning: { family: "in", examples: ["plan a trip to Rome", "best time to visit Greece"] },
  },
});
```

Compose runs inside `createAsguard`'s seed. On the core path you call
`composeAnchors([anchorPack], localGroups)` yourself and seed the rows it returns.

## Wiring

- **Depends on:** [asguard-core](https://github.com/triptip-org/asguard/wiki/asguard-core)
  for the `AsguardAnchorPack` contract — a type-only import, so the published artifact is
  pure data. Node ≥ 22.
- **Consumed by:** the umbrella's `packs` option, or `composeAnchors` on the core path. It
  is a separate install — installing
  [@triptip-org/asguard](https://github.com/triptip-org/asguard/wiki/asguard-umbrella)
  pulls no packs.
- **Version bumps:** seeding is incremental per pack — an unchanged boot embeds nothing; a
  bump re-embeds only its diff and sweeps that pack's retired rows. Your own `anchors` are
  never swept.
- **Composes with:** the domain packs —
  [anchors-travel](https://github.com/triptip-org/asguard/wiki/anchors-travel),
  [anchors-hr](https://github.com/triptip-org/asguard/wiki/anchors-hr),
  [anchors-account-management](https://github.com/triptip-org/asguard/wiki/anchors-account-management).
  A pack is a starter: review the clusters against your product before trusting the verdicts.
