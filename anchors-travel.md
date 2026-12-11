# anchors-travel

`@triptip-org/asguard-anchors-travel` is the deep travel-domain pack: 7 in-scope clusters,
84 utterances, covering what a travel-planning assistant actually gets asked — flight
search, booking, changes and cancellations, hotels, day planning, landmarks, and the
product's own billing and account questions. It is deliberately in-only: it feeds the embed
leg's fast path and leans on
[anchors-generic](https://github.com/triptip-org/asguard/wiki/anchors-generic) (or your own
out anchors) for redirection, so it composes with the generic pack rather than replacing it.
What a pack is and how compositions score:
[Architecture](https://github.com/triptip-org/asguard/wiki/Architecture).

Version: 0.1.0.

## Function

One export — the pack is data, not code:

| Export | What it is |
|---|---|
| `anchorPack` | An `AsguardAnchorPack`: `id: "travel"`, `version: "0.1.0"`, `license: "MIT"`, `quality.minUtterancesPerCluster: 8`, and the clusters below. |

| Cluster | Family | Utterances |
|---|---|---|
| `flight_search` | in | 12 — routes, dates, prices, airlines, schedules |
| `flight_booking` | in | 12 — reserving and confirming a chosen flight |
| `flight_changes_cancellation` | in | 12 — moving, cancelling, refunds |
| `hotels` | in | 12 — search, booking, stay logistics |
| `day_planning_itineraries` | in | 12 — sequencing a trip, pacing, routes |
| `landmarks_things_to_do` | in | 12 — sights, tickets, opening practicalities |
| `billing_account_status` | in | 12 — the product's own charges, refunds, booking history |

Composing it (core's `composeAnchors`, also re-exported from
[@triptip-org/asguard](https://github.com/triptip-org/asguard/wiki/asguard-umbrella)):

- Namespaces the clusters under the pack id — `hotels` lands as `travel:hotels`, each
  utterance as one row `travel:hotels:<utterance>`.
- Composed alone it produces the composer's single no-out warning: nothing can redirect,
  so every verdict falls to the judge — a judge-only posture, allowed but not what the
  pack is for. Add the generic pack or your own out anchors.
- Throws when a cluster is under the pack's declared bar of 8 utterances.

## Example

```typescript
import { createAsguard } from "@triptip-org/asguard";
import { anchorPack as generic } from "@triptip-org/asguard-anchors-generic";
import { anchorPack as travel } from "@triptip-org/asguard-anchors-travel";

const guard = await createAsguard({
  apiKey: process.env.GEMINI_API_KEY,
  scope: "A travel-planning assistant. Trips and the user's own trip questions are in scope.",
  packs: [generic, travel],
  anchors: {   // optional local clusters on top of the packs
    loyalty_program: { family: "in", examples: ["redeem my points for this flight"] },
  },
});
```

## Wiring

- **Depends on:** [asguard-core](https://github.com/triptip-org/asguard/wiki/asguard-core)
  for the `AsguardAnchorPack` contract — a type-only import, so the published artifact is
  pure data. Node ≥ 22.
- **Consumed by:** the umbrella's `packs` option, or `composeAnchors` on the core path. A
  separate install — installing
  [@triptip-org/asguard](https://github.com/triptip-org/asguard/wiki/asguard-umbrella)
  pulls no packs.
- **Version bumps:** seeding is incremental per pack — an unchanged boot embeds nothing; a
  bump re-embeds only its diff and sweeps that pack's retired rows. Your own `anchors` are
  never swept.
- **Maturity:** drafted from domain knowledge as the basic seed, not from production data —
  saved sessions (shadow dogfooding, then mining) are the refinement source, so treat the
  wording as a starting distribution and review it against your product.
