# asguard

**Purpose-scoping guardrails for LLM agents.** asguard decides whether a user request is
within your agent's product mission — travel planner, insurance bot, HR assistant — and
deflects everything else with a deterministic reply, before the request reaches your LLM.

The gate is a tiered, fail-open cascade that runs once per user turn: an embedding fast
path over anchor centroids, the ambiguous slice routed to a decision judge, and a drift
tracker that blocks repeated probing. Provider-neutral by construction — every capability
the core needs is an injected port, and the core ships with zero dependencies. How the
pieces fit: [Architecture](https://github.com/triptip-org/asguard/wiki/Architecture).

## Which package do I install

| Tier | Package | Role |
|---|---|---|
| **Mandatory** | `@triptip-org/asguard` | The front door. One async call, `createAsguard()`, arms the whole cascade with defaults. |
| **Mandatory** | `@triptip-org/asguard-core` | The engine: legs, scorer, drift, types. Zero dependencies. Use it à la carte when you compose your own wiring. |
| **Choose one per leg** | `@triptip-org/asguard-embeddings-google` | Encoder leg — `gemini-embedding-001`. The umbrella's default. |
| **Choose one per leg** | `@triptip-org/asguard-embeddings-openai` | Encoder leg — `text-embedding-3`. |
| **Choose one per leg** | `@triptip-org/asguard-decisions-google` | Judge leg — `gemini-decision-1`. The umbrella's default. |
| **Choose one per leg** | `@triptip-org/asguard-decisions-openai` | Judge leg — structured-output judge. |
| **Optional** | `@triptip-org/asguard-storage-pg` | Postgres/pgvector persistence via `createPgStores()`. Without it, the in-memory default stores apply. |
| **Optional** | `@triptip-org/asguard-nestjs` | NestJS integration: `AsguardModule.forRoot()`, `TopicGuardService`, operator controllers. |
| **Optional** | `@triptip-org/asguard-anchors-generic` | Starter anchor corpus — universal-in social + universal-out perimeter. Usable alone. |
| **Optional** | `@triptip-org/asguard-anchors-travel` | Starter anchor corpus — travel domain. Composes with the generic pack. |
| **Optional** | `@triptip-org/asguard-anchors-hr` | Starter anchor corpus — HR domain. Composes with the generic pack. |
| **Optional** | `@triptip-org/asguard-anchors-account-management` | Starter anchor corpus — account-management domain. Composes with the generic pack. |
| **Dev tools** | `@triptip-org/asguard-bench` | Operator-run benchmark against `@openai/guardrails`. Not a consumer dependency. |

Installing `@triptip-org/asguard` pulls `asguard-core`, the Google pair and
`asguard-storage-pg` transitively — you add an OpenAI adapter only to swap a provider,
passing it in via options. Two further notes: the default mode is `shadow` (every verdict
logged, nothing blocked) — enforcement is an explicit operator action; and every guard
failure is fail-open, degrading to *allow + logged*, never to a broken chat.

## Pages

| Page | What it covers |
|---|---|
| [Home](https://github.com/triptip-org/asguard/wiki/Home) | This page — what asguard is, the install decision. |
| [Architecture](https://github.com/triptip-org/asguard/wiki/Architecture) | The cascade, the six ports, modes, fail-open semantics. |
| [asguard-core](https://github.com/triptip-org/asguard/wiki/asguard-core) | The engine: ports, legs, scorer, drift, verdict types. Zero dependencies. |
| [asguard-umbrella](https://github.com/triptip-org/asguard/wiki/asguard-umbrella) | `createAsguard()` — options, defaults, what it arms. |
| [embeddings-google](https://github.com/triptip-org/asguard/wiki/embeddings-google) | Encoder adapter — `gemini-embedding-001`. |
| [embeddings-openai](https://github.com/triptip-org/asguard/wiki/embeddings-openai) | Encoder adapter — `text-embedding-3`. |
| [decisions-google](https://github.com/triptip-org/asguard/wiki/decisions-google) | Judge adapter — `gemini-decision-1`. |
| [decisions-openai](https://github.com/triptip-org/asguard/wiki/decisions-openai) | Judge adapter — structured output. |
| [asguard-storage-pg](https://github.com/triptip-org/asguard/wiki/asguard-storage-pg) | `createPgStores()` — Postgres/pgvector persistence. |
| [asguard-nestjs](https://github.com/triptip-org/asguard/wiki/asguard-nestjs) | `AsguardModule.forRoot()`, `TopicGuardService`, operator controllers. |
| [anchors-generic](https://github.com/triptip-org/asguard/wiki/anchors-generic) | Starter pack — universal-in / universal-out perimeter. |
| [anchors-travel](https://github.com/triptip-org/asguard/wiki/anchors-travel) | Starter pack — travel domain. |
| [anchors-hr](https://github.com/triptip-org/asguard/wiki/anchors-hr) | Starter pack — HR domain. |
| [anchors-account-management](https://github.com/triptip-org/asguard/wiki/anchors-account-management) | Starter pack — account-management domain. |
| [bench](https://github.com/triptip-org/asguard/wiki/bench) | Operator-run benchmark vs `@openai/guardrails`. |

## Requirements and license

- Node ≥ 22.
- MIT — [LICENSE](https://github.com/triptip-org/asguard/blob/main/LICENSE).

Packages are published under the `@triptip-org/*` npm scope. The public release renames the
scope to `@asguard/*` on npmjs.com; package identity and registry scope are deliberately
decoupled.
