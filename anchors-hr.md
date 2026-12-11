# anchors-hr

`@triptip-org/asguard-anchors-hr` is a small HR-domain pack: 4 in-scope clusters, 28
utterances — time off, benefits, payroll, onboarding paperwork. Its job is to prove the
pack format on a second domain, not to be a deep corpus: a domain pack is a directory, a
quality number, and a family split, nothing more. Composing it is how you confirm the pack
path works for your own domain before investing in content. Like every domain pack it is
deliberately in-only — it composes with
[anchors-generic](https://github.com/triptip-org/asguard/wiki/anchors-generic) (or your own
out anchors) for redirection. Pack mechanics:
[Architecture](https://github.com/triptip-org/asguard/wiki/Architecture).

Version: 0.1.0.

## Function

One export — the pack is data, not code:

| Export | What it is |
|---|---|
| `anchorPack` | An `AsguardAnchorPack`: `id: "hr"`, `version: "0.1.0"`, `license: "MIT"`, `quality.minUtterancesPerCluster: 5`, and the clusters below. |

| Cluster | Family | Utterances |
|---|---|---|
| `time_off` | in | 7 — vacation, sick leave, leave-of-absence, balances |
| `benefits` | in | 7 — health plans, retirement, enrollment window |
| `payroll` | in | 7 — pay dates, payslips, withholdings, reimbursements |
| `onboarding_paperwork` | in | 7 — first-day forms, orientation, new-hire setup |

Composing it (core's `composeAnchors`, also re-exported from
[@triptip-org/asguard](https://github.com/triptip-org/asguard/wiki/asguard-umbrella)):

- Namespaces the clusters under the pack id — `payroll` lands as `hr:payroll`, each
  utterance as one row `hr:payroll:<utterance>`.
- Composed alone it produces the composer's single no-out warning — a judge-only posture,
  allowed but not what a domain pack is for. Add the generic pack or your own out anchors.
- Throws when a cluster is under the pack's declared bar of 5 utterances — the smaller bar
  is the point: it shows `quality` is per-pack, not a global rule.

## Example

```typescript
import { createAsguard } from "@triptip-org/asguard";
import { anchorPack as generic } from "@triptip-org/asguard-anchors-generic";
import { anchorPack as hr } from "@triptip-org/asguard-anchors-hr";

const guard = await createAsguard({
  apiKey: process.env.GEMINI_API_KEY,
  scope: "An HR assistant. Employee questions about time off, benefits, and pay are in scope.",
  packs: [generic, hr],
  anchors: {   // required, packs or not — your own clusters alongside the packs'
    hr_edge:    { family: "in",  examples: ["is my relocation bonus taxed differently"] },
    it_support: { family: "out", examples: ["my laptop won't connect to the printer"] },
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
  bump re-embeds only its diff and sweeps that pack's retired rows.
- **Sizing it up:** 4 clusters is a format proof, not a corpus. For a real HR assistant,
  clone the file into your own pack with the clusters your product actually gets asked
  about — sibling pack:
  [anchors-account-management](https://github.com/triptip-org/asguard/wiki/anchors-account-management).
