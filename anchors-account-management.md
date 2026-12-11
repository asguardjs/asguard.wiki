# anchors-account-management

`@triptip-org/asguard-anchors-account-management` is a small account-management pack: 4
in-scope clusters, 28 utterances — login and passwords, profile and settings, subscription
billing, data and privacy. Its job is to prove the pack format on a second domain, not to
be a deep corpus: a domain pack is a directory, a quality number, and a family split,
nothing more. Composing it is how you confirm the pack path works for your own domain
before investing in content. Like every domain pack it is deliberately in-only — it
composes with [anchors-generic](https://github.com/triptip-org/asguard/wiki/anchors-generic)
(or your own out anchors) for redirection. Pack mechanics:
[Architecture](https://github.com/triptip-org/asguard/wiki/Architecture).

Version: 0.1.0.

## Function

One export — the pack is data, not code:

| Export | What it is |
|---|---|
| `anchorPack` | An `AsguardAnchorPack`: `id: "account_management"`, `version: "0.1.0"`, `license: "MIT"`, `quality.minUtterancesPerCluster: 5`, and the clusters below. |

| Cluster | Family | Utterances |
|---|---|---|
| `password_and_login` | in | 7 — resets, lockouts, second factors |
| `profile_and_settings` | in | 7 — display name, contact details, locale |
| `subscription_and_billing` | in | 7 — plans, charges, refunds, payment methods |
| `data_and_privacy` | in | 7 — export, delete, revoke, what is kept |

Two naming facts worth copying into your own pack:

- The npm package name keeps its hyphen; the pack id is `account_management` with an
  underscore. Pack ids are namespaces minted into every row id — a `data_and_privacy`
  row reads `account_management:data_and_privacy:<utterance>` — so compose validates them
  against `/^[a-z][a-z0-9_]*$/`.
- Composed alone it produces the composer's single no-out warning — a judge-only posture,
  allowed but not what a domain pack is for. Add the generic pack or your own out anchors.
  A cluster under the pack's declared bar of 5 utterances throws.

## Example

```typescript
import { createAsguard } from "@triptip-org/asguard";
import { anchorPack as generic } from "@triptip-org/asguard-anchors-generic";
import { anchorPack as accountManagement } from "@triptip-org/asguard-anchors-account-management";

const guard = await createAsguard({
  apiKey: process.env.GEMINI_API_KEY,
  scope: "A product support assistant. The user's own account questions are in scope.",
  packs: [generic, accountManagement],
  anchors: {   // required, packs or not — your own clusters alongside the packs'
    referrals: { family: "in",  examples: ["how does the refer-a-friend credit work"] },
    trivia:    { family: "out", examples: ["what's the capital of Australia"] },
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
- **Sizing it up:** 4 clusters is a format proof, not a corpus. For a real assistant, clone
  the file into your own pack with the clusters your product actually gets asked about —
  sibling pack: [anchors-hr](https://github.com/triptip-org/asguard/wiki/anchors-hr).
