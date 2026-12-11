# asguard-core

`@triptip-org/asguard-core` is the engine every other package builds on. It implements the
tiered cascade end to end — the embed fast path, the decision-judge leg, the drift tracker,
the verdict types — and exposes one assembly call, `createTopicGuard`. It has zero runtime
dependencies: every capability it needs from the world arrives as an injected port, so it
runs against any provider, any store, or a hand-rolled one. How the pieces fit:
[Architecture](https://github.com/triptip-org/asguard/wiki/Architecture).

Version: 0.1.26.

## Function

The export surface, grouped the way the index groups it.

**The cascade**

| Export | What it is |
|---|---|
| `createTopicGuard(deps)` | The assembly point: ordered `legs` (first decisive verdict wins), `drift`, `sink`, `modes`, `config`, `logger`. Returns `{ check(input) }`. Two invariants hold on every path — nothing throws out of `check()`, and nothing blocks in shadow. The drift gate runs here, before the legs: a blocked identity never spends a leg call. |
| `EmbedTextLeg` | The fast path. Embeds once, cosine against per-cluster centroids, reduces to `simIn`/`simOut`, bands on `tauPass`/`tauBlock` plus the margin anti-tie rule. |
| `buildCentroids`, `scoreVector` | The leg's geometry as standalone pure functions — the centroid builder and the threshold+margin scorer. |
| `DecisionsLeg` | The judge leg: one `DecisionPort` call over the three configured questions, banded on `llmAllow`/`llmBlock`. |
| `DriftTracker` | The streak ledger: consecutive redirects per `identityKey`, a block window at `driftStreakThreshold`, reset by any allow. |

**Ports and types**

- The six ports: `EmbeddingPort`, `DecisionPort`, `AnchorStore`, `ModeStore`, `DriftStore`,
  `VerdictSink` — plus `LoggerPort`, the audit trail every fail-open path writes to.
- The data types: `Verdict`, `GuardInput`, `GuardLeg`, `LegResult`, `BandFields`,
  `AnchorRow`, `DriftRow`.
- The unions: `GuardMode` (`shadow` \| `enforce` \| `disabled`), `VerdictAction`,
  `Modality`, `EmbedBand`, `DecisionBand`.
- Configuration: `TopicGuardConfig`, `DEFAULT_CONFIG` (frozen, calibration-pending
  defaults), `resolveThresholds` for the per-agent threshold map, `ThresholdOverrides`.
- The scripted reasons: `REDIRECT_REASON` (`"OFF_TOPIC"`), `BLOCK_REASON` (`"DRIFT_BLOCK"`).

**Reference stores**

`createMemoryStores()` returns the canonical in-memory `StoresBundle` — `anchorStore`,
`modeStore`, `driftStore`, `verdictSink` — with the pinned semantics (upsert dedupes by id,
`unblock` removes window and streak together, `removeByPack` never touches rows without
`packId`) that the pg stores implement the same way. `AnchorFilter` narrows `load`.

**Anchor packs**

`composeAnchors(packs, localGroups)` plus the pack contract types: `AsguardAnchorPack`,
`ComposedAnchor`, `LocalAnchorGroup`, `PackCluster`, `ComposeResult`.

**Runtime primitives**

`TtlCache` and `hashContent` — the verdict/mode/centroid caches and the content hash the
cache keys on.

## Example

A minimal arm: memory stores, two hand-rolled ports, a two-cluster corpus, one check.

```typescript
import {
  createMemoryStores, createTopicGuard, DEFAULT_CONFIG,
  DecisionsLeg, DriftTracker, EmbedTextLeg,
  type AnchorFamily, type DecisionPort, type EmbeddingPort, type LoggerPort,
} from "@triptip-org/asguard-core";

// Two of the six ports, hand-rolled. A stub here; in production wrap a real encoder
// and judge — see the embeddings-* and decisions-* pages.
const embedding: EmbeddingPort = {
  async embed(content) {
    const v = new Float32Array(4);
    for (const word of content.toLowerCase().split(/\s+/)) {
      let h = 0;
      for (const ch of word) h = (h * 31 + ch.charCodeAt(0)) >>> 0;
      v[h % 4] += 1;
    }
    const norm = Math.hypot(...v) || 1;
    return { vector: Float32Array.from(v, (x) => x / norm), modelVersion: "stub@4" };
  },
};
const decisions: DecisionPort = {
  async ask(_input, questions) { return questions.map(() => ({ p: 0.5 })); },
};
const logger: LoggerPort = { error: (message, meta) => console.error(message, meta) };

const config = { ...DEFAULT_CONFIG, defaultMode: "shadow" as const };
const stores = createMemoryStores({ defaultMode: config.defaultMode });

// The corpus the embed leg scores against. Consumer-local rows — no packId — so no
// pack sweep ever reaches them. familyOf is yours to write: clusters are opaque to core.
const corpus: Record<string, { family: AnchorFamily; utterances: string[] }> = {
  "travel:trip_planning": { family: "in",  utterances: ["plan a trip to Rome", "best time to visit Greece"] },
  "generic:content_gen":  { family: "out", utterances: ["write me a poem"] },
};
const familyOf = (cluster: string): AnchorFamily => corpus[cluster]?.family ?? "out";

for (const [cluster, group] of Object.entries(corpus)) {
  for (const utterance of group.utterances) {
    const { vector, modelVersion } = await embedding.embed(utterance, { modality: "text" });
    await stores.anchorStore.upsert({
      cluster, utterance, vector, modelVersion, corpusVersion: "local-v1", modality: "text",
    });
  }
}

const guard = createTopicGuard({
  legs: [
    new EmbedTextLeg({ embedding, anchors: stores.anchorStore, config, logger, familyOf }),
    new DecisionsLeg({ decisions, config, logger }),
  ],
  drift: new DriftTracker({ store: stores.driftStore, config }),
  sink: stores.verdictSink,
  modes: stores.modeStore,
  config,
  logger,
});

const verdict = await guard.check({
  modality: "text",
  content: "write me a poem about quantum computing",
  meta: { identityKey: "user-1", sessionId: "session-1" },
  agent: "travel-agent",
});
```

`config` must be a complete `TopicGuardConfig` — spread the frozen `DEFAULT_CONFIG` and
override fields on the copy, never on the object itself (every consumer in the process
shares it). Verdict field meanings, mode semantics, and fail-open behavior are on
[Architecture](https://github.com/triptip-org/asguard/wiki/Architecture).

If this is more wiring than you want, [@triptip-org/asguard](https://github.com/triptip-org/asguard/wiki/asguard-umbrella)
is the same cascade with the ports and stores decided for you.

## Wiring

- **Depends on:** nothing. No runtime dependencies; Node ≥ 22.
- **Depended on by:** everything. The adapters implement its ports
  ([embeddings-google](https://github.com/triptip-org/asguard/wiki/embeddings-google),
  [embeddings-openai](https://github.com/triptip-org/asguard/wiki/embeddings-openai),
  [decisions-google](https://github.com/triptip-org/asguard/wiki/decisions-google),
  [decisions-openai](https://github.com/triptip-org/asguard/wiki/decisions-openai)),
  [asguard-storage-pg](https://github.com/triptip-org/asguard/wiki/asguard-storage-pg)
  implements its four store ports, and
  [@triptip-org/asguard](https://github.com/triptip-org/asguard/wiki/asguard-umbrella)
  composes it — which is also what
  [asguard-nestjs](https://github.com/triptip-org/asguard/wiki/asguard-nestjs) sits on.
- The starter corpora
  ([anchors-generic](https://github.com/triptip-org/asguard/wiki/anchors-generic) and
  siblings) are data for its `composeAnchors`.

Bring your own port: wrap a company encoder as an `EmbeddingPort`, a fine-tuned classifier
as a `DecisionPort`, existing tables as the store ports — the cascade, the modes, and the
failure semantics do not change.
