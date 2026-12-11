# Architecture

asguard is one gate, run once per user turn: a tiered, fail-open cascade that decides whether
a request is inside your agent's product mission. This page is the reference for the cascade's
shape, the six ports, the modes, and the failure semantics — the other pages link here instead
of re-explaining them. What each package contributes: [Home](https://github.com/triptip-org/asguard/wiki/Home).
The engine that implements all of it: [asguard-core](https://github.com/triptip-org/asguard/wiki/asguard-core).

## The cascade

```mermaid
flowchart TD
    IN(["user turn<br/>content + identityKey + agent"]) --> BLANK{"blank content?"}
    BLANK -- "yes" --> ALLOW0["allow<br/>flagged: true"]
    BLANK -- "no" --> MODE{"resolve mode<br/>ModeStore"}

    MODE -- "disabled" --> ALLOW1["allow<br/>verdict still logged"]

    MODE -- "shadow or enforce" --> DRIFT{"drift gate<br/>identity blocked?"}
    DRIFT -- "yes" --> BLOCKV["block<br/>leg: drift"]

    DRIFT -- "no" --> EMBED["embed fast path<br/>leg: embed-text<br/>typically 10-30 ms"]
    EMBED -- "pass or block" --> SEM["mode semantics"]
    EMBED -- "ambiguous<br/>about 15 percent of turns" --> JUDGE["decision judge<br/>leg: decisions"]
    JUDGE -- "allow or redirect" --> SEM
    JUDGE -- "abstain" --> ALLOW2["allow<br/>flagged: true<br/>no leg decided"]

    subgraph SHADOW["shadow - the default"]
        S1["redirect or block becomes allow + flagged<br/>signals.originalAction records what would have happened"]
    end
    subgraph ENFMODE["enforce"]
        E1["redirects feed the streak<br/>3 consecutive redirects block for 24 hours"]
    end

    SEM --> S1
    SEM --> E1
    BLOCKV --> S1
    BLOCKV --> SINK["verdict sink<br/>fire-and-forget"]
    ALLOW0 --> SINK
    ALLOW1 --> SINK
    ALLOW2 --> SINK
    S1 --> SINK
    E1 --> SINK

    subgraph FAIL["fail-open - every failure degrades to allow"]
        F1["leg throws or times out<br/>allow + flagged + logged"]
        F2["mode store down<br/>boot default"]
        F3["drift store down<br/>reads as not blocked"]
        F4["sink broken<br/>write dropped + logged"]
    end

    EMBED -.-> F1
    JUDGE -.-> F1
    MODE -.-> F2
    DRIFT -.-> F3
    SINK -.-> F4
```

Branch order is load-bearing:

1. **Blank content** is allowed in every mode — nothing to scope, so nothing to evaluate.
2. **Mode** resolves per agent through a short TTL cache (`modeCacheTtlMs`, 15 s default).
3. **Drift gate** runs before the legs: a blocked identity never spends a leg call.
4. **Legs** run in the order you assemble them — first decisive verdict wins. The embed fast
   path embeds once, scores the vector against per-cluster anchor centroids, and reduces the
   geometry to `simIn`/`simOut` against `tauPass`/`tauBlock` plus a margin anti-tie rule. The
   ambiguous slice — roughly 15% of turns in the reference calibration — escalates to the
   decision judge, one LLM call over the message plus the last `contextTurns` turns against
   three calibrated yes/no questions. A leg with no answer abstains (no verdict), and if every
   leg abstains the turn is allowed + flagged: no evidence, no deflection.
5. **Mode semantics** apply to the cascade's answer, so the sink always sees the verdict the
   caller effectively received.
6. **Telemetry** is fire-and-forget — a slow or broken sink never touches the turn.

Embed-leg timeouts (`timeoutEmbedMs`, 300 ms) and judge timeouts (`timeoutDecisionsMs`,
1500 ms) bound both legs. Only the embed leg caches verdicts — abstentions are never cached,
and the judge leg never caches — so identical content inside the embed leg's verdict-cache
window replays the cached verdict, which carries its original leg: no separate "cache" value
exists.

## The six ports

Every capability the cascade needs arrives as an injected port. Core has zero dependencies —
the world is handed to it.

| Port | Contract |
|---|---|
| `EmbeddingPort` | `embed(content, { modality })` → one vector plus a `modelVersion` string. |
| `DecisionPort` | `ask(input, questions)` → one calibrated probability `p` (0..1) per question. |
| `AnchorStore` | CRUD over `AnchorRow` — the corpus the embed leg scores against. `removeByPack` sweeps one pack's rows for a re-seed; rows without a `packId` are structurally out of every sweep. |
| `ModeStore` | `resolve(agent)` → the `GuardMode`; `set` flips it; `peek` exposes the raw stored row for operator surfaces. |
| `DriftStore` | The streak ledger: `isBlocked`, `getStreak`/`setStreak`, `block`/`unblock`, `listBlocked`. |
| `VerdictSink` | `write(verdict: Verdict & { agent: string; identityKey: string })` — where telemetry goes. |

Core also injects a `LoggerPort` (`error(message, meta)`) — the audit trail every fail-open
path writes to.

Where the implementations come from:

| Port | In-memory reference (core) | Swap in |
|---|---|---|
| `EmbeddingPort` | — | [embeddings-google](https://github.com/triptip-org/asguard/wiki/embeddings-google), [embeddings-openai](https://github.com/triptip-org/asguard/wiki/embeddings-openai) |
| `DecisionPort` | — | [decisions-google](https://github.com/triptip-org/asguard/wiki/decisions-google), [decisions-openai](https://github.com/triptip-org/asguard/wiki/decisions-openai) |
| `AnchorStore` `ModeStore` `DriftStore` `VerdictSink` | `createMemoryStores()` | `createPgStores()` from [asguard-storage-pg](https://github.com/triptip-org/asguard/wiki/asguard-storage-pg) |

Anchor rows carry a `cluster` string core treats as opaque; the consumer injects the
cluster → family mapping (`"in"` or `"out"`) because only it knows its own enum. The starter
corpora in [anchors-generic](https://github.com/triptip-org/asguard/wiki/anchors-generic) and
its sibling packs seed that corpus.

## The verdict

Every turn produces exactly one `Verdict`, whatever happened underneath:

| Field | Meaning |
|---|---|
| `action` | `"allow"` \| `"redirect"` \| `"block"` |
| `confidence` | 0..1; a fail-open verdict carries the port's error confidence of 0 |
| `leg` | `"embed-text"` \| `"decisions"` \| `"drift"` \| `"orchestrator"` |
| `modality` | the input's modality |
| `latencyMs` | wall time for the whole `check()` |
| `flagged` | `true` = allowed despite a signal that would have deflected |
| `reason` | scripted constant on redirect/block: `"OFF_TOPIC"` (`REDIRECT_REASON`) or `"DRIFT_BLOCK"` (`BLOCK_REASON`) |
| `bands` | the accumulated evidence: `simIn`, `simOut`, `embedBand` (`pass` \| `block` \| `ambiguous`) from the embed leg; `decisionsP`, `decisionsBand` (`allow` \| `redirect` \| `abstain`) from the judge |
| `signals` | free-form; in shadow it carries `originalAction` |

Legs declare a modality and skip inputs they don't support; both legs are `text`
today, and an input no leg supports falls through the abstain rule above. The gate returns
the verdict; on `redirect`/`block` you reply with your scripted line keyed off `reason`.

## Modes

Mode is per agent, stored in your `ModeStore`:

| Mode | Behavior |
|---|---|
| `shadow` *(default)* | Full evaluation; every verdict logged. Redirects and blocks are converted to allow + `flagged`, with `signals.originalAction` preserving what enforcement would have done. Nothing blocks — the conversion overrides the verdict, not the stored window (which still expires on its own clock; flipping back to `enforce` before expiry blocks the identity again immediately). |
| `enforce` | Redirects and blocks execute. Each redirect feeds the identity's streak; `driftStreakThreshold` (3) consecutive redirects block for `driftBlockHours` (24 h). |
| `disabled` | Gate off — no legs, no drift. The verdict is still logged. |

Two properties of the switch matter operationally: mode resolution reads through a TTL cache,
so a flip lands within `modeCacheTtlMs` (15 s default); and enforcement is never a deploy
artifact — it is a row in your `ModeStore`, flipped by an operator. [asguard-nestjs](https://github.com/triptip-org/asguard/wiki/asguard-nestjs)
exposes the operator surfaces for exactly this: mode flips, drift resets, and the verdict ledger.

## Fail-open

Any guard failure degrades to *allow + logged*, never to a broken chat. The gate is never the
outage.

- `check()` does not throw — a malformed call still produces a verdict.
- A leg that throws or times out is a broken leg, not an abstention: allow + flagged + logged.
- An unreachable `ModeStore` reads as the boot default (`defaultMode`, always `shadow`).
- A failing `DriftStore` reads as *not blocked* — a broken ledger must not strand users.
- A failing `VerdictSink` drops the write and logs; the turn is unaffected.

Fail-open verdicts carry `confidence: 0` and a `leg` naming the leg that failed, so the ledger
distinguishes "the guard said allow" from "the guard could not answer".

## Shadow-first

`shadow` is the default so the first thing asguard does on your traffic is build evidence, not
block users. Every verdict — allows, would-be redirects, would-be blocks, fail-overs — reaches
your `VerdictSink`, and `flagged` + `signals.originalAction` tell you precisely what enforcement
would have done. You flip to `enforce` per agent, when your own calibration says you're ready.

## Drift

Drift is the counter to repeated probing that each individual turn passes: a server-owned
consecutive-redirect streak per `identityKey`. Any allow resets it to 0; reaching the
threshold blocks the identity for the configured window, and the block verdict carries
`leg: "drift"`. The streak persists across a block — "consecutive" means no allow intervened,
so a window cannot be waited out and then re-probed for free. `unblock` removes the window and
the streak together, which is why the operator reset exists on the admin surface.

## Bring your own port

The six ports are the whole integration surface. Wrap your company encoder as an
`EmbeddingPort`, your fine-tuned classifier as a `DecisionPort`, your existing Postgres as the
four store ports — the cascade, the modes, and the failure semantics come from core and do not
change. [asguard-core](https://github.com/triptip-org/asguard/wiki/asguard-core) documents the
types and the assembly call, `createTopicGuard`; [asguard-umbrella](https://github.com/triptip-org/asguard/wiki/asguard-umbrella)
arms the whole thing with defaults in one call.
