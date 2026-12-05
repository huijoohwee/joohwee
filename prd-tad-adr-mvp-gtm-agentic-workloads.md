---
title: "Agentic Workloads — PRD, TAD, ADR, MVP, GTM"
doc_type: "PRD-TAD-ADR-MVP-GTM"
version: "0.3.0"
revision: "0.3.0"
prd_revision: "0.3.0"
tad_revision: "0.3.0"
adr_revision: "0.3.0"
mvp_revision: "0.3.0"
gtm_revision: "0.3.0"
prior_revision: "0.2.0"
date: "2026-12-05"
lang: "en-US"
frontmatter_contract: "required"
owner: "Offer and Orchestration Function"
continuity_id: "agentic-workloads"
local_rung: "dev-proven"
delivered_rung: "undocumented"
lane: "authoring"
universal_scope: true
runtime_readiness_policy: "fail-closed"
lifecycle_status: "proposed"
demand_status: "unvalidated"
load_policy: "on-demand"
worktree_id: "device-0232231d4a19--agentic-workloads"
agent_id: "spec-updater"
guideline_revision: "3.5.1"
guideline_source: "https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/prd-tad-adr-mvp-gtm-guidelines.md"
reviewed_source_revision: "281947c9ccc6b3cc127450af5f3d0b6f27c042d5"
agenticOsCanvasRenderMode: "2d"
agenticOsCanvas2dRenderer: "graph-canvas"
surfaces: ["graph-canvas", "static-markdown"]
---

# Agentic Workloads — PRD · TAD · ADR · MVP · GTM

One joined artifact at `agentic-workloads@0.3.0`, authored to the governing guideline set v3.5.1 pinned in [TAD-7 Reference implementation](#tad-7-reference-implementation--capability-bindings-guidelines-and-source-registry). Scope: run bounded AI-agent and model workloads (guarded loops, single-writer session state, federated tool calls, durable multi-step flows) on **free-tier edge serverless (`L0`, `$0.00`)** by composing existing portable runtime and federation owners rather than inventing parallel controllers, with a capability-scoped, spend-gated escalation path.

## Authoring Basis & Legend

All governing companion modules, schemas, validators, and sibling repositories were inspected read-only and the `S0` zero-spend workload profile + `14/14` `VCC`/`TAD-9` verification suite were implemented and executed on `2026-12-05` (40-hex digests in [TAD-7 Reference implementation](#tad-7-reference-implementation--capability-bindings-guidelines-and-source-registry) and [TAD-8 Reference implementation](#tad-8-reference-implementation--codebase-grounding-and-reuse-matrix)), closing `G-02`, `G-07`, `G-08`, `G-09`, `G-11`, and `G-12` and narrowing `G-03`, `G-04`, and `G-06` to live cloud window/meter checks. Normative sections stay 100% functional (`universal_scope: true`), confining concrete vendors, repositories, SHAs, and URLs to `"Reference implementation"` headings; neutral owner roles are **`O-RUNTIME`** (upstream zero-dependency portable agent loop, admission, toolkit ledger, host adapters, and `/ # @` dictionary SSOT), **`O-GATEWAY`** (upstream zero-dependency capability manifest validator, `$0`-reserved connector catalog, inbound federated server, and reference digest verifier), and **`O-HOST`** (consumer edge deployment surface). Evidence tags: `[V:S#]` external pricing/limit source in TAD-7 · `[V:G#]` pinned guideline/codebase/receipt fact in TAD-7/TAD-8 · `[D]` derived arithmetic · `[H]` falsifiable hypothesis · `[U]` unmeasured unknown, kept fail-closed. Readiness derivation: `local_rung = dev-proven` (all 10 `authoring`-surface checks `VCC-01`…`VCC-10` + 4 `TAD-9` gates pass reproducibly in [PRD-4](#prd-4-acceptance-criteria-and-verification-condition-contracts) `[V:G4]`, while `VCC-01`'s 7-day live billing window and `VCC-06`'s live cloud 10-min `0 GB-s` meter readback remain pending `HG-1`/`B2`, keeping top-level rung below `runtime-ready`) and `delivered_rung = undocumented` (`B1` and `B2` remain `closed`).

| ID | Capability | Functional Meaning |
|---|---|---|
| `K-EDGE` | edge-isolate runtime | stateless request handler; billed on active CPU ms; strict memory, subrequest, and per-invocation CPU caps |
| `K-ACTOR` | session actor | single-writer stateful object per session/run; embedded transactional store; zero-duration idle hibernation |
| `K-FLOW` | durable workflow engine | multi-step orchestration with leases, alarms, or sleep gates that consume zero CPU while waiting |
| `K-GATE` | tool federation seam | zero-dependency capability resolver and standards-conformant tool server/client catalog without central proxy hops |
| `K-BOX` | container runtime | native-dependency process host; local FOSS rootless isolation at `$0` or spend-gated scale-to-zero remote host |
| `K-SANDBOX` | sandbox runtime | strict capability-dropped, network-isolated execution boundary for untrusted agent-generated code |
| `K-MODEL` | model provider seam | typed adapter across deterministic stub, local FOSS loopback, `$0`-gated free tier, and memory-only BYOK |

## Core Default & Next Outcome

| Field | Record |
|---|---|
| Outcome & rationale | `S0` workload profile (`cpu_ms` + `billed_requests` receipts, `80%`/`100%` shared-account slice guard, `200`-run stub spike) is now `dev-proven` on `L0` (`K-EDGE` + `K-ACTOR`) `[V:G4]`; next bounded outcome wires `S1` `$0`/BYOK live serving-token COGS receipts (`G-05`) and inbound federated tool bind before any paid capacity (`HG-2`) |
| Uncertainty & cheapest test | Local `S0` passed (`p95 cpu_ms = 0 ms <= 8 ms`, `p95` overhead `34 ms`, `12m` actor eviction `0` RPCs, `$0.00` `[V:G4]`); remaining `H1`/`H3` unknowns are `S1` real-prompt serving-token COGS (`G-05`) and live `7d`/`0 GB-s` cloud meter readback (`G-06`, gated on `HG-1`) |
| Threshold, window & stop | `p95` CPU `<= 8 ms`/invocation, `0` idle actor GB-s over `>= 10 min`, and peak day `<= 80%` of configured `20%` owner slice over 200 runs or 7 days; any breach emits `TriggerRecord` for [ADR-002](#adr-002-capability-scoped-escalation-ladder-and-spend-gate) review (`0` spend workarounds without `HG-2`) |
| Bounds & learning loop | Active time `<= 4 h` (`S0` done) / `<= 8 h` (`S0`+`S1`) · spike tokens `0` (`S0` actual `0`) / `<= 100k` (`S1`) · spend `$0.00` · new adapter/host modules `3 <= 3` · core `O-RUNTIME` module delta `0` · minified edge bundle `117,368 B < 500,000 B` `[V:G4]` · Loop: `pain/evidence -> H1/H2 -> E2/E1 -> threshold decision -> next bounded outcome` |

## PRD

### PRD-1 Problem, pain-point mapping, and reuse outcome (C01)

Platform billing and runtime mechanisms are verified `[V:S1..S6, V:G2, V:G4]`, whereas **external operator and end-user willingness to pay is `unvalidated`** across the portfolio (`0` collected revenue, `G-01`). `O-HOST` now composes `O-RUNTIME` and `O-GATEWAY` across `3` thin workload modules (`cpu_ms`/`billed_requests` telemetry, shared-account `80%`/`100%` quota-slice guard, `S2` single-use `resumeToken` durable pause, and `14/14` passing `VCC`/`TAD-9` checks `[V:G4]`), narrowing remaining engineering work to **`S1` live serving-token COGS (`G-05`), workload inbound tool binding, and `HG-1`-gated `7d`/`0 GB-s` cloud meter readbacks** (`G-03`, `G-04`, `G-06`). **Reuse outcome**: consumer hosts (`O-HOST` in [TAD-8 Reference implementation](#tad-8-reference-implementation--codebase-grounding-and-reuse-matrix)) compose one upstream `O-RUNTIME` + `O-GATEWAY` contract by 40-hex pin, eliminating forked `/agent-*` routes, duplicate stores, and parallel controllers (`W3`); clean-environment integration measured `3` commands in `182.307 ms` (`<= 30 active min`, `VCC-10` `[V:G4]`), with savings and demand proven separately.

| ID | Pain point & evidence status | Hook | Break | Fix | Close | Grounded reuse / delta |
|---|---|---|---|---|---|---|
| P1 | Agent loops spend seconds waiting on model/tool I/O; wall-clock compute billing charges for idle wait (`[V:S1,S4,S5,G4]`; buyer pain `unvalidated`, `G-01`) | "Your agent waits 99% of its wall time—who pays?" | Holding wall-billed compute or actor duration across I/O waits | Hold model/tool waits in CPU-billed `K-EDGE`; restrict `K-ACTOR` to short atomic read/commit calls | Receipt logs `cpu_ms` beside `wall_ms` (`VCC-04` `passed`) | Reused `O-RUNTIME` edge + actor adapters; `cpu_ms` receipt live `[V:G4]` |
| P2 | Free-tier `10 ms` CPU, `64 KiB` body, and `50`-subrequest caps break heavy frameworks (`[V:S1,G2,G4]`; local `p95 = 0 ms`, cloud `cpuTime` `[U]` `G-06`) | "Does your harness fit inside 8 ms CPU?" | Bloated dependencies, prompt re-parsing, >40 subrequests | Zero-dep `O-RUNTIME` modules, canonical prefix/digest cache, `<= 40` subrequest cap, `T-CPU` guard | `p95` CPU `0 ms <= 8 ms` (`VCC-03` `passed`) | `0` new core modules; `117,368 B` bundle & `200`-run `S0` proven `[V:G4]` |
| P3 | Unbounded loops, shared-account quota contention, or card-gated SKUs risk surprise spend or sibling outage (`[V:G2,G4]`; live neuron cap `[U]` `G-04`) | "What halts iteration 9 or protects sibling services?" | No breaker; assuming 100% of shared free account pool | `MAX_ITER = 8`, 3-failure breaker, `40k` token/120s wall caps, owner-slice `80%` degrade / `100%` `429` halt | Halted run with `halted:[reason]` (`VCC-02`, `VCC-08` `passed`) | Reused `O-RUNTIME` loop/admission; `80%`/`100%` slice guard proven `[V:G4]` |
| P4 | Missing edge-level CPU/request cost fields make unit margin guesswork (`[V:G2,G4]`; external demand `unvalidated`, `G-01`) | "What did that exact run consume?" | Token-only logs omit `cpu_ms` and `billed_requests` | Extend existing metadata-only toolkit ledger with `cpu_ms` + `billed_requests`; expose `$0` read routes | `/cost.audit` & `/run.status` at `0` tokens (`VCC-05` `passed`) | Extended `O-RUNTIME` toolkit ledger + `13`-mo export (`0` second DB) `[V:G4]` |
| P5 | Idle chat/run sessions either lose context or accrue continuous memory duration (`[V:S2,G2,G4]`; local `12m` wake proven, cloud meter `[U]` `G-06`) | "Does a 30-minute pause bill compute?" | Always-on memory or unhibernated actor | Hibernatable `K-ACTOR` with compacted state (`30-day` operational TTL) + single-use `resumeToken` | `0` idle RPCs over `12 min` (`VCC-06` local `passed`) | Reused `O-RUNTIME` actor + eviction/hibernation contract `[V:G4]` |

### PRD-2 Personas, user stories, delivery reach, and agent-platform readiness (C04)

**Personas & delivery reach**: **Primary user**: solo operator/developer shipping bounded agent features. **End user**: authenticated caller invoking tasks and reading receipts. **Buyer/payer**: `unvalidated` (`G-01`, joined to [TAD-1](#tad-1-component-inventory-ecosystem-contract-and-shared-utility-reuse-c05)). **Browser reach**: standard HTTPS JSON/SSE and in-page tool context (`0` native plugins, `< 500,000 B` bundle). **Mobile reach**: responsive web/PWA and stateless REST/SSE over `<= 64 KiB` payloads. **Offline behavior**: local loopback host, embedded local SQL store, and exported receipts operate 100% offline at `$0`, while remote model/edge calls fail closed with typed degraded status and idempotent replay keys. **Accessibility**: full keyboard/CLI/HTTP parity. **ROI formula**: `ROI Score = (User Impact × Reach) / (Build Hours + Monthly TCO + Token Cost / Month)` = **`unassessed`** across all tiers until `E1`/`E2` measure Reach, Build Hours, and production Token Cost (`G-01`, `G-05`). **Min-viable scope**: `M1`–`M5` on `L0`; excludes `C1`, `C2`, and `W1`–`W4`.

| Tier | ID & User story (`As a … I want … So that …`) | Journey stage | Pain / VCC | ROI Score |
|---|---|---|---|---|
| Must | `M1` As an operator, I want every agent task wrapped in a bounded loop with typed I/O, breaker, and fallback so that runaway calls never burn quota. | Engage | P3 / `VCC-02`, `VCC-07` | `unassessed` |
| Must | `M2` As an operator, I want one atomic receipt per run (`tokens`, `cpu_ms`, `wall_ms`, `billed_requests`, `outcome`) so that unit cost is auditable. | Complete | P1, P4 / `VCC-03`, `VCC-04`, `VCC-10` | `unassessed` |
| Must | `M3` As an end user, I want session state persisted in a hibernating single-writer actor so that pauses cost `$0` and never corrupt state. | Engage, Return | P5 / `VCC-06` | `unassessed` |
| Must | `M4` As an end user or agent, I want discovery, run status, and cost audit routes served at `0` model tokens so that inspection is free. | Discover, Return | P4 / `VCC-05` | `unassessed` |
| Must | `M5` As an operator, I want a fail-closed `$0` cost-evidence and shared-account quota-slice guard (`80%` degrade, `100%` deny, `TriggerRecord`) so that `L0` never bills or starves sibling workloads. | Trigger, Engage | P2, P3 / `VCC-01`, `VCC-08`, `VCC-09` | `unassessed` |
| Should | `S1`–`S3` As an operator or external agent host, I want (`S1`) zero-CPU durable pauses/human gates, (`S2`) cheapest-sufficient routing + canonical-digest caching, and (`S3`) inbound/outbound tool federation without a central proxy tier so that multi-step and federated runs stay minimal-cost. | Discover, Engage, Return | P1, P4 / `S1`–`S2` checks | `unassessed` |
| Could | `C1`–`C2` As an operator, I want (`C1`) capability-dropped untrusted-code sandboxing (`K-SANDBOX`, `HG-3`) and (`C2`) a tool-scoped container host (`K-BOX`, `T-DEP`/`T-MEM` + `HG-2`) when native dependencies exceed isolate caps. | Engage | P2 / deferred | `unassessed` |
| Won't | `W1` self-hosted/provisioned GPU inference · `W2` multi-region active-active · `W3` parallel harness/controller or forked `/ # @` dictionary · `W4` paid edge containers, card-gated blob tiers, or any paid SKU at `L0` without `HG-2`. | — | — | `n/a` |

**Agent-platform readiness & canonical execution order**: `Phase 0` (bounds/TCO) → `Must-tier A: Agentic OS-ready` (`OS Status Surface` read-time views over run state, capabilities, cost rollups, gates, and circuit breakers at `$0` / `0` tokens, zero new DB) → `Must-tier B: AI Agent-ready` (`Agent Discovery Surface` segmented by trust boundary: `$0` public read discovery, authenticated control-plane execution, local host, and browser-embedded read tools) → `Must-tier C: MCP Gateway-ready` (`Gateway Federation Contract` deduplicating `sourceCatalogs[]` via `O-GATEWAY` library-first resolver without a monolithic proxy) → `Follow-on 1` (durable single-use approval tokens) → `Follow-on 2` (`S0`/`S1` live edge proof) → `Follow-on 3` (operator UI projection via existing workspace surface).

| Readiness dimension | Tier | Current local / delivered rung | Blocking gap | Exit check |
|---|---|---|---|---|
| `Agentic OS-ready` | Must A | `runtime-ready` / `undocumented` | Delivery promotion gated behind closed `B1`/`B2` (`HG-1`); local `VCC-04` & `VCC-05` `passed` `[V:G4]` | `HG-1` + `B2` delivery check |
| `AI Agent-ready` | Must B | `runtime-ready` / `undocumented` | Delivery promotion gated behind closed `B1`/`B2` (`HG-1`); local `VCC-05` & `VCC-10` `passed` `[V:G4]` | `HG-1` + `B2` delivery check |
| `MCP Gateway-ready` | Must C | `dev-proven` / `undocumented` | `0`-tok `/tool.gateway.audit` (`4` `sourceCatalogs`) & upstream inbound server built `[V:G4]`; workload `S1` inbound tool bind pending | `S1` inbound federation check |

### PRD-3 Success metrics and economics bounds (C04)

| Metric | Baseline / observed (`2026-12-05`, `v0.3.0`) | Target `[H]` | Window / evaluation cadence |
|---|---|---|---|
| Readiness rung (`local_rung` / `delivered_rung`) | `dev-proven` / `undocumented` (`14/14` local checks passed; `M1`,`M2`,`M4` `runtime-ready` `[V:G4]`) | `runtime-ready` (after `S1` + `7d`/cloud meter) / `production-verified` (after `HG-1` + `B2`) | per release / boundary gate |
| Time-to-value (`TTV` steps) | `3` commands measured (`check:ttv-clean-env` `[V:G4]`) | `<= 3` commands from clean clone to first bounded run + receipt | once per baseline (`VCC-10`) |
| Time-to-value (`TTV` elapsed) | `182.307 ms` (`0.182 s` clean-env quickstart `[V:G4]`) | `<= 30 active min` | once per baseline (`VCC-10`) |
| Billed hosting spend & 12-month TCO (`L0`) | `$0.00` (`117,368 B` minified bundle, `200` `S0` runs `$0.00`; `7d` cloud meter pending `HG-1`/`B2`) | `$0.00` (`12-month TCO = $0.00` on `V1` until `HG-2`) | 7-day spike + monthly audit (`VCC-01`) |
| Token budget & monthly token cost | `0` tokens (`200` `S0` runs); `halted:token_cap` verified at `36,000 <= 40,000` tok; `S1` live COGS `[U]` (`G-05`) | `<= 40,000` tok/run; `$0.00`/mo on stub/local/free tier or BYOK (`HG-2` for pooled paid) | per run + 7-day rollup (`VCC-02`) |
| `p95` edge CPU per invocation | `p50 = 0 ms`, **`p95 = 0 ms`**, `p99 = 1 ms`, `max = 1 ms` (`200` local `K-EDGE` runs `[V:G4]`; cloud `cpuTime` `G-06`) | `<= 8 ms` (hard free-tier ceiling `10 ms` `[V:S1]`) | 200 runs (`VCC-03`) |
| Orchestration wall overhead (`p95`, excl. model wait) | `p50 = 21 ms`, **`p95 = 34 ms`**, `p99 = 50 ms`, `max = 62 ms` (`200` `S0` runs `[V:G4]`) | `<= 100 ms` | 200 stub runs (`S0`) |
| Ledger completeness & bounded termination | `100%` (`200` `S0` + `5` terminal classes + `570` property runs, `0` prompt bodies stored `[V:G4]`) | `100%` runs emit 1 receipt row and terminate by completion or bound | 200 runs + fault suite (`VCC-02`, `VCC-04`) |
| Shared-account owner-slice quota headroom | `80%` (`16k/20k`) degrade & `100%` (`20k/20k`) `429` (`0` dispatches) proven `[V:G4]`; live `7d` pool `[U]` (`G-03`) | peak day `<= 80%` of configured workload slice (default `20%` of account pool) | 7-day daily rollup (`VCC-08`) |
| `ROI Score` | `unassessed` (Reach & real-prompt token COGS unmeasured until `E1` / `S1`, `G-01`, `G-05`) | computed from observed `E1`/`E2` impact, build hours, TCO, and token actuals | post-`E1`/`E2` review |

### PRD-4 Acceptance criteria and Verification Condition Contracts

Every `VCC` translates one `Given / When / Then` acceptance criterion into a deterministic, non-author-adjudicated check. Under `C-ZERO-SPEND`, preflight requires verified `$0` cost evidence (`paidPlanActive: false`, `overagesEnabled: false`, `autoUpgradeEnabled: false`, `request_limit_fail_open: false`) and reserves against an explicit **owner slice** of shared account quotas. Aggregate suite `npm run check:workloads` (`14/14` checks in `30,642.132 ms`, exit `0` `[V:G4]`) satisfies all local `authoring` contracts below; `VCC-01`'s 7-day live billing window and `VCC-06`'s live cloud 10-min `0 GB-s` meter readback remain pending `HG-1`/`B2`.

| VCC | Given / When / Then -> Verifiable end state | Stated check (planned, invocable) | Constraints & bounds | Surface | Evidence Reference |
|---|---|---|---|---|---|
| `VCC-01` | Given `L0` config, when 7 days of `S0`/`S1` runs complete, then billing shows `$0.00`, zero paid SKUs, and `request_limit_fail_open === false`. | `check:billing-zero` | 7 days; before/after meter readback | authoring / delivery | `npm run check:billing-zero` (`[V:G4]`): `passed` (authoring) — `0` blob/container bindings, `117,368 B < 500,000 B` minified bundle, `7` fail-closed `503` policy rejections, `$0.00` across `200` `S0` runs; **`7d` live cloud meter pending `HG-1`/`B2`** |
| `VCC-02` | Given an adversarial looping/oversized task, when `/run.start` executes, then `C-HARNESS` halts at `<= MAX_ITER` (`8`) or 3 consecutive failures with `halted:[reason]`. | `check:loop-fault-injection` | 3 fault fixtures; `<= 40k` tok, `<= 120 s` | authoring | `npm run check:loop-fault-injection` (`[V:G4]`): `passed` — `halted:max_iter` @ `8` steps, `halted:token_cap` (`36,000 <= 40,000` tok), `halted:circuit_breaker` @ step `3`, `halted:wall_cap`, and `> 64 KiB` HTTP `413` |
| `VCC-03` | Given 200 bounded runs on the `S0` stub model, when receipts roll up, then per-invocation `p95` `cpu_ms <= 8` and `p95` overhead `<= 100 ms`. | `check:cpu-p95` | `>= 200` runs; `0` model tokens | authoring | `npm run check:cpu-p95` (`[V:G4]`): `passed` — `200` `S0` runs (`267` actor instances, `0` tok, `$0.00`): `cpu_ms` `p50 = 0 ms`, `p95 = 0 ms <= 8 ms`, `p99 = 1 ms`, `max = 1 ms`; wall overhead `p50 = 21 ms`, `p95 = 34 ms <= 100 ms`, `p99 = 50 ms`, `max = 62 ms`; `billed_requests` `p50 = 8`, `max = 8` |
| `VCC-04` | Given completed, failed, and halted runs, when audited, then `100%` write one atomic `C-LEDGER` row containing `tokens`, `cpu_ms`, `wall_ms`, `billed_requests`, and `outcome`. | `check:ledger-complete` | zero prompt bodies stored | authoring | `npm run check:ledger-complete` (`[V:G4]`): `passed` — `100%` across `completed`/`failed`/`canceled`/`halted:*`/`429` (`5` classes + `30` edge + `540` property runs) wrote `1` atomic `agent-workload-receipt/v1` row, `0` raw prompts/keys stored, `13`-mo rollup + `35`-line NDJSON export |
| `VCC-05` | Given `/run.status`, `/run.query`, `/run.trace`, `/cost.audit`, `/tool.gateway.audit`, and discovery calls, when invoked, then model-call counter delta is `0` (`$0.00`). | `check:read-routes-zero-token` | `0` prompt + `0` completion tokens | authoring | `npm run check:read-routes-zero-token` (`[V:G4]`): `passed` — `8` invocations across discovery card, status readiness, `/run.status`, `/run.query`, `/run.trace` (`<= 32` spans), `/cost.audit`, and `/tool.gateway.audit` (`4` deduplicated `sourceCatalogs`): `modelDispatchDelta = 0`, `0` prompt/completion tok |
| `VCC-06` | Given an active session actor, when idle `>= 10 min`, then hibernated actor duration increment is `0 GB-s` and state resumes intact on wake. | `check:idle-duration` | platform usage readback + eviction test | authoring | `npm run check:idle-duration` (`[V:G4]`): `passed` (authoring) — actor eviction across `720,000 ms` (`12 min >= 10 min`) recorded `0` idle RPCs/writes, restored `turn = 2` via single-use `S2` `resumeToken` (`409` on replay), `30d` TTL alarm purge; **live `10m` cloud `0 GB-s` meter pending `HG-1`/`B2`** |
| `VCC-07` | Given injected `429`, `5xx`, or `25 s` model timeout, when `C-PROVIDER` dispatches, then a typed fallback returns within `10 s` (after timeout/error) with zero blind replay of non-timeout mutations. | `check:provider-fault` | 3 fault modes; cost logged | authoring | `npm run check:provider-fault` (`[V:G4]`): `passed` — injected `429`, `5xx`, and `25 s` timeout returned typed fallback in unclamped `max 295 ms <= 10,000 ms` with incurred prompt tok logged, canonical-digest cache hit at `0` tok (`cache_hits = 1`), `0` blind non-timeout mutation replays (`409`) |
| `VCC-08` | Given simulated owner-slice counters at `80%` and `100%`, when a run arrives, then `80%` degrades to stub/cached/compact mode and `100%` returns `429` refusal with `$0` provider dispatch. | `check:quota-guard` | shared-account slice `<= 20%` default | authoring | `npm run check:quota-guard` (`[V:G4]`): `passed` — `20%` slice (`20,000`/`100,000` req/day): `< 80%` (`0.05`) `normal`, `80%` (`16,000/20,000`) `degraded` (`stub-s0` + `T-QUOTA`), `100%` (`20,000/20,000`) HTTP `429` (`0` model dispatches, `$0.00`, `halted:quota_slice_exhausted` receipt) |
| `VCC-09` | Given a breach of `T-QUOTA`, `T-CPU`, `T-MEM`, or `T-DEP`, when observed, then `C-GUARD` persists an immutable `TriggerRecord` referencing [ADR-002](#adr-002-capability-scoped-escalation-ladder-and-spend-gate). | `check:trigger-record` | all 4 trigger codes exercised | authoring | `npm run check:trigger-record` (`[V:G4]`): `passed` — all `4` codes (`T-CPU`, `T-DEP`, `T-MEM`, `T-QUOTA`) emitted write-once `agent-workload-trigger/v1` citing `ADR-002` + `HG-2` (`stored: false` on overwrite; `observedValue = 9.2` & digest preserved) |
| `VCC-10` | Given a clean environment, when an operator follows the quickstart, then first bounded run + `/cost.audit` receipt completes in `<= 3` steps and `<= 30 active min`. | `check:ttv-clean-env` | fresh checkout; timed transcript | authoring | `npm run check:ttv-clean-env` (`[V:G4]`): `passed` — clean temp dir quickstart completed bounded `/run.start` + `$0` `/cost.audit` receipt in `3` commands (`<= 3`, exit `[0,0,0]`) and `182.307 ms` (`0.182 s << 30 active min`, `receiptCpuMs = 0.776`, `billed_requests = 8`) |

## TAD

### TAD-1 Component inventory, ecosystem contract, and shared utility reuse (C05)

**Overview, journey mapping & acyclic dependency order**: `C-ROUTER` authenticates `/run.start` and caps payload bytes → `C-GUARD` verifies `$0` provider evidence and reserves shared-account owner-slice headroom → `C-HARNESS` runs `<= 8` stateless iterations over `C-PROVIDER` and federated `C-GATEWAY` tools while `C-ACTOR` executes millisecond read/commit transactions and writes one atomic `C-LEDGER` receipt (`Trigger` → `WFL-1`/`ORC-1`; `Discover` → `DAT-1`/`$0` reads; `Engage` → `WFL-1`/`ORC-1`/`TOP-1`; `Complete` → `DAT-1`/`ORC-1`; `Return` → `$0` audit/cancel/wake). Build/import order stays strictly `portable contract (O-RUNTIME / O-GATEWAY) -> domain owner -> transport adapter -> consumer host (O-HOST)` (`0` side effects on import; value-moving payment flows inapplicable at `$0` `L0`).

| Component ID | Capability & SVO responsibility | Single owner | Grounded reuse decision & smallest delta | Local rung | Delivered rung | MVP |
|---|---|---|---|---|---|---|
| `C-ROUTER` | Edge router validates auth, `64 KiB` body cap, and `request_limit_fail_open: false` | `O-HOST` + `O-RUNTIME` adapter | **reuse + thin bind** (wired canonical `/run.*`, `/cost.audit`, `$0` discovery & slice headers `[V:G4]`) | `runtime-ready` | `undocumented` | Must |
| `C-HARNESS` | Portable runner enforces typed I/O, `MAX_ITER`, 3-failure breaker, caps, and fallback | `O-RUNTIME` | **reuse + additive profile** (`0` new core modules; `MAX_ITER = 8`, 3-failure breaker & `40k` tok cap live `[V:G4]`) | `runtime-ready` | `undocumented` | Must |
| `C-ACTOR` | Session actor serializes single-writer state commits and hibernates when idle | `O-RUNTIME` actor adapter | **reuse** (`12m` eviction/wake & `30d` TTL proven locally `[V:G4]`; cloud `0 GB-s` meter pending `HG-1`/`B2`) | `dev-proven` | `undocumented` | Must |
| `C-LEDGER` | Toolkit ledger persists metadata-only per-run cost receipts and zero-token rollups | `O-RUNTIME` inside `C-ACTOR` | **extend-owner** (`cpu_ms`, `billed_requests`, `13-month` rollup & NDJSON export proven `[V:G4]`) | `runtime-ready` | `undocumented` | Must |
| `C-GUARD` | Admission guard enforces `$0` preflight, `<= 40` subrequests, `80%` degrade, `100%` `429`, and `TriggerRecord` | `O-RUNTIME` + `O-GATEWAY` | **reuse + extend** (`80%`/`100%` slice guard, `7` fail-closed `503` checks & `4` `TriggerRecord`s proven `[V:G4]`) | `runtime-ready` | `undocumented` | Must |
| `C-PROVIDER` | Model adapter routes stub, local FOSS, `$0` free-tier, and memory-only BYOK calls with cache | `O-RUNTIME` + `O-GATEWAY` | **reuse + extend** (`S0` stub, canonical-digest cache & `<= 295 ms` unclamped fault fallback proven `[V:G4]`; `S1` COGS `G-05` open) | `dev-proven` | `undocumented` | Must |
| `C-FLOW` | Durable scheduler coordinates multi-step leases, alarms, and human-review pauses | `O-RUNTIME` durable worker | **reuse** portable `S2` single-use `resumeToken` pause/wake proven `[V:G4]`; **defer** native `K-FLOW` (`HG-3`) | `dev-proven` | `undocumented` | Should |
| `C-GATEWAY` | Federation seam validates manifests, qualifies `$0` SKUs, and serves/consumes tool catalogs | `O-GATEWAY` | **reuse** `0`-tok `/tool.gateway.audit` + upstream inbound server built `[V:G4]`; workload `S1` inbound bind next | `dev-proven` | `undocumented` | Should |
| `C-TOOLHOST` | Container runner executes native-dependency tools outside isolate caps | `O-RUNTIME` local FOSS / `K-BOX` | **reuse** local rootless FOSS container at `$0`; **defer** remote `K-BOX` (`T-DEP`/`T-MEM` + `HG-2`) | `undocumented` | `undocumented` | Could |
| `C-SANDBOX` | Sandbox isolates untrusted generated code with dropped capabilities and `--network=none` | `O-RUNTIME` local FOSS / `K-SANDBOX` | **reuse** local rootless FOSS adapter; **forbid** paid edge containers at `L0` (`HG-2` + `HG-3`) | `undocumented` | `undocumented` | Could |

| Participant / job | Value exchange / payer | Native owner | Interface / authority | Evidence / open gap | Cost, privacy & exit |
|---|---|---|---|---|---|
| Operator: ships bounded agent features | Predictable `$0` `L0` hosting + per-run COGS receipts; payer `unvalidated` | `O-RUNTIME`, `O-HOST` | Canonical `/ # @` register; spend authority solely via `HG-2` | `14/14` local checks passed `[V:G4]`; `G-01`, `G-05`, cloud `G-06` open | MIT/FOSS core; portable JSON/NDJSON/SQL receipt export |
| End user: invokes bounded tasks | Task outcome + transparent status/cost readback | `C-ROUTER` | Authenticated `/run.start`, `/run.status`, `/run.cancel` | Pain/WTP `unvalidated` (`G-01`); `VCC-02`..`06` local `passed` `[V:G4]` | Prompts not stored by default (`HG-4`); `30-day` session purge |
| External agent / tool caller | `$0` discovery + federated tool invocation | `O-GATEWAY` (`C-GATEWAY`) | Read-only discovery (`0` tok); prepare-only/gated effects | `VCC-05` & upstream inbound server built `[V:G4]`; `S1` bind next | Library-first (`0` proxy tax); standard protocol schemas |
| Model & platform providers | Compute / inference under `$0` free cap or BYOK | `C-PROVIDER`, `C-ACTOR` | `verifyProviderCostEvidenceBeforeCall` preflight | `VCC-01`,`07`,`08` `passed` `[V:G4]`; live `7d` & COGS `G-03`..`G-05` open | Swap model via `C-PROVIDER`; re-host via portable SQL/adapters |
| Evaluator (mechanical assurance) | Deterministic check verdicts -> Readiness Ladder rungs | CI / script checks | Surfaced check transcripts & exit codes | Authoring validators + `14/14` `check:workloads` passed `[V:G4]` | Never self-graded by authoring agent (`G-12` closed) |

### TAD-2 Flow classification, architecture diagrams, and Diagram Register

| Stage | Action | Touchpoint | Pain point | Opportunity |
|---|---|---|---|---|
| Trigger | Caller submits bounded task with `@agent:<id>` and `@input:<json>` | `/run.start` on `C-ROUTER` | `P2`, `P3` unbounded burn or sibling quota exhaustion | Pre-dispatch `$0` proof + owner-slice check (`C-GUARD`) |
| Discover | Caller or external agent inspects capabilities, status, or cost | `/run.status`, `/cost.audit`, tool card | `P4` paid or opaque status/discovery paths | Guaranteed `$0` / `0`-token read-time projections |
| Engage | Stateless harness iterates model + prepare-only/authorized tools | `C-HARNESS` + `C-PROVIDER` + `C-ACTOR` | `P1`, `P5` billed idle wait & session loss | CPU-only wait in `K-EDGE`; millisecond commits in `K-ACTOR` |
| Complete | Run finishes or halts on bound, committing receipt | `C-ACTOR` + `C-LEDGER` | `P3`, `P4` silent truncation or missing `cpu_ms` | Atomic state + receipt write (`tokens`, `cpu_ms`, `billed_requests`) |
| Return | Caller audits rollups, cancels, or resumes a paused durable step | `/cost.audit`, `/run.cancel`, `C-FLOW` | `P5` idle polling spend between waves | Hibernated `0 GB-s` actor + alarm/lease wake |

**Diagram JRN-1** · Class: Journey stage map · Notation: flowchart LR · Surface: graph-canvas · Version: 1 — 2026-12-05
**Caption**: All five canonical user-journey stages project left-to-right from `/run.start` admission through `$0` discovery, CPU-billed engagement, and atomic receipt commit to `$0` audit or hibernated wake.

```mermaid
flowchart LR
  caller["Task caller<br/>Actor · External"]
  stg_trig["Trigger<br/>Stage · /run.start"]
  stg_disc["Discover<br/>Stage · $0 read & card"]
  stg_eng["Engage<br/>Stage · bounded loop"]
  stg_comp["Complete<br/>Stage · atomic receipt"]
  stg_ret["Return<br/>Stage · /cost.audit or wake"]
  caller -->|"submits task"| stg_trig
  stg_trig -->|"admitted"| stg_disc
  stg_disc -->|"invokes"| stg_eng
  stg_eng -->|"commits"| stg_comp
  stg_comp -->|"audits or wakes"| stg_ret
```

**Workflow (`WFL-1`)**: **Trigger**: authenticated `POST` `/run.start` `#mutating` `@agent:<id>` `@input:<json>`. **Actors**: Caller (`U`), Edge Guard/Harness (`E`), Actor Ledger (`A`), Model Provider (`P`). **Happy path**: auth + `64 KiB` check → `$0` cost-evidence + `< 80%` slice reservation → short state read → stateless model/tool loop (`<= 8` steps) → atomic state + receipt commit → typed `200` response. **Alternate path**: slice in `80%..99%` → `C-GUARD` selects degraded compact/cached/stub policy + `T-QUOTA` warning. **Error path**: `100%` slice returns `429` (`0` model calls); model `429`/`5xx`/timeout returns typed fallback within `10 s` (`halted:[reason]`). **Postconditions**: exactly one `C-LEDGER` row exists for `runId`, `C-ACTOR` holds zero open I/O waits, and `C-GUARD` reservation is settled.

**Diagram WFL-1** · Class: User workflow · Notation: sequenceDiagram · Surface: static-markdown · Version: 1 — 2026-12-05
**Caption**: Stateless edge orchestration holds external model latency outside the single-writer actor, guaranteeing atomic receipt persistence across happy, degraded, and halted paths (non-projecting sequence view).

```mermaid
sequenceDiagram
  actor U as Caller
  participant E as C_ROUTER_GUARD_HARNESS
  participant A as C_ACTOR_LEDGER
  participant P as C_PROVIDER
  U->>E: "/run.start + @agent + @input"
  E->>A: "reserve slice + read state (short tx)"
  E->>P: "stateless model call (<=25s, <100% slice)"
  P-->>E: "typed response or fault"
  E->>A: "atomic commit state + receipt (incl. 429/halt)"
  A-->>U: "typed output, fallback, or 429 + receipt"
```

| Stage | Owner ID | Input format | Output format | Persistence & retention | Error handling |
|---|---|---|---|---|---|
| Ingest | `C-ROUTER` + `C-GUARD` | HTTPS JSON (`<= 64 KiB`) + auth | Validated `RunRequest` + `SHA-256` digest | Transient in memory; prompt body never persisted by default (`HG-4`) | `401` auth, `413` body cap, `429` slice cap |
| Transform | `C-HARNESS` + `C-PROVIDER` | Compact state + typed prompt | Typed step output + normalized cost log | Prefix/response digest cache (TTL-bounded); transient tool results | 3-failure breaker; `10 s` typed fallback (`VCC-07`) |
| Store | `C-ACTOR` + `C-LEDGER` | Idempotent `runId + step` batch | Committed state + `agent-toolkit-run/v1` row | Transactional actor SQLite: `30-day` idle session TTL; `13-month` exported cost rollups | Single-writer atomic rollback; replay by idempotency key |
| Serve | `C-ROUTER` (`$0` reads) | `/run.status` or `/cost.audit` query | Redacted JSON status, 32-span trace, or cost rollup | Read-time query (`0` model tokens, zero new DB) | Partial-source warning in `unavailableSources[]` |

**Diagram DAT-1** · Class: Data flow · Notation: flowchart LR · Surface: graph-canvas · Version: 1 — 2026-12-05
**Caption**: Prompts and raw tool payloads remain transient in stateless edge memory while only SHA-256 digests, compacted session state, and per-run cost receipts persist in the actor store.

```mermaid
flowchart LR
  caller_in["Caller input<br/>Producer · External"]
  ing_edge["C_ROUTER + C_GUARD<br/>Consumer · Service"]
  xf_harn["C_HARNESS + C_PROVIDER<br/>Router · Function"]
  st_actor["C_ACTOR + C_LEDGER<br/>Store · DB · regional actor SQL"]
  srv_read["Zero-token read API<br/>Gateway · API"]
  caller_in -->|"JSON <=64KiB"| ing_edge
  ing_edge -->|"validated request + digest"| xf_harn
  xf_harn -->|"compacted state + receipt"| st_actor
  st_actor -->|"status & rollup · $0"| srv_read
```

**Orchestration / harness (`ORC-1`)**: AI pipeline: Bounded Edge Agentic Loop · Topology pattern: Agentic loop · Max iterations: 8 · Circuit-breaker: 3 consecutive failed iterations or `40,000`-token / `120 s` wall cap hit · Token budget: `2,400` avg prompt + `600` avg completion @ `30%` prefix/digest cache hit = `$0.00`/call on `S0` stub, local FOSS loopback, or `$0`-gated free tier (metered serving COGS recorded in `S1`, `G-05`). Cost log schema: `{ model, prompt_tokens, completion_tokens, cache_hits, estimated_cost_usd, cpu_ms, billed_requests }`.

| Role | Component ID | Input schema | Output schema | Cost log | Fallback |
|---|---|---|---|---|---|
| Dispatcher | `C-ROUTER` + `C-GUARD` | `RunRequest { agentId, input, idempotencyKey }` | Admitted `GuardedContext` or `Refusal` | `$0` refusal/admission span | `429` / `503` typed refusal (`0` model tokens) |
| Executor | `C-HARNESS` + `C-PROVIDER` | `GuardedContext + SessionSnapshot` | `TurnResult { output, status, haltReason }` | ✓ required per call & run | Degraded response on timeout/fault (`<= 10 s`) |
| Observer | `C-LEDGER` (in `C-ACTOR`) | `CostLog` stream + `TriggerRecord` | Atomic receipt row + quota rollup | — (stores cost log) | Fail-closed commit error surfaces to caller |
| Consumer | Caller / `OS Status` view | `TurnResult` or `/run.status` / `/cost.audit` | Rendered JSON outcome + receipt | `$0` (`0` tokens on reads) | Typed upstream degraded/halted envelope |

**Diagram ORC-1** · Class: Orchestration / harness flow · Notation: flowchart LR · Surface: graph-canvas · Version: 1 — 2026-12-05
**Caption**: All four harness roles are rendered with an explicit max-8 loop cluster, mandatory cost-log edge to the observer, dotted degraded fallback to the consumer, and a `$0` zero-token read bypass.

```mermaid
flowchart LR
  trig["Caller request<br/>Actor · External"]
  disp["C_ROUTER + C_GUARD<br/>Dispatcher · Service"]
  subgraph loop_1["Agentic loop · max 8 · breaker: 3 failures or 40k tok or 120s"]
    exec["C_HARNESS + C_PROVIDER<br/>Executor · Service"]
    gate{"Exit or cap met?<br/>Router · Condition"}
  end
  obs["C_LEDGER in C_ACTOR<br/>Observer · Store"]
  cons["Caller & OS Status view<br/>Consumer · API"]
  trig -->|"RunRequest"| disp
  trig -->|"read /run.status · $0 · 0 tok"| obs
  disp -->|"admitted prompt"| exec
  exec -->|"step result"| gate
  gate -->|"continue <8"| exec
  gate -->|"done or halted"| cons
  exec -->|"cost log + cpu_ms"| obs
  obs -->|"receipt · $0 · 0 tok"| cons
  exec -.->|"fallback · typed degraded"| cons
```

**Topology (`TOP-1`) — Version 1 (`2026-12-05`)**: Boundaries: `L0` default zero-spend edge + local loopback boundary (`active` design) and `L2` spend-gated container toolhost boundary (`planned/deferred` behind `HG-2`; local dev uses `$0` FOSS rootless container isolation).

| Node | Role | Type | Lane | Connects to | Connection type | Data residency |
|---|---|---|---|---|---|---|
| `edge_svc` (`C-ROUTER`+`C-HARNESS`+`C-GUARD`) | Router | Service | Authoring / Delivery | `actor_db`, `flow_sched`, `model_api`, `box_host` | sync HTTPS / RPC | stateless regional edge isolate (transient RAM) |
| `actor_db` (`C-ACTOR`+`C-LEDGER`) | Store | DB | Authoring / Delivery | `edge_svc` | sync transactional RPC + hibernated WS | single-writer regional actor SQLite (`30d` state / `13mo` rollup) |
| `flow_sched` (`C-FLOW`+`C-GATEWAY`) | Gateway | Service | Authoring / Delivery | `edge_svc`, `actor_db` | async lease / alarm + Streamable HTTP | actor-backed lease metadata (zero prompt payloads) |
| `model_api` (`C-PROVIDER` target) | Producer | Service | Authoring / Delivery | `edge_svc` | sync HTTPS JSON / loopback HTTP | stateless provider endpoint or local device loopback |
| `box_host` (`C-TOOLHOST` / `C-SANDBOX` · deferred) | Consumer | Function | Authoring (local FOSS) | `edge_svc` | gated HTTPS relay (`HG-2`) or local stdio | ephemeral `--read-only` rootless FS (`0` persisted state) |

**Diagram TOP-1** · Class: Runtime topology · Notation: flowchart TB · Surface: graph-canvas · Version: 1 — 2026-12-05
**Caption**: Default `L0` execution stays inside the zero-spend edge and single-writer actor boundary; `zone_l2` (`box_host`) is a non-active deferred escalation target gated on `T-DEP`/`T-MEM` and `HG-2`.

```mermaid
flowchart TB
  subgraph zone_l0["Default L0 boundary · $0 edge isolate + regional actor SQL"]
    edge_svc["C_ROUTER + C_HARNESS + C_GUARD<br/>Router · Service"]
    actor_db["C_ACTOR + C_LEDGER<br/>Store · DB · regional actor SQL"]
    flow_sched["C_FLOW + C_GATEWAY<br/>Gateway · Service"]
  end
  subgraph zone_l2["Deferred L2 boundary · planned container host gated by HG-2"]
    box_host["C_TOOLHOST + C_SANDBOX · deferred<br/>Consumer · Function"]
  end
  model_api["K_MODEL endpoint or FOSS loopback<br/>Producer · External"]
  edge_svc -->|"short read/commit RPC"| actor_db
  edge_svc -->|"lease wake & tool resolve"| flow_sched
  flow_sched -->|"checkpoint"| actor_db
  edge_svc -->|"stateless inference"| model_api
  edge_svc -.->|"deferred T-DEP / T-MEM + HG-2"| box_host
```

**Diagram LANE-1** · Class: Lane & deploy boundary · Notation: flowchart LR · Surface: graph-canvas · Version: 1 — 2026-12-05
**Caption**: Promotion across `authoring`, `mirror`, and `delivery` passes exclusively through closed gateways `b_1` and `b_2` with dotted rollback paths and zero direct authoring-to-delivery mutation; paired with [TAD-6](#tad-6-lanes-deploy-boundary-register-and-human-gates).

```mermaid
flowchart LR
  subgraph lane_a["Authoring lane · local git worktree"]
    auth["Worktree + deterministic checks<br/>Producer · Service"]
  end
  subgraph lane_m["Mirror lane · staging / integration"]
    mirror["Protected mirror candidate<br/>Consumer · Service"]
  end
  subgraph lane_d["Delivery lane · public edge"]
    deliver["Production edge surface<br/>Gateway · CDN"]
  end
  b_1["Boundary B1 · HG-1<br/>Gateway · closed"]
  b_2["Boundary B2 · HG-1<br/>Gateway · closed"]
  auth -->|"promote · gated"| b_1
  b_1 -->|"promote · gated"| mirror
  mirror -->|"promote · gated"| b_2
  b_2 -->|"promote · gated"| deliver
  mirror -.->|"rollback · git revert"| auth
  deliver -.->|"rollback · prior pin"| mirror
```

**Diagram Register** (`projected 27 nodes, 29 edges, 6 clusters`; `0` render tokens):

| Diagram | Class | Notation | Surface | Projects | Nodes | Edges | Clusters | Version |
|---|---|---|---|---|---|---|---|---|
| `JRN-1` | Journey stage map | flowchart LR | graph-canvas | yes | 6 | 5 | 0 | 1 |
| `WFL-1` | User workflow | sequenceDiagram | static-markdown | no | 0 | 0 | 0 | 1 |
| `DAT-1` | Data flow | flowchart LR | graph-canvas | yes | 5 | 4 | 0 | 1 |
| `ORC-1` | Orchestration / harness flow | flowchart LR | graph-canvas | yes | 6 | 9 | 1 | 1 |
| `TOP-1` | Runtime topology | flowchart TB | graph-canvas | yes | 5 | 5 | 2 | 1 |
| `LANE-1` | Lane & deploy boundary | flowchart LR | graph-canvas | yes | 5 | 6 | 3 | 1 |

### TAD-3 Deployment-model TCO and free-tier envelope (C06, C12)

*Status: `incomplete discovery sketch` — hosting TCO is separated from serving-token COGS (`G-05`), never blended across deployment models.* **Run Profile P** `[H]`: `20 s` wall, `30 ms` edge CPU, `4` model iterations, `1` edge request + `5` short actor RPCs (`6` billed requests, `0.05 s × 0.125 GiB = 0.00625 GB-s` active actor duration), `40 MB` working set, `1 vCPU / 2 GiB` container baseline; list rates from `S1`–`S6` ([TAD-7 Reference implementation](#tad-7-reference-implementation--capability-bindings-guidelines-and-source-registry)), excluding egress and token COGS. **Shared-account free-tier envelope (`V1`)**: full account pools (`100,000` req/day ÷ `6` combined edge+actor req = `16,666` runs/day conservative bound if pooled, or `20,000`/day on the `5`-RPC actor pool if metered separately; `13,000 GB-s`/day = `2,080,000` designed runs/day vs `5,200` `V2w` runs/day `[D]`) are **shared across sibling workloads** (`G-03`), so `C-GUARD` defaults to an explicit **`20%` owner slice** (`20,000` req/day ≈ **`3,333` runs/day** conservative `[D]`), degrading at `80%` (`2,666` runs/day) and halting at `100%` (`429`).

| Variant | Deployment model class | Variable / 1k runs | Fixed / mo | 12-mo hosting TCO (`100k` runs/mo) | Ops burden | Included quota & billable boundary |
|---|---|---|---|---|---|---|
| `V0-FOSS` | **Provisioned / Self-Managed FOSS** (local/owned host + embedded SQL + rootless container) | `$0.00` `[D]` | `$0.00` incremental on owned host | `$0.00` incremental (host power/uptime operator-borne) | Med–High (OS patching, uptime, TLS/tunnel) | Hard `$0` provider bill; bounded by local CPU/RAM; zero external SLA |
| `V1` | **Managed / Serverless `L0` default** (free-tier `K-EDGE` + short-tx `K-ACTOR`) | `$0.00` `[V:S1,S2]` | `$0.00` | `$0.00` (`<= 3,333` runs/day on `20%` slice ≈ `100k`/mo) `[D]` | Low (zero host ops; slice guard monitoring) | Shared account pool (`100k` req/day, `13k` GB-s/day); `10 ms` CPU cap; card-gated blob & paid edge containers **forbidden** |
| `VH` | **Hybrid / Consolidated** (`V1` `L0` edge control/read plane + `V0-FOSS` owned-host rootless tool relay) | `$0.00` `[D]` | `$0.00` incremental | `$0.00` incremental `[D]` | Med (relay availability + auth bridge) | Preserves `$0` edge reads/state while offloading heavy native tools without `HG-2` cloud spend |
| `V2` | **Managed / Serverless paid edge, designed** (short actor tx, `0.00625 GB-s`/run) | `≈ $0.001728` `[D]` | `$5.00` base plan `[V:S1,S3]` | `≈ $60.00` net within included quotas (`≈ $62.07` gross: `$60` base + `$2.07` list variable) `[D]` | Low | Requires `HG-2`; stateless `K-EDGE` I/O wait remains unbilled `[V:S1]` |
| `V2w` | **Managed / Serverless paid edge, anti-pattern** (actor holds `20 s` wait = `2.5 GB-s`/run) | `≈ $0.032900` `[D]` | `$5.00` base plan `[V:S1,S3]` | `≈ $99.48` gross before included quotas (`$60` base + `$37.50` actor duration + `$1.98` req/CPU list variable; `250k GB-s/mo` crosses `400k GB-s/mo` actor inclusion above `160k` runs/mo) `[D]` | Low | `≈ 19×` `V2` variable cost `[D]`; rejected by [ADR-004](#adr-004-stateless-io-wait-and-single-writer-actor-ledger) |
| `V3a` | **Managed container, request-billed, concurrency 1** (`1 vCPU / 2 GiB`) | `≈ $0.580400` `[D]` | `$0.00` | `≈ $696.48` gross before free tier `[D]` | Low–Med (image CVE & cold-start tuning) | `≈ 336×` `V2` variable cost `[D]`; requires billing account (`fail-C-ZERO-SPEND`, `G-13`) |
| `V3b` | **Managed container, request-billed, concurrency 50** (`1 vCPU / 2 GiB`) | `≈ $0.012000` `[D]` | `$0.00` | `≈ $14.40` gross before free tier `[D]` | Med (concurrency & memory saturation tuning) | Viable `L2` target per tool behind `HG-2` when `40 MB × 50` fits `2 GiB` |
| `V4` | **Provisioned container, instance-billed `24×7`** (`1 vCPU / 2 GiB`, `30 d`) | `≈ $0.5702` @ `100k`/mo (`$0.1140` @ `500k`/mo) `[D]` | `≈ $57.02` gross (`~$5` free credit) `[D]` | `≈ $684.29` gross (`~$624` net) `[D]` | Med | Only justified for steady high-utilization `L3` load (`HG-2`) |
| `V5` | **Provisioned GPU container `24×7`** (excluded `W1`) | `n/a` | `≈ $483.93`/30d GPU alone (`$0.6721`/h) `[D]` | `≈ $5,807+`/yr GPU alone `[D]` | High | Excluded (`W1`); GPU requires instance-based billing `[V:S5]` |

### TAD-4 Budgets, ceilings, and module caps

| Ceiling | Enforced value | Owner | Conformance finding if violated |
|---|---|---|---|
| `MAX_ITER` & circuit-breaker | `8` max iterations (target mean `4`); breaker on `3` consecutive failures | `C-HARNESS` | `unbounded-loop` (`blocker`) |
| Per-run token & wall caps | `<= 40,000` tokens (`in + out`); `<= 120 s` wall; `<= 64 KiB` request body | `C-HARNESS`, `C-ROUTER` | `unbounded-loop` |
| Per-invocation subrequests & CPU | `<= 40` subrequests (below `50` platform cap `[V:G2]`); target `p95 <= 8 ms` CPU (`10 ms` cap) | `C-GUARD`, `C-HARNESS` | `unproven-claim` / `T-CPU` |
| Shared-account quota-slice guard | Reserve owner slice (`<= 20%` default); degrade at `80%`, `429` halt at `100%` | `C-GUARD` | `unimplemented-guideline` |
| Discovery & read routes | `0` model tokens (`$0.00`) on all status, trace, cost, and tool-card reads | `C-ROUTER`, `C-GATEWAY` | `paid-read-path` |
| Core runtime & artifact budgets | `0` new core modules in `O-RUNTIME` (`28`-module / `300,000 B` cap); `< 500,000 B` edge bundle; `< 600` lines/file; `0 B` always-load doc delta; `$0` spend until `HG-2` | `O-RUNTIME`, `O-HOST`, Operator | `ungated-promotion` / budget check failure |

### TAD-5 Invocation Register (canonical shared dictionary join)

`O-RUNTIME` is the sole canonical owner of `/`, `#`, and `@` grammar and dictionaries (`0` local route forks; `/` and `#` forbid inline whitespace or `:` arguments; dynamic values pass exclusively via `@<name>:<argument>` `<= 1,024` chars `[V:G2]`). `v0.1.0` forked tokens (`/agent-*`, `#run-[id]`, `@agent-[name]`), inline `/` or `#` arguments, mutating `#`/`@` calls, anonymous `/run.start`, and uncatalogued tools are **unsupported**.

| Canonical token | Kind & paired modifiers | Capability / dispatch owner | Mode | Token cost | Principal & authority boundary |
|---|---|---|---|---|---|
| `/run.start` | `/` command + `#mutating` `@agent:<id>` `@input:<json>` (peers: `/agent.swarm`, `/agent.toolkit`) | Bounded run start (`C-ROUTER` → `C-GUARD` → `C-HARNESS`) | effect (bounded) | metered (`<= 40k` tok; `$0` preflight) | Authenticated caller; `C-GUARD` slice & ceilings apply |
| `/run.status` | `/` command + `#read-only` `@input:<json>` (peers: `/run.query`, `/run.trace`) | Single-run status, query, and 32-span trace (`C-ACTOR` read) | read-only | `0` (`$0.00`) | Authenticated run owner or operator |
| `/cost.audit` | `/` command + `#read-only` `#token-economics` `#tco` `@cost-log` `@operator` (peer: `/tool.gateway.audit` `#tool-gateway` `@tool-gateway` `@runtime-proof`) | Cost receipt & gateway rollup audit (`C-LEDGER` read) | read-only | `0` (`$0.00`) | Operator or scope owner |
| `/run.cancel` | `/` command + `#mutating` `@input:<json>` (peer: `/run.retry`) | Idempotent run halt or bounded retry (`C-HARNESS` / `C-ACTOR`) | effect (`0`-token control) | `0` (`$0.00`) | Run owner or operator |
| `#read-only` / `#mutating` | `#` semantic filters (with `#harness`, `#token-economics`, `#durable-execution`, `#stateful-agent`) | Deterministic pre-dispatch filter (`O-RUNTIME` catalog) | filter | `0` (`$0.00`) | Static SHA-256-locked dictionary (`<= 512` entries) |
| `@agent:` / `@input:` | `@` bindings (`@agent:<id>`, `@input:<json>`, `@skill-registry`, `@local-harness`, `@cost-log`) | In-isolate definition lookup & opaque JSON argument carrier | prepare-only | `0` (`$0.00`) | Validated by `parseInvocationToken`; discovery grants zero effect authority |

### TAD-6 Lanes, Deploy Boundary Register, and human gates

Lanes: `authoring` (`development Lane`) → `mirror` (`production mirror Lane`) → `delivery` (`edge delivery Lane`), rendered in `LANE-1` ([TAD-2](#tad-2-flow-classification-architecture-diagrams-and-diagram-register)); this artifact is in `authoring` and no authoring action mutates a mirror or delivery surface. **Human gates**: **HG-1** explicit operator instruction opening `B1`/`B2` · **HG-2** any first spend, billing account, paid plan, paid edge container, or card-gated storage tier (requires `TriggerRecord`, [TAD-3](#tad-3-deployment-model-tco-and-free-tier-envelope-c06-c12) TCO forecast, hard cap, SKU-disable rollback) · **HG-3** hosted untrusted-code sandboxing (`K-SANDBOX`) or managed `K-FLOW` host bindings · **HG-4** prompt/PII retention expansion or remote container bridge. **ADLC path (`START → RELEASE → DEPLOY`)**: `START` is **admitted and active** on worktree `device-0232231d4a19--agentic-workloads` (`prd-tad-adr-mvp-gtm-agentic-workloads.md` write scope `[V:G3]`); `RELEASE` and `DEPLOY` remain **not started** (`B1`, `B2` `closed`).

| Boundary | From lane | To lane | Evidence Reference | Operator instruction | Rollback statement | State |
|---|---|---|---|---|---|---|
| `B1` | Authoring | Mirror | Authoring `14/14` passed (`VCC-01`…`10` + `TAD-9` `[V:G4]`); `7d`/cloud meter & Phase 3 gate `pending` | Explicit operator instruction required (`none` issued) | `git revert` on mirror branch + re-run `check:affected` | `closed` |
| `B2` | Mirror | Delivery | `pending` (mirror integration receipt + live `request_limit_fail_open: false` & `0 GB-s` readback) | Explicit operator instruction required (`none` issued) | Revert release pin to prior verified SHA + verify `/run.status` | `closed` |

### TAD-7 Reference implementation — capability bindings, guidelines, and source registry

| Capability | Reference binding | Verified pricing, quota & L0 policy facts (`2026-12-05`) | Self-managed FOSS alternative comparison |
|---|---|---|---|
| `K-EDGE` | Cloudflare Workers | Free: `100,000` req/day (**shared across all Free Workers in the Cloudflare account**), `10 ms` CPU/invocation, `50` subrequests/invocation. Workers Paid (`$5/mo` min): `10M` req + `30M` CPU ms included, then `$0.30/M` req, `$0.02/M` CPU ms; `0` duration charge `[V:S1,S3,G2]`. | Cloudflare platform vs FOSS alternative: Node.js `runtime/agents/local-host.js` on an owned host (`$0` provider spend, no `10 ms` CPU cap, higher self-managed uptime/TLS ops). |
| `K-ACTOR` & `K-STORE` | Cloudflare Durable Objects (`SQLite`-backed `AgentState`, `CanvasRoom`, `RunManifestStore`) | Free: `SQLite`-backed classes only (`new_sqlite_classes`), `100,000` req/day & `13,000 GB-s`/day (**account-shared**); hibernated idle objects accrue `0` duration. Paid: `$0.15/M` req, `$12.50/M GB-s` (`128 MiB` unit) `[V:S2..S4,G2]`. | Cloudflare Durable Objects service vs FOSS alternative: `node:sqlite` WAL `DatabaseSync` (`runtime/agents/sqlite-store.js`, `BEGIN IMMEDIATE`) on owned disk (`$0` fee, single-host). |
| `K-BLOB` | Inline bounded JSON (`<= 200k` chars) + DO SQLite at `L0` | **Cloudflare R2 is forbidden at `L0`** without `HG-2`: requires payment card on file and lacks a native hard `$0` billing cap (`r2-cost-gate.mjs` enforces `50k` Class A / `500k` Class B preflight where enabled) `[V:G2]`. | Cloudflare R2 service vs FOSS alternative: local filesystem / Git / `agentic-gateway/transfer/*` offline export codecs (`$0`, zero card requirement). |
| `K-FLOW` | `agentic-os` portable waves/alarms (`L0`); Cloudflare Workflows (deferred) | **Zero `WorkflowEntrypoint` code exists across fleet repos today** `[V:G2]`. Portable durable scheduling runs via `agent-swarm.js` + DO `setAlarm()`. Cloudflare Workflows (`step.sleep` `0` CPU, `$0.20/GB-mo` storage `[V:S2,S4]`) is a deferred `HG-3` adapter. | Cloudflare Workflows service vs FOSS alternative: `agentic-os` `runtime/agents/worker.js` + `agent-swarm.js` lease/checkpoint loop over SQLite (`$0`, zero vendor lock-in). |
| `K-BOX` & `K-SANDBOX` | Rootless FOSS Podman locally; Cloudflare Containers / Google Cloud Run deferred | **Cloudflare Containers require Workers Paid and are forbidden at `L0`** (`HG-2` + `HG-4`, `$0.000020/vCPU-s`) `[V:S2,G2]`. Google Cloud Run: request-billed `$0.000024/vCPU-s`, `$0.0000025/GiB-s`, `$0.40/M` req `[V:S6]`; instance-billed `$0.000018/vCPU-s`, `$0.000002/GiB-s`, L4 GPU `$0.0001867/s` `[V:S5]`; requires billing account (`G-13`). | Google Cloud Run and Cloudflare Containers platforms vs FOSS alternative: rootless Podman (`podman-sandbox-adapter.js` & `isolated-process.ts`, `--network=none --read-only --cap-drop ALL`, UID `65534`, `256 MiB` cap) at `$0`. |
| `K-GATE` | `agentic-gateway` + `agentic-graph` MCP (`2025-11-25` / `2026-07-28`) & WebMCP | Outbound hosted Streamable HTTP MCP (`cloudflare-mcp`, `supabase-mcp`, `google-maps-mcp`), local GitHub `stdio` MCP (`--read-only`), and HitPay/Stripe/OpenAI connectors enforce pre-call `$0` `reserve(effect)`; inbound server `GATEWAY-MCP-SERVER-001` (`mcp/server.mjs`) implemented on `mcp-server-publish@1f001627…` `[V:G2,G4]`. | Hosted Supabase, Stripe, Google, and GitHub APIs vs FOSS alternative: zero-dependency `agentic-gateway/resolver.mjs` + local `stdio` MCP (`agentic-os-mcp.mjs`) running offline at `$0`. |
| `K-MODEL` | Deterministic stub (`S0`), local Ollama FOSS, Workers AI `@cf/openai/gpt-oss-20b`, BYOK | `S0` stub (`0` tok, `$0`); Workers AI `@cf/openai/gpt-oss-20b` (`Apache-2.0`, `10,000` free neurons/day wrapped by `workers-ai-cost-gate.mjs`); memory-only BYOK for OpenAI / Google Gemini (`x-goog-api-key` never written to `localStorage`) `[V:G2]`. | OpenAI, Cloudflare Workers AI, and Google Gemini APIs vs FOSS alternative: local loopback Ollama (`runtime/agents/local-model.js` with `modelDigest` + `imageDigest`, `$0` API spend). |
| Notation | Mermaid (`flowchart LR/TB`, `sequenceDiagram`) | Verified `0` findings via `check-diagram-canvas-render.mjs` `[V:G1]`. | Mermaid FOSS syntax compared against static SVG/prose tables (`0` runtime cost). |

**External sources (`C-FACTS-FRESH` 30-day expiry from `2026-12-05`) & pinned governing guidelines (`G1`: `huijoohwee.github.io` @ `d717e3aa7d0c1207db3bce862d21fc6441d437c7`)**: `S1` `https://developers.cloudflare.com/workers/platform/pricing/` · `S2` `https://www.cloudflare.com/en-ca/rates/` · `S3` `https://www.cloudflare.com/plans/` · `S4` Cloudflare Durable Objects & Workflows pricing docs · `S5` `https://cloud.google.com/run/pricing` & billing-settings docs · `S6` Cloud Run 2026 request-vs-instance pricing breakdown (`dev.to/abhijais1/...`, secondary; re-verify before `HG-2`). Governing modules (`G1`): [Guidelines v3.5.1](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/prd-tad-adr-mvp-gtm-guidelines.md) (`2bfe5066…`) · [Core Templates v1.6.0](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/prd-tad-adr-mvp-gtm-templates.md) (`28deb7b7…`) · [Process & Flows v1.5.1](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/prd-tad-adr-mvp-gtm-process-flows.md) (`6edfb360…`) · [Economics & TTV v1.2.1](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/prd-tad-adr-mvp-gtm-economics.md) (`57e44e3e…`) · [Selection v1.0.0](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/prd-tad-adr-mvp-gtm-selection.md) (`8c26e313…`) · [Readiness v1.1.0](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/prd-tad-adr-mvp-gtm-readiness.md) (`0bd91cc1…`) · [Verification v1.3.3](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/prd-tad-adr-mvp-gtm-verification.md) (`517bb3c4…`) · [Maturity Rubric v1.0.0](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/prd-tad-adr-mvp-gtm-maturity.md) (`bfd1c5d5…`) · [Planning Record v1.1.4](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/prd-tad-adr-mvp-gtm-planning-record.md) (`04ca8e6b…`) · [CID Matrix v1.4.0](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/prd-tad-adr-mvp-gtm-cid-matrix.md) (`bd507bc6…`) · [Codebase Grounding v1.2.1](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/prd-tad-adr-mvp-gtm-codebase-grounding.md) (`54f92294…`) · [Diagram Guidelines v1.1.3](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/prd-tad-adr-mvp-gtm-diagram-guidelines.companion.md) (`dca5f3ca…`) & [Canvas-Render v1.0.2](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/prd-tad-adr-mvp-gtm-diagram-canvas-render.companion.md) (`69b3e960…`) · [Lean Startup v1.2.1](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/lean-startup-guidelines.md) (`1ec4effe…`) · [PD-BP-FM v2.2.1](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/pd-bp-fm-guidelines.md) (`3089f312…`) · [Pitch Deck v1.3.0](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/pitch-deck-guidelines.md) (`eb183c27…`) · [Business Plan v1.2.1](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/business-plan-guidelines.md) (`2f0d9a97…`) · [Financial Model v1.2.0](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/financial-model-guidelines.md) (`795293db…`) · [ADLC v2.3.2](https://github.com/huijoohwee/huijoohwee.github.io/blob/d717e3aa7d0c1207db3bce862d21fc6441d437c7/guidelines/adlc-guidelines.md) (`d749efb6…`).

### TAD-8 Reference implementation — codebase grounding and reuse matrix

**Inspected 40-hex revisions (`G2` read-only audit + `G3` ADLC `START` admission + `G4` Wave 3 implementation on `2026-12-05`)**: **`agentic-os` (`O-RUNTIME`)** Wave 1 `c6d73af18e5b87304fad265bceabf1376a2b0a87`, Wave 3 scout `6dcc757518fa74e09ec6246f8c0840ca51f7b0d7` (latest `main` `57d21332c7b7b5189b60ec27fef144363e413b59`; `agentic-graph` pins `9e007502f2b1aef4d1ebe872a670d35ea355a26f`; `joohwee` lane base `281947c9ccc6b3cc127450af5f3d0b6f27c042d5` pins `225078ff9cd0b91c0f1b816a330bb1b6f7092d22`, refreshed on `joohwee` `main` `6c978ca1140bf2152dae3e31e82a973fe7f88ba4` to `b1c7ec9f31d66d5fe0514c49bdc82a7b179b675e`), with `runtime/agents/` frozen at **`28 / 28` JS modules (`299,422 / 300,000` B `.js`, `0` core module delta)** · **`agentic-gateway` (`O-GATEWAY`)** Wave 1 `ee105af5ae02503473955e3529a98874f9e40d12`, Wave 3 scout `79d60b7ca0e066fe3d71d6ab61419bbfa3a772c8` (`GATEWAY-MCP-SERVER-001` authored on lane `mcp-server-publish@1f001627846fe0f27c8e3025c8801b43003bd8ad`, merged at `cc2b4c8bf5ec6bb1597fb794f4dafb36ef21bbfa`; `references/README.md` `6541328c…`) · **Fleet (`O-HOST` & domain owners)**: `agentic-graph` base `21c38f4a08e9f48046b672fc43215986af7f682b` (Wave 1 `2bb9fff351e820ed339b45db7b54c2d3189806e6`) · `agentic-commerce-os` `2c9f5dcff9fc605abe91b508e378a87ffaaf7970` · `agentic-canvas-os` `4f9f31d368cc14606dbb7326ada85fe506f6ed01` · `agentic-base` `3fbde9cd40ada9f6bca9b0b3c12136a3f3b0ced5` · `agentic-database` `d4e439b432119cb4b766f6dc893b9cbd82dd2021` · `agentic-geo` `187253af825d40cb6781f938b747ca3e5d27b40f` · `agentic-sheets` `f3f613e3b4ce2563f1b34ed99fb8446978be68ec` · `agentic-trading-platform` `6570aff0de298a1a7c3bd3d63147cbb02b2159fb` · `agentic-design-system` `e30a5b39fc7a4b70d227b26db05ff9ea280f868a` · `msme-launch` `1a8db38f8fc11672b4f4a378a42edfaa04ffdab2` · `huijoohwee` `bf8c0d00cba0a4fcff8591ae8547d04793770e6a` · `GameXR` `030106e579179d925260d69547d761e542fe2fc5` · `81rv10` `601077299207764b28192d519ec73afe39c9f73a` · `joohwee` `281947c9ccc6b3cc127450af5f3d0b6f27c042d5`.

**`G4` `S0` workload implementation & `VCC` evidence lane (`2026-12-05`)**: Admitted on `agentic-graph` branch `agent/device-0232231d4a19/agentic-workloads` @ **`110d44874ab21490bdc28cca2b940ee9702ae0eb`** (parent `21c38f4a08e9f48046b672fc43215986af7f682b`, worktree `.worktrees/agentic-graph/device-0232231d4a19--agentic-workloads`) touching strictly `10` reserved files (`< 600` lines each, `0` new runtime npm dependencies, `0` `cloudflare/` `naming:check` findings) under `cloudflare/workers/agentic-graph-mcp/`: `workloads/workload-guard-ledger.mjs` (`594`L), `workloads/workload-harness-provider.mjs` (`538`L), `workloads/workload-edge-worker.mjs` (`517`L), `wrangler.workloads.jsonc` (`42`L; `npx wrangler deploy --config cloudflare/workers/agentic-graph-mcp/wrangler.workloads.jsonc --dry-run --minify` -> **`117,368 B`** raw / `34.44 KiB` gzip, `0` R2 buckets, `0` paid containers, `new_sqlite_classes: ["AgentState"]`), `vitest.workloads.config.mts` (`29`L), `test/evidence/agentic-workloads-vcc.test.ts` (`584`L, real `workerd` + SQLite `AgentState` via `vitest-pool-workers`), `test/run-vcc-checks.mjs` (`427`L, `check:secret-scan` scanning all `9` lane source/test files), `__tests__/agentic-workloads.test.mjs` (`313`L), `__pbt__/agentic-workloads-ledger.pbt.test.mjs` (`228`L), and `package.json` (`45`L; `npm --prefix cloudflare/workers/agentic-graph-mcp run check:workloads` -> `14/14` passed in `30,642.132 ms`, worker `npm test` `127/127` passed).

| Component ID | Verified existing source (`repo@SHA : path`) | Grounded status & exact additive delta |
|---|---|---|
| `C-ROUTER` | `agentic-os@6dcc7575…`: `runtime/adapters/cloudflare-worker.js`, `src/invocation.mjs`, `catalog/invocation.json`, `catalog/dictionaries/DICTIONARY-{COMMAND,SEMANTIC,BINDING}.md`; `agentic-graph@110d4487…`: `cloudflare/workers/agentic-graph-mcp/workloads/workload-edge-worker.mjs` (`517`L) & `wrangler.workloads.jsonc` (`42`L, `117,368 B` bundle); `agentic-commerce-os@2c9f5dcf…`: `scripts/design-system-release.mjs`; `agentic-canvas-os@4f9f31d3…`: `worker/index.js`. | **Proven (`runtime-ready` local)**: `64 KiB` cap (`413`), HMAC bearer (`503`/`401`), canonical `/ # @` envelope (`400` on `/agent-*`), `GET /.well-known/agent-card.json`, `GET /ready`, `/run.*`, `/cost.audit`, `/tool.gateway.audit` (`VCC-05`, `VCC-10`). |
| `C-HARNESS` | `agentic-os@6dcc7575…`: `runtime/agents/running-agents.js`, `runtime/agents/running-agent-contract.js` (`normalizeCostLog`), `guides/DURABLE-WORKFLOWS-IMPLEMENTATION.md`; `agentic-graph@110d4487…`: `cloudflare/workers/agentic-graph-mcp/workloads/workload-harness-provider.mjs` (`538`L). | **Proven (`runtime-ready` local)**: `MAX_ITER = 8`, `40k` tok cap, `120 s` wall deadline, 3-failure breaker, `cpu_ms` (`p95 = 0 ms`, `max = 1 ms`) + `billed_requests`, untrusted `tool_data` envelope (`VCC-02`, `VCC-03`). |
| `C-ACTOR` & `C-LEDGER` | `agentic-os@6dcc7575…`: `runtime/adapters/agent-state.js` (`30d` TTL), `runtime/adapters/durable-object-state-store.js`, `runtime/agents/sqlite-store.js`, `runtime/agents/agent-toolkit-ledger.js`; `agentic-graph@110d4487…`: `cloudflare/workers/agentic-graph-mcp/workloads/workload-guard-ledger.mjs` (`594`L). | **`C-LEDGER` `runtime-ready` / `C-ACTOR` `dev-proven`**: atomic `agent-workload-receipt/v1` (`100%` across `575` runs, `0` prompts), `13`-mo rollup + `35`-line NDJSON, `12m` `workerd` DO eviction/wake (`VCC-04`, `VCC-06`; cloud `0 GB-s` meter pending `HG-1`). |
| `C-GUARD` | `agentic-os@6dcc7575…`: `src/effect-cost.mjs`, `runtime/json-contract.mjs` (`verifyProviderCostEvidenceBeforeCall`), `runtime/agents/agent-toolkit-admission.js`; `agentic-graph@110d4487…`: `workloads/workload-guard-ledger.mjs`, `cloudflare/shared/{workers-ai-cost-gate,r2-free-quota}.mjs`. | **Proven (`runtime-ready` local)**: `7` fail-closed `503` `$0` policy checks, `<= 40` subrequests, `20%` slice `80%` `degraded` / `100%` `429` (`0` dispatches), write-once `agent-workload-trigger/v1` for all `4` codes (`VCC-01`, `VCC-08`, `VCC-09`). |
| `C-PROVIDER` | `agentic-os@6dcc7575…`: `runtime/adapters/model-providers.js`, `runtime/agents/local-model.js`, `runtime/cache-context.mjs`; `agentic-gateway@79d60b7c…`: `provider-profiles.mjs`, `presets.mjs`; `agentic-graph@110d4487…`: `workloads/workload-harness-provider.mjs`. | **`dev-proven`**: `stub-s0` (`200` runs, `$0`), canonical-digest cache (`cache_hits = 1`, `0` tok), unclamped `max 295 ms <= 10 s` fault fallback, `0` blind mutation replay (`409`, `VCC-07`); `S1` live token COGS (`G-05`) next. |
| `C-FLOW` | `agentic-os@6dcc7575…`: `runtime/agents/agent-swarm.js`, `runtime/agents/worker.js`, `runtime/adapters/durable-object-state-store.js`; `agentic-graph@110d4487…`: `workloads/workload-harness-provider.mjs` (`0` `WorkflowEntrypoint` files in fleet). | **`dev-proven`**: portable `S2` human-gate pause + single-use `resumeToken` wake (`409` on replay) verified across `12m` DO eviction (`VCC-06`); native Cloudflare `WorkflowEntrypoint` stays deferred (`HG-3`). |
| `C-GATEWAY` | `agentic-gateway@79d60b7c…`: `resolver.mjs`, `connectors/{profiles.json,hosted-mcp.mjs,github-mcp.mjs,google-maps-mcp.mjs}`, `references.mjs`; `mcp-server-publish@1f001627…` (`main` `cc2b4c8b…`): `mcp/{server,stdio,webmcp,tools,resources,prompts,schemas,package-manifest}.mjs`, `server.json`, `docs/MCP.md`; `agentic-graph@110d4487…`: `workloads/workload-edge-worker.mjs`. | **`dev-proven`**: `0`-tok `/tool.gateway.audit` (`4` deduplicated `sourceCatalogs`, `$0` `reserve(effect)`, `VCC-05`) + upstream `GATEWAY-MCP-SERVER-001` implemented; workload `S1` live inbound tool bind next. |
| `C-TOOLHOST` & `C-SANDBOX` | `agentic-os@6dcc7575…`: `runtime/adapters/podman-sandbox-adapter.js`; `agentic-commerce-os@2c9f5dcf…`: `scripts/isolated-process.ts`, `docs/container-runtime.md`, `src/core/revenue-ledger.ts`; `agentic-os/catalog/features.json` (`no-admissible-candidate` confirming `G-01`). | **Local FOSS Podman implemented**; paid Cloudflare Containers forbidden at `L0` (`T-DEP`/`T-MEM` `TriggerRecord` verified in `VCC-09`); remote Cloud Run bridge (`0586622` / `HG-2`) deferred. |

### TAD-9 Quality attributes, security, and AI governance (C06)

| Attribute / threat | Scenario & requirement | Architectural pattern & control | Validation check |
|---|---|---|---|
| Performance | Edge invocation must stay below `10 ms` CPU cap (`p95 <= 8 ms`, overhead `<= 100 ms`) | Zero-dep `O-RUNTIME`, streaming JSON, stateless I/O wait outside `C-ACTOR` | `VCC-03` (`check:cpu-p95`: `passed`, `p95 = 0 ms`, overhead `34 ms` `[V:G4]`) |
| Scalability | Shared-account free pool (`100k` req/day) shared with sibling Workers | Explicit `20%` owner-slice reservation, `<= 40` subrequests, `80%` degrade / `100%` `429` | `VCC-08` (`check:quota-guard`: `passed` `[V:G4]`) |
| Security & injection | Prompt injection via tool output; secret leakage; cross-session mutation | Tool outputs treated as untrusted data; prepare-only tools unless authorized; server-only secrets; single-writer `runId + step` idempotency | `check:injection-fixtures`, `check:secret-scan` (`9` files), `check:idempotent-commit` (`3/3 passed` `[V:G4]`) |
| Observability | Every run (including halted/`429`) must be auditable at `$0` | Atomic `C-LEDGER` receipt (`cpu_ms`, `billed_requests`, `tokens`, `outcome`) + `/cost.audit` | `VCC-04`, `VCC-05` (`passed` `[V:G4]`) |
| Token Cost | Runaway prompt/loop burn or duplicate model calls | `MAX_ITER = 8`, `40k` tok cap, 3-failure breaker, prefix + canonical-digest response cache | `VCC-02`, `VCC-07` cache check (`passed` `[V:G4]`; `S1` COGS next) |
| Offline Behaviour | Network loss or offline local development | Local loopback host + local SQL store + offline receipt export; remote calls fail closed | Offline loopback + `VCC-07` (`passed` `[V:G4]`) |
| TCO | Zero unapproved cloud spend across 12-month horizon | `L0` `$0` free-tier edge + `$0` FOSS local container; card-gated SKUs forbidden without `HG-2` | `VCC-01` (`check:billing-zero`: authoring `passed`; `7d` meter pending) |
| Device Reach | Browser, mobile, and CLI callers without native client installs | Standard HTTPS JSON/SSE + responsive web/WebMCP (`117,368 B < 500,000 B` bundle) + keyboard/CLI parity | Bundle cap (`117,368 B`) + `VCC-10` (`passed` `[V:G4]`) |
| Privacy & quality | Prompt retention drift or model routing regression | Digests/counts in `C-LEDGER` (`0` raw prompts by default, `HG-4`); golden-task evaluation set | `HG-4` zero-prompt audit + `check:golden-tasks` (`passed` `[V:G4]`) |

## ADR

Pipeline bound: `<= 2` argumentation rounds and `<= 20k` tokens per decision. Evaluator independence (`G-12` closed): verdicts are produced solely by deterministic non-authoring scripts (`src/rank.mjs` and `VCC` checks), never self-graded by the authoring agent.

### ADR-001 Orchestration runtime default (C07)

**Status**: `accepted at G0 (sole cloud survivor + FOSS local baseline); G1 unresolved` · **Date**: `2026-12-05`. **Context & candidates**: Select the default runtime under `C-ZERO-SPEND` (zero card/overage exposure, fail-closed limits, explicit owner slice of shared account quotas) and `C-IO-WAIT` (unbilled model/tool waits) across **`K0-FOSS`** (self-managed FOSS local/owned-host runtime + embedded SQL + rootless container, `V0-FOSS`), **`K1`** (free-tier `K-EDGE` + hibernating `K-ACTOR` + portable `O-RUNTIME` durable steps, `V1`), **`K2`** (request-billed `K-BOX`, `V3a`/`V3b`), **`K3`** (instance-billed `K-BOX`, `V4`), **`K4`** (suspend/resume VM PaaS), **`K5`** (per-second sandbox/GPU grid), and **`K6`** (hyperscaler FaaS / managed agent runtime). **Gate `G0`**: `K1` (`pass` for cloud delivery: `$0`, unbilled `K-EDGE` wait `[V:S1]`, `request_limit_fail_open: false` `[V:G2]`, paired with `20%` shared-account slice cap in `C-GUARD`) and `K0-FOSS` (`pass` for local/offline execution: `$0` bill, higher host ops) survive; `K2` (`fail-C-ZERO-SPEND`: billing account required, paid edge containers forbidden at `L0`, `G-13`), `K3` (`~$57.02`/30d `[D]`), and `K4`–`K6` (`G-10`) fail `G0`. As sole cloud survivor at `G0`, `K1` needs no fabricated comparison.

**Contested `G1` (post-`HG-2`, `C-SPEND-CAP`)**: Outranking order: cap compliance → I/O-wait amortization → `O-RUNTIME` reuse → exit cost (`K1` `V2` outranks `K2`/`K3` when isolate caps hold; `K2` `V3b` vs `K3` `V4` incomparable until traffic steadiness is measured). **Argument graph**: `ARG-01` ("native-dependency tools need `K-BOX`") is attacked by `ARG-02` ("escalate per-tool via `VH`/`V3b` while keeping orchestration on `K1`"); `ARG-03` ("whole-workload migration creates a second ledger and higher ops") attacks replacing `K1`; `ARG-04` ("`V3a` concurrency-1 costs `~336×` `V2` `[D]`") attacks low-concurrency `K2`. **`G1` Evaluator verdict**: `unresolved` (awaits `HG-2` + deterministic `rank.mjs`). **TCO, reuse & recovery**: Unblended TCO in [TAD-3](#tad-3-deployment-model-tco-and-free-tier-envelope-c06-c12) (`V0-FOSS`/`V1`/`VH` `$0`/yr vs `V2` `$60` net / `$62.07` gross/yr vs `V3b` `$14.40` gross/yr vs `V4` `$684.29` gross/yr); reuses `O-RUNTIME` directly (`+` `$0` `L0` + offline `K0-FOSS` parity; `−` `10 ms` CPU / `128 MiB` / shared pool); recover by re-hosting portable SQLite + adapters onto `K0-FOSS` or `K2`; revisit on [ADR-002](#adr-002-capability-scoped-escalation-ladder-and-spend-gate) trigger or `C-FACTS-FRESH` expiry.

### ADR-002 Capability-scoped escalation ladder and spend gate

**Status**: `proposed` · **Date**: `2026-12-05`. **Decision**: Stay at `L0` (`K1` + `K0-FOSS` local); forbid paid edge containers and card-gated blob tiers at `L0`; escalate **per capability owner**, never whole-workload: `L0` (`$0` default) → `L1` (`K1` paid edge `V2` on `T-QUOTA >= 80%` slice for 3d or irreducible `T-CPU p95 > 8 ms`, `HG-2`) → `L2` (`VH` owned-host FOSS container at `$0`, or `V3b` high-concurrency `K-BOX` for one tool on `T-MEM > 100 MB` / `T-DEP`, `HG-2`) → `L3` (`V4` instance-billed `K-BOX` on 7d steady load, `HG-2`). **Alternatives**: whole-workload container migration (rejected: `~7×`–`336×` `V2` variable TCO across `V3b`–`V3a`); **FOSS self-managed hybrid `VH`** (accepted `$0` step before paid `V3b`); `L0` graceful degradation (accepted default while `HG-2` is closed). **Consequences & recovery**: Spend is impossible without `TriggerRecord` (`VCC-09`) + `HG-2`; rollback disables the SKU/plan and reverts to `L0`/`VH`.

### ADR-003 Thin workload profile over shared portable harness

**Status**: `proposed` · **Date**: `2026-12-05`. **Decision**: Compose `O-RUNTIME` (`C-HARNESS`) directly with zero new core modules (preserving the `28`-module / `300,000 B` upstream core ceiling), adding only adapter-level `cpu_ms`/`billed_requests` fields, 3-failure breaker, and `40k`-token / `8`-iteration bounds. **Alternatives**: greenfield `agentic-workloads` runner (rejected: violates `W3` and `duplicate-owner`); **FOSS third-party agent framework** (rejected for `L0`: bundle bytes and parse CPU threaten `< 500,000 B` and `<= 8 ms` `p95` CPU caps); unwrapped model calls (rejected: `unbounded-loop`). **Consequences & recovery**: Zero core bloat and inherited upstream test coverage; mount any heavy FOSS library behind `C-TOOLHOST` (`L2`) if ever required.

### ADR-004 Stateless I/O wait and single-writer actor ledger

**Status**: `proposed` · **Date**: `2026-12-05`. **Decision**: Hold all model/tool waits in stateless `K-EDGE`; restrict `K-ACTOR` to millisecond atomic read/commit calls; extend `O-RUNTIME`'s metadata-only toolkit ledger (`C-LEDGER`) inside `K-ACTOR` (`30-day` operational TTL + `13-month` exported rollup) with zero second database. **Alternatives**: actor holds `20 s` model wait (`V2w`: rejected, `~19×` paid cost and cuts account actor-duration ceiling from `2.08M` to `5,200` runs/day `[D]`); external SQL/KV or card-gated blob store (rejected: extra hop, KV eventual consistency breaks admission, card-gated tiers fail `C-ZERO-SPEND`); **FOSS local SQLite** (`K0-FOSS`: reused for offline loopback parity). **Consequences & recovery**: Unbilled edge I/O waits and torn-write prevention via `runId + step` idempotency; replay interrupted turns from `C-LEDGER` (`VCC-04`, `VCC-06`).

### ADR-005 Library-first tool federation and model provider seam

**Status**: `proposed` · **Date**: `2026-12-05`. **Decision**: Reuse `O-GATEWAY`'s zero-dependency resolver (`0` central proxy hops, pre-call `$0` `reserve(effect)`) plus its planned inbound federated tool server, paired with `C-PROVIDER` (`S0` stub, local FOSS loopback, `$0`-gated free edge model, memory-only BYOK, canonical-digest cache) logging serving-token COGS in every receipt. **Alternatives**: monolithic proxy gateway (rejected: adds latency, second failure domain, split cost accounting); single hard-wired proprietary model vendor (rejected: `vendor-coupling`); **FOSS local-only model + stdio tool runner** (accepted `$0` offline baseline, paired with `L0` edge for browser reach). **Consequences & recovery**: `$0` discovery (`VCC-05`), instant route pin/swap on `429`/`5xx` (`VCC-07`), and zero browser secret persistence.

## MVP

**Projects & slices**: PRD `Must` `M1`–`M5` · `C-ROUTER`..`C-PROVIDER` · `ADR-001`…`005` at `agentic-workloads@0.3.0`. **Slices**: `S0` (`<= 4 h`, `$0`, `0` tok — **completed (`dev-proven`)**: wired `3` thin workload modules + `cpu_ms`/`billed_requests` + `80%`/`100%` owner-slice guard + `200`-run stub spike `E2` + `S2` `resumeToken` `[V:G4]`) → `S1` (`<= 4 h`, `$0`/BYOK, `<= 100k` tok: live `$0`/BYOK serving-token COGS receipt + workload inbound `C-GATEWAY` tool bind) → `S2` (`Should`, `<= 4 h`: operator-facing durable wave/human-gate projection). **Demo skeleton** (`270 s <= 300 s` cap): `Hook` (`20 s`: wall-billed invoice vs `$0.00` atomic receipt) → `Probe` (`40 s`: "What stops iteration 9 or protects shared account quotas?") → `Reveal = VCC-02 & VCC-04` (`60 s`: adversarial loop halts at `MAX_ITER = 8` with `cpu_ms <= 8` & `$0.00`) → `Domain action` (`120 s`: `/run.start`, `/run.status`, `/cost.audit` at `0` read tokens) → `Close` (`30 s`: `80%` slice degrade + `TriggerRecord` gating `HG-2`).

| Feature | Paired VCCs | Evidence Reference | Local rung | Delivered rung |
|---|---|---|---|---|
| `M1` Bounded loop, breaker & fallback | `VCC-02`, `VCC-07` | `passed` (`check:loop-fault-injection`, `check:provider-fault` `[V:G4]`) | `runtime-ready` | `undocumented` |
| `M2` Atomic per-run cost receipt & TTV | `VCC-03`, `VCC-04`, `VCC-10` | `passed` (`p95 cpu_ms = 0 ms`, `100%` receipts, `3` cmds / `182.307 ms` `[V:G4]`) | `runtime-ready` | `undocumented` |
| `M3` Single-writer hibernating session state | `VCC-06` | `passed` locally (`12m` eviction/wake, `0` idle RPCs `[V:G4]`); cloud `0 GB-s` meter pending `HG-1`/`B2` | `dev-proven` | `undocumented` |
| `M4` Zero-token discovery, status & cost reads | `VCC-05` | `passed` (`8` read/discovery calls at `0` tok, `0` model dispatches `[V:G4]`) | `runtime-ready` | `undocumented` |
| `M5` Fail-closed `$0` & owner-slice quota guard | `VCC-01`, `VCC-08`, `VCC-09` | `passed` locally (`117,368 B` bundle, `80%`/`100%` slice, `4` triggers `[V:G4]`); `7d` cloud bill pending `HG-1`/`B2` | `dev-proven` | `undocumented` |

**Agent Experience Maturity Assessment (`C08`, `agentic-workloads@0.3.0`)**: **User**: solo operator / task caller · **Job**: run bounded tasks with `$0` hosting and auditable unit receipts · **Domain object**: `bounded agent run` (`task -> guarded loop -> single-writer state commit -> cost receipt`) · **Environment**: `L0` free-tier edge + local loopback (`authoring` lane) · **Domain-object capability level**: **`1` (local automated `S0` loop/receipt proven `[V:G4]`; `0` human `kind: "experience"` pilot runs — automated `VCC` scripts never score experience criteria)**.

| Criterion | Rating | Observation / Evidence | Rationale | Gap owner | Next check |
|---|---|---|---|---|---|
| Core Requirements & Functionality | `unassessed` | `none` (`0` timed human/evaluator `kind: "experience"` runs; `14/14` automated checks pass `[V:G4]`) | Automated `VCC-01`…`10` scripts advance `local_rung` to `dev-proven` but cannot substitute for a human pilot observation. | Offer and Orchestration Function | `S0` + `VCC-10` timed human pilot (`kind: experience`) |
| Innovation & Theme Alignment | `unassessed` | `none` (`0` timed human/evaluator `kind: "experience"` runs) | Edge CPU-vs-wall split (`p95 = 0 ms` vs `34 ms`) is script-verified `[V:G4]`, not yet observed in an operator workflow session. | Offer and Orchestration Function | `S0` Demo Skeleton pilot observation |
| Technical Execution & Integration | `unassessed` | `none` (`0` timed human/evaluator `kind: "experience"` runs) | Local `cpu_ms` receipts, `80%` slice guard, and `12m` eviction pass `[V:G4]`; live cloud `0 GB-s` & human review remain unrun. | Offer and Orchestration Function | `HG-1` cloud meter + independent `kind: experience` review |
| Usefulness & Agentic Experience | `unassessed` | `none` (`0` timed human/evaluator `kind: "experience"` runs) | Buyer pain and operator control usefulness remain `unvalidated` (`G-01`) with zero external pilot transcripts. | Offer and Orchestration Function | `E1` / `S1` operator pilot observation |

### Roadmap

**Owner, rollout & milestones**: Offer and Orchestration Function · `agentic-workloads@0.3.0` (`0 B` always-load delta; `$0` spend unless `HG-2` opens). **Reuse rollout**: owner adapter exports + tests → consumer `40`-hex pin refresh (`os-pin-refresh`) → consumer conformance → shim removal. **Deferred**: `C1`, `C2`, `W1`–`W4` (`TriggerRecord` + `HG-2`/`HG-3`). **Milestones**: `v0.2.0` `spec-complete` → `v0.3.0` `R0` `dev-proven` (**achieved locally** `[V:G4]`) → `R1` `runtime-ready` (`S1` + `7d`/cloud meter) → `HG-1`/`B2` `production-verified` → `R2` first collected dollar.

| Phase / outcome | Pain evidence / rank | Reuse / new delta / owner | Prerequisite / exit VCC | Bounds / wait condition | Stop, recovery / next check |
|---|---|---|---|---|---|
| `R0` `S0` zero-spend bounded spike (**local `passed`**) | `P1`–`P5` mechanism `[V:G4]`, buyer `unvalidated` · rank 1 (feasibility `H1` at `$0`) | Composed `O-RUNTIME` across `3` workload files (`117,368 B` bundle, `0` core module delta) + `14/14` check suite · Orchestration Function | `G-02` closed / `VCC-01`…`10` + `TAD-9` (`14/14` local `passed`; `7d`/cloud meter tracked to `R1`/`HG-1`) | `<= 4 active h` · `0` tok · `$0` · `117,368 B < 500 KB` | Local `p95 = 0 ms <= 8 ms` met (`0` breaches); proceed to `R1` `S1` |
| `R1` `S1` `$0`/BYOK model + inbound federation | `P1`, `P4` `unvalidated` · rank 2 (completes `G-05` + `MCP Gateway-ready` + `7d` window) | Reuse `O-GATEWAY` inbound server + `C-PROVIDER` cache; record `100`-run live token COGS (`G-05`) & `HG-1` cloud meter · Orchestration Function | `R0` local exit (`v0.3.0`) / `S1` COGS + inbound federation + `7d`/`0 GB-s` cloud meter | `<= 4 active h` · `<= 100k` tok · `$0`/BYOK / `HG-1` for cloud window | Provider fault/cap ambiguity → pin stub/FOSS loopback (`K0-FOSS`), keep `G-05` fail-closed |
| `R2` `E1` paid-pilot demand test | `P1`, `P4` buyer WTP `[H]` (`H2`) · rank 3 (tests first dollar before `S2` build) | Zero new code; demo `R0`/`R1` receipt slice · Offer owner (requires operator outreach gate) | `R1` + operator authorization for external contact / `E1` threshold | `<= 6 active h` · `$0` · `14-day` reply window | `< 1` of `10` commits → **stop/pivot** segment (`G-01`), build zero paid hosting |
| `R3` `S2` durable flows & routing polish | `P1` `unvalidated` · rank 4 (`Should` tier after feasibility + demand signal) | Reuse `O-RUNTIME` swarm/alarms; optional `K-FLOW` adapter only on `HG-3` · Orchestration Function | `R1` (and `R2` signal before any `HG-3`) / flow resume check | `<= 4 active h` · `<= 50k` tok · `$0` / `HG-3` if managed `K-FLOW` | Defer native `K-FLOW` if portable `O-RUNTIME` alarms suffice |

## GTM

**Offer (`C03`)** `[H]`: ship agent-backed features with hard loop/spend bounds and `$0`-readable per-run cost receipts so unit margin is known before launch, compared against **do-nothing** (unbounded wall-billed loops + spreadsheet guesses) and **free self-serve FOSS** (`K0-FOSS` local runtime at `$0`, published openly and extended with hosted convenience only if buyers pay). **Commercial truth**: `bookings = $0.00`, `recognized revenue = $0.00`, `collected cash = $0.00`, `mechanism-proven = no`, `demand-validated = no` (aligned with portfolio `no-admissible-candidate` `[V:G2]`; governed by Lean Startup v1.2.1 in [TAD-7 Reference implementation](#tad-7-reference-implementation--capability-bindings-guidelines-and-source-registry)).

| Stream | Segment exists now | Distance to first dollar | Mechanism | Demand | Collected revenue |
|---|---|---|---|---|---|
| `M1` Metered/bundled bounded runs inside an existing product | `unknown` (`G-01`, portfolio concierge ranked nearest upstream) | 1 (nearest if active buyer segment converts) | `no` | `no` (`unvalidated`) | `none` (`$0.00`) |
| `M2` Bring-your-own-key (`BYOK`) operator harness & audit tier | `unknown` (`G-01` solo/SMB operators) | 2 (buyer carries serving-token COGS; `$0` `L0` hosting) | `no` | `no` (`unvalidated`) | `none` (`$0.00`) |
| `M3` Managed pooled-token convenience tier | `unknown` (`G-01`) | 3 (farthest; requires `HG-2` working-capital spend cap) | `no` | `no` (`unvalidated`) | `none` (`$0.00`) |

| H-id | Type | Falsifiable statement | Drives | Impact | Uncertainty | Rank | Evidence status | Owner | Next experiment |
|---|---|---|---|---|---|---|---|---|---|
| H1 | feasibility | The `O-RUNTIME` + `K-ACTOR` profile on `L0` completes `>= 200` bounded runs at `p95` CPU `<= 8 ms`, `$0.00` bill, and `<= 80%` of a `20%` account quota slice within `7` days (`P1`–`P3`, `P5`). | `P1`–`P3`, `P5`, `R0` | high | high | 1 | `partially proven (authoring)` (`200` `S0` runs `p95 = 0 ms`, `$0.00` `[V:G4]`; `7d` cloud window `G-03`/`G-06` open) | Offer and Orchestration Function | E2 |
| H2 | payer | At least `3` of `10` contacted operators shipping LLM features commit in writing to a priced `BYOK` or metered pilot (`>= $29/mo` or per-pack equivalent) within `14` days (`P1`, `P4`). | `P1`, `P4`, `M1`, `M2`, `R2` | high | high | 2 | `unvalidated` (`G-01`) | Offer and Orchestration Function | E1 |
| H3 | viability | Under `S1` real-provider prompts with canonical-digest caching, `p95` serving-token COGS + `$0` `L0` hosting leaves `>= 70%` gross contribution at the `H2` pilot price over `100` runs (`P1`, `P4`). | `M1`–`M3`, `ADR-005` | high | medium | 3 | `unvalidated` (`G-05`; cache `0`-tok hit proven in `VCC-07`) | Offer and Orchestration Function | E2 |

| E-id | H-id | Method (type) | Metric: definition · denominator · window | Pass / fail threshold | Minimum sample or stated uncertainty | Bounds: time · spend · tokens | Consent / privacy class | Authorizing role | Evidence location | Result | Decision |
|---|---|---|---|---|---|---|---|---|---|---|---|
| E2 | H1 | Single-feature ADLC spike (`S0` stub + `S1` `$0`/BYOK) | `p95` `cpu_ms` / `200` runs; idle `GB-s` / `10 min`; billed `$` & `p95` tok COGS (`H3` baseline) / `7 d` | Pass: `p95 <= 8 ms`, idle `0 GB-s`, `$0.00` bill; Fail: any breach | `200` stub + `100` `S1` runs (leaves multi-tenant burst `[U]`) | `<= 8 h` (`S0`+`S1`) · `$0.00` · `<= 100k` tok | Synthetic fixtures only (`0` personal data) | Offer and Orchestration Function | `C-LEDGER` `35`-line NDJSON + `VCC-01`..`10` receipts (`[V:G4]`) | `partial pass (S0 authoring)`: `200` runs `p95 cpu_ms = 0 ms`, overhead `p95 = 34 ms`, `12m` eviction `0` RPCs, `$0.00`; `S1` COGS & `7d` cloud meter `pending` | `persevere to S1` (`0` local breaches; `HG-1` gates `7d` cloud window) |
| E1 | H2 | Paid-pilot / pre-sale outreach (external commitment; operator-gated) | Signed paid-pilot commitments + collected deposit / `10` qualified operators / `14 d` | Pass: `>= 3/10` commit (`>= 1` paid); Fail: `< 1/10` commit | `n = 10` (directional discovery sample, not segment-wide proof) | `<= 6 h` · `$0.00` · `0` model tok | Opt-in B2B outreach; linked in owner CRM (`0` PII in git) | Operator (`HG` external contact gate) | Successor GTM Context receipt | `pending` | `pending` (`< 1` commit → pivot segment) |

**Pivot-or-persevere, unit-economics sketch (`C09`, `C12` partial) & ADLC Cost Ledger**: `S0` authoring feasibility passed (`persevere` to `S1` `[V:G4]`); commercial pivot/persevere verdict remains `pending` `S1` COGS (`G-05`), `7d` cloud meter (`G-06`), and `E1` (`G-01`). **Price floor** = serving-token COGS/run (`[U]`, `G-05`) + hosting TCO/run (`$0.00` on `V1` up to `3,333` runs/day; `$0.0000017` marginal on `V2` `[D]`) + support minutes/run (`[U]`). **Funnel (`C09`)**: channel `unknown` (`G-01`); activation = first `/cost.audit` read (`182.307 ms` clean-env TTV `[V:G4]`); retention = weekly active bounded runs at week 4. **ADLC Cost Ledger**: Waves 1–3 authoring + `S0` `14/14` verification ran at `$0.00` cloud spend, `0` paid CI minutes, and `0 B` always-load token tax (`load_policy: "on-demand"`), bound to ADLC workflow receipts (`workflow-d8d41a4fc87e5fcc4e55011c7fbb1cb4`).

## Pitch Deck

**Status**: `deferred` (on-demand Phase 5 projection joined to `agentic-workloads@0.3.0`). **Reason, owner & trigger**: `S0` Reveal receipts (`VCC-02`, `VCC-04`) are now locally proven `[V:G4]`, but no external presentation is in scope while `G-01` demand is unvalidated; owner: Offer and Orchestration Function; revisit when operator authorizes a pilot or investor deck using the 12-role Slide Register ([TAD-7 Reference implementation](#tad-7-reference-implementation--capability-bindings-guidelines-and-source-registry)).

## Business Plan

**Status**: `deferred` (on-demand Phase 5 projection joined to `agentic-workloads@0.3.0`). **Reason, owner & trigger**: Two-method TAM/SAM/SOM (`C02`) and entity/contract obligations (`C11`) depend on `E1` buyer segment selection (`G-01`); owner: Offer and Orchestration Function; revisit when `E1` reaches `>= 3/10` commitments or contracting begins.

## Financial Model

**Status**: `deferred` (on-demand Phase 5 projection joined to `agentic-workloads@0.3.0`). **Reason, owner & trigger**: 3-statement `Base`/`Downside`/`Upside` schedules and `HL-` Headline Register exports require measured `S1` token COGS (`G-05`) and `E1` pricing (`TAD-3` TCO + `GTM` price floor govern `$0` `L0` today); owner: Offer and Orchestration Function; revisit on `HG-2`, pricing lock, or capital raise.

## Coverage Record (C01–C16)

**Join & summary**: `agentic-workloads@0.3.0` · **As of**: `2026-12-05` · **Owner**: Offer and Orchestration Function · **0**: `S0` zero-spend workload profile (`3` host modules, `117,368 B` bundle, `200`-run `p95 cpu_ms = 0 ms`, `14/14` checks) is locally proven `[V:G4]`, while `S1` serving-token COGS (`G-05`), live `7d`/`0 GB-s` cloud meter (`G-03`, `G-06`), and buyer WTP (`G-01`, `$0` collected) remain open · **1**: `R1` (`S1` live `$0`/BYOK COGS + inbound tool bind + `HG-1` cloud window) + `E1` buyer test · **Coverage**: `16/16` dispositioned (`10/15` applicable covered, `5` deferred, `1` not-applicable) · **Readiness**: `local_rung = dev-proven` / `delivered_rung = undocumented`.

| As of · stage | Customer / payer · offer / channel | Last outcome · evidence | Delivery owner · next business outcome | Riskiest H-id · threshold / window | Cash / time bound · source | Next decision · trigger |
|---|---|---|---|---|---|---|
| `2026-12-05` · discover | Solo/SMB AI feature operator (`unvalidated` payer `G-01`) · bounded `$0`-hosted agent harness (`M1`/`M2`) / direct outreach (`unknown` channel) | `S0` workload profile & `14/14` `VCC`/`TAD-9` checks passed locally (`v0.3.0` `[V:G4]`) · `E2` `S1`/`7d` & `E1` `pending` | Offer and Orchestration Function · `R1` `S1` live `$0`/BYOK COGS receipt + `E1` commitment test | H1 · `p95 <= 8 ms` CPU, `0 GB-s` idle, `$0.00` bill, `<= 80%` of `20%` slice / `200` runs (`passed` local) & `7 d` cloud | `$0.00` spend, `<= 4 h` (`R1`), `<= 6 h` (`E1`) · `TAD-3` & `GTM` | Persevere to `R1` (`S1`) + `E1` · breach triggers `ADR-002` or segment pivot |

| Domain ID | Decision | Source section@revision | Evidence / gap | Owner | Next check / trigger |
|---|---|---|---|---|---|
| `C01` | `covered` | `PRD-1@0.3.0` | Platform mechanisms & `S0` local runtime `[V:G4]`; buyer pain/WTP `unvalidated` (`G-01`) | Offer and Orchestration Function | `E2` `S1`/`7d` (`H1`) & `E1` (`H2`) |
| `C02` | `deferred` | `Business Plan@0.3.0` | Deferred: two-method TAM/SAM/SOM requires segment choice (`G-01`) | Offer and Orchestration Function | `E1` segment selection |
| `C03` | `covered` | `GTM@0.3.0`, `ADR-001@0.3.0` | Offer `[H]` compared vs do-nothing & `$0` FOSS self-serve | Offer and Orchestration Function | `E1` (`H2`) |
| `C04` | `covered` | `PRD-2@0.3.0`–`PRD-4@0.3.0` | `VCC-01`…`10` local checks `10/10` passed (`M1`,`M2`,`M4` `runtime-ready`); `ROI` `unassessed` | Offer and Orchestration Function | `S1` + `HG-1` `7d`/cloud meter |
| `C05` | `covered` | `TAD-1@0.3.0`, `TAD-2@0.3.0`, `TAD-5@0.3.0`, `TAD-8@0.3.0` | `G-02` & `G-08` closed: `3` workload modules (`0` core delta), canonical `/ # @` tokens, 6 verified diagrams `[V:G4]` | Offer and Orchestration Function | `R1` `S1` inbound tool bind |
| `C06` | `covered` | `TAD-3@0.3.0`, `TAD-4@0.3.0`, `TAD-9@0.3.0` | Unblended TCO + `14/14` `VCC`/`TAD-9` checks (`p95 = 0 ms`, `117,368 B` bundle `[V:G4]`); cloud meter `G-06` open | Offer and Orchestration Function | `HG-1` live cloud meter readback |
| `C07` | `covered` | `ADR-001@0.3.0`–`ADR-005@0.3.0` | `G0` accepted; `ARG-01`…`04` recorded; `G1` awaits deterministic Evaluator (`G-12` closed) | Offer and Orchestration Function | `HG-2` trigger + `src/rank.mjs` |
| `C08` | `covered` | `MVP@0.3.0` | `S0` `dev-proven`, `270 s` Demo Skeleton, and 4-criterion Maturity Rubric (`unassessed`, `G-09` closed) | Offer and Orchestration Function | `S0` timed human pilot (`kind: experience`) |
| `C09` | `covered` | `GTM@0.3.0` | `M1`–`M3`, `H1`–`H3`, `E1`–`E2` (`S0` partial pass); channel & repeat use `unvalidated` (`G-01`) | Offer and Orchestration Function | `E1` + 4-week cohort check |
| `C10` | `deferred` | `TAD-6@0.3.0`, `GTM@0.3.0` | Deferred: live customer support/SLA operations unnecessary before first external user | Offer and Orchestration Function | First external pilot user (`R2`) |
| `C11` | `deferred` | `TAD-9@0.3.0`, `Business Plan@0.3.0` | Deferred: tax, entity, and DPA obligations depend on payer jurisdiction and PII scope (`HG-4`) | Offer and Orchestration Function | First commercial contract or `HG-4` |
| `C12` | `deferred` | `TAD-3@0.3.0`, `GTM@0.3.0`, `Financial Model@0.3.0` | Discovery TCO, ADLC ledger & price floor covered; full 3-statement scenarios deferred on `G-05` + `E1` | Offer and Orchestration Function | `HG-2` or pricing lock |
| `C13` | `not-applicable` | `TAD-1@0.3.0`, `TAD-3@0.3.0` | `$0.00` bootstrap increment; zero external capital raise or treasury movement (reviewer: Operator) | Operator | Any fundraising or paid capital request |
| `C14` | `covered` | `TAD-4@0.3.0`, `TAD-6@0.3.0`, `Planning Record@0.3.0` | ADLC implementation & spec lanes committed locally (`device-0232231d4a19--agentic-workloads`); `B1`/`B2` `closed` | Offer and Orchestration Function | `HG-1` release review |
| `C15` | `deferred` | `Pitch Deck@0.3.0`, `Business Plan@0.3.0` | Deferred: no external investor/customer deck or plan action pending (`G-11` closed by explicit stubs) | Offer and Orchestration Function | Audience-facing presentation request |
| `C16` | `covered` | `MVP@0.3.0`, `GTM@0.3.0` | Single ranked roadmap (`R0` done locally, `R1`–`R3` queued), `H1`–`H3`/`E1`–`E2` loop, and stop/pivot thresholds | Offer and Orchestration Function | Post-`R1` (`E2` `S1`) review |

## Planning Record

| PRD-TAD-ADR-MVP-GTM | CID | RAO | Updated Date |
|---|---|---|---|
| `agentic-workloads@0.3.0` | C: Wave 1 grounding verified existing portable runtime, gateway, and guidelines · I: close spec and reuse drift at zero spend · D: ground TAD-1..8, canonical tokens, diagrams, maturity rubric, and venture joins | R: Specification Author · A: author updates grounded specification · O: validators exit zero on worktree and canonical draft · check: check-diagram-canvas-render and check-venture-record-joins | 2026-12-05 |
| `agentic-workloads@0.3.0` | C: toolkit ledger omitted edge cpu_ms, billed_requests, and 13-month export · I: make per-run hosting and token cost auditable at zero tokens · D: author 3 thin host workload modules and L0 isolate config composing O-RUNTIME with cpu_ms, billed_requests, 13-month rollup, and zero-token read projections | R: Runtime Adapter Engineer · A: engineer authors thin host workload modules · O: 117368-byte bundle and VCC-04 and VCC-05 pass locally · check: check:ledger-complete and check:read-routes-zero-token | 2026-12-05 |
| `agentic-workloads@0.3.0` | C: platform free allowances are shared across account workloads · I: prevent sibling starvation and paid overages · D: enforce 20% default owner-slice reservation with 80% degrade, 100% 429 zero-dispatch halt, and write-once TriggerRecord emission across T-QUOTA, T-CPU, T-MEM, and T-DEP | R: Admission Guard Engineer · A: engineer implements owner-slice headroom guard · O: VCC-01, VCC-02, VCC-08, and VCC-09 pass deterministic fault injection · check: check:loop-fault-injection and check:quota-guard | 2026-12-05 |
| `agentic-workloads@0.3.0` | C: local isolate CPU p95, actor eviction wake, and clean-env TTV required measurement · I: test H1 feasibility at zero spend · D: execute 200-run stub spike S0, 12-minute actor eviction wake check, 3-command clean-env quickstart, and 14 deterministic VCC and TAD-9 checks | R: Verification Engineer · A: engineer executes S0 spike and verification suite · O: 14 of 14 checks pass with p95 cpu_ms 0 ms and TTV 182.307 ms · check: check:workloads | 2026-12-05 |
| `agentic-workloads@0.3.0` | C: all 14 authoring checks pass while 7-day billing and live cloud meter await HG-1 · I: record honest v0.3.0 readiness without unproven claims · D: advance top-level local_rung to dev-proven and fully closed components to runtime-ready while keeping Maturity Rubric unassessed and B1 and B2 closed | R: Specification Updater · A: updater commits v0.3.0 receipts and syncs draft · O: all 5 conformance validators exit zero across lane and canonical paths · check: check-prd-tad-adr-mvp-gtm-guideline | 2026-12-05 |
| `agentic-workloads@0.3.0` | C: upstream inbound federated server and canonical-digest cache are proven locally while live token COGS remain open · I: complete MCP Gateway-ready and G-05 · D: wire S1 live $0 or BYOK serving-token COGS receipt and workload inbound federated tool binding over verified 10-second fault fallback | R: Gateway Engineer · A: engineer wires S1 live model COGS and inbound tool bind · O: S1 federation and H3 token COGS distribution recorded · check: check:provider-fault | 2026-12-05 |
| `agentic-workloads@0.3.0` | C: external buyer pain and willingness to pay are unvalidated across portfolio · I: test H2 before any paid infrastructure · D: run operator-authorized E1 outreach to 10 target operators after R0 S0 receipt readiness before authorizing any paid infrastructure | R: Offer Owner · A: owner conducts E1 paid-pilot outreach · O: E1 commitment ratio and Pivot-or-Persevere decision recorded · check: venture-record-joins | 2026-12-05 |

## Conformance Self-Check & Open Gaps

**Mechanical authoring & local runtime checks (`2026-12-05`, authoring surface — `14/14` `check:workloads` + `5/5` doc validators `passed`)**: `AC-1` `580` logical lines (`< 600` ceiling, `<= 595` target) and `<= 128,000` B (`load_policy: "on-demand"`, `0 B` always-load delta) · `AC-2` strict `fm-reader` + `validateFrontmatter` + `check-prd-tad-adr-mvp-gtm-guideline.mjs --artifact-root` pass (`0` errors; five role revisions joined at `0.3.0`, `local_rung: "dev-proven"`, `delivered_rung: "undocumented"`) · `AC-3` `checkNeutrality` (`universalScope: true`), `checkEconomics`, and `checkTopology`: `0` findings · `AC-4` `check-diagram-canvas-render.mjs` (`6` diagrams, `27` projected nodes, `29` edges, `6` clusters) & `check-venture-record-joins.mjs` (`5` defined IDs `H1`–`H3`, `E1`–`E2`): `0` findings · `AC-5` `Planning Record` `CONTINUITY_REFERENCE` / `CID_CELL` / `RAO_CELL` regexes & `TAD-3` Node arithmetic: `100%` match.

| Gap | Disposition in `v0.3.0` | Grounded status & remaining unblock check (`fail-closed` until evidenced) |
|---|---|---|
| `G-01` | **OPEN (`unvalidated`)** | External buyer/payer segment, pain frequency, and WTP remain unvalidated (`$0.00` collected across fleet `[V:G2]`) → unblock via `E1` (`pain-point-not-validated`, `monetization-demand-unvalidated`). |
| `G-02` | **CLOSED (spec + `S0` reuse)** | `3` thin workload modules + `14/14` check suite compose `O-RUNTIME` (`28`-module/`300 KB` core cap untouched, `0` core delta) & `O-GATEWAY` (`[V:G2,G4]` in [TAD-8 Reference implementation](#tad-8-reference-implementation--codebase-grounding-and-reuse-matrix)). |
| `G-03` | **PARTIAL (local slice guard proven; `7d` pool open)** | `<= 40` subrequests & `20%` owner-slice `80%` degrade / `100%` `429` (`0` dispatches) proven in `VCC-08` `[V:G4]`; concurrent sibling consumption over a live `7d` cloud window awaits `HG-1`/`B2` (`VCC-01`). |
| `G-04` | **PARTIAL (`503`/`429` gates proven; `neurons` open)** | `request_limit_fail_open: false`, `7` fail-closed `503` policy rejections, and `100%` `429` halt proven (`VCC-01`, `VCC-08` `[V:G4]`); live `10,000` free-neuron exhaustion receipt awaits `S1` cloud run. |
| `G-05` | **OPEN (live serving-token COGS `[U]`)** | `200`-run `S0` stub (`0` tok) and canonical-digest cache hit (`0` tok, `cache_hits = 1`, `VCC-07`) proven `[V:G4]`; real-prompt serving-token COGS distribution awaits `S1` (`E2` / `H3`). |
| `G-06` | **PARTIAL (local `cpu_ms` & eviction proven; cloud meter open)** | `117,368 B` minified bundle, `200`-run local `p95 cpu_ms = 0 ms` (`max = 1 ms`) & `p95` overhead `34 ms` (`VCC-03`), and `12m` actor eviction/wake (`VCC-06`) proven `[V:G4]`; live cloud edge `cpuTime` and `10m` `0 GB-s` meter readback await `HG-1`/`B2`. |
| `G-07` | **CLOSED (guidelines loaded)** | Governing v3.5.1 index + all companion modules/schemas loaded and pinned by `40`-hex SHA & SHA-256 in [TAD-7 Reference implementation](#tad-7-reference-implementation--capability-bindings-guidelines-and-source-registry). |
| `G-08` | **CLOSED (diagrams verified)** | All 6 diagrams carry 5 identity parts, canonical edge/cluster syntax, role/residency tables, and verified `Diagram Register` counts (`0` findings in `check-diagram-canvas-render.mjs`). |
| `G-09` | **CLOSED (rubric instantiated)** | Exact 4-criterion `Agent Experience Maturity Rubric` v1.0.0 instantiated in [MVP](#mvp) with all 4 criteria honestly `unassessed`, named owners, and next checks. |
| `G-10` | **PARTIAL (`FOSS` closed; `K4`–`K6` open)** | Local FOSS baseline (`K0-FOSS`) grounded `[V:G2]`; external `K4`–`K6` commercial free-tier/hard-cap terms remain unverified and fail-closed (`fail-C-FACTS-FRESH` until `HG-2`). |
| `G-11` | **CLOSED (explicit Phase 5 deferral)** | Discovery TCO, price floor, and ADLC Cost Ledger recorded; `Pitch Deck`, `Business Plan` (`C02`), and `Financial Model` (`C12`) carry conformant deferral stubs with owners & triggers. |
| `G-12` | **CLOSED (Evaluator contract & `14/14` local receipts)** | Deterministic non-authoring `check:workloads` (`14/14` passed `[V:G4]`) recorded in [PRD-4](#prd-4-acceptance-criteria-and-verification-condition-contracts); `ADR-001` `G1` remains `unresolved` behind `HG-2` + `src/rank.mjs`. |
| `G-13` | **PARTIAL (`L0` container closed; `L2` cap open)** | Paid edge containers & card-gated blob storage prohibited and rejected (`503` in `VCC-01` `[V:G4]`) and paid edge `$5/mo` base fee sourced `[V:S1,G2]`; billing-account hard `$0` cap on managed `K-BOX` (`K2`/`K3`) remains unverified behind `HG-2`. |

## Revision Log

| Revision | Date | Change |
|---|---|---|
| `0.1.0` | `2026-12-05` | Initial ungrounded joined draft (`472` lines): zero-spend `L0` edge default, escalation ladder, `M1`–`M5` scope, hypothesis-level GTM (`G-01`…`G-13` open). |
| `0.2.0` | `2026-12-05` | Grounded against v3.5.1 companion modules & fleet repositories (`G-02`, `G-07`–`G-09`, `G-11`–`G-12` closed): reused `O-RUNTIME` (`28`-module/`300 KB` core ceiling respected) & `O-GATEWAY`, retired forked `/agent-*` routes for canonical `/ # @` dictionary tokens, enforced shared-account `20%` owner-slice quota guard & `L0` paid-container/blob prohibition, added 6 verified diagrams + `Diagram Register`, unblended TCO (`FOSS`/`Hybrid`/`Ops burden`), 4-criterion `unassessed` Maturity Rubric, Venture/Lean joins (`H1`–`H3`, `E1`–`E2`), `v3` Planning Record, and Phase 5 deferral stubs. |
| `0.3.0` | `2026-12-05` | Recorded `S0` zero-spend workload implementation (`3` thin host modules, `0` core `O-RUNTIME` module delta, `117,368 B` minified bundle) and `14/14` passing `VCC-01`…`VCC-10` + `TAD-9` receipts (`200`-run `p95 cpu_ms = 0 ms`, `p95` overhead `34 ms`, `12m` actor eviction/wake, `80%`/`100%` slice guard, `4` write-once `TriggerRecord`s, `3`-cmd / `182.307 ms` TTV); advanced `local_rung` to `dev-proven` (`M1`,`M2`,`M4` `runtime-ready`; `7d`/cloud meter gated on `HG-1`/`B2`). |
