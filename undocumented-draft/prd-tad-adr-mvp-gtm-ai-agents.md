---
title: "Native AI Agent Missions — Grounded PRD, TAD, ADR, MVP & GTM"
doc_type: "PRD-TAD-ADR-MVP-GTM"
version: "0.4.5"
date: "2026-12-16"
lang: "en-US"
frontmatter_contract: "required"
owner: "Product owner"
local_rung: "spec-complete"
delivered_rung: "undocumented"
lane: "authoring"
universal_scope: false
continuity_id: "ai-agents-native-grounded"
runtime_readiness_policy: "fail-closed"
lifecycle_status: "proposed"
assumption_ids: ["A01", "A02", "A03", "A04"]
---

# Native AI Agent Missions — Grounded Plan

## Decision summary

Use `agentic-graph` as the product surface for bounded, evidence-backed missions. Reuse its Agent Mission dashboard, mission workspace, codebase graph and Run Manifest views. Make deterministic source or browser analysis the default. Offer an optional agent-team run only when the operator selects an exact local model and mission digest, all limits are explicit, and the run is proven to cost `$0`. Keep `agentic-os` as shared runtime and governance owner, `agentic-gateway` as an optional headless capability router, and `agentic-skills` as an offline advisory skill source.

This is a product plan, not a claim that a joined product, paid offer, hosted deployment or production runtime is delivered. The local rung remains `spec-complete`; delivered remains `undocumented` until exact checks and release evidence exist.

## Owner audit

The audit read committed `main` trees only at the revisions below. It did not treat untracked plans or user artifacts as source evidence.

| Owner | Audited revision | Existing native responsibility | Recommendation |
|---|---|---|---|
| `agentic-os` | `97d5a811b67a9d43cb6b6267ebe8ae9c9040296e` | Shared agent/runtime contracts, durable orchestration, reviewed tool calling, workflow/team bounds, and exact transition-target policy | Reuse its runtime contracts. Do not add a product dashboard or mission store here. Override the team contract's positive default cost ceiling with a hard `$0` policy for this MVP. Transition-target selection does not replace exact operation evidence or approval. |
| `agentic-gateway` | `d5bf08c7d3dd12fd4a10863eafbfa92a6af91954` | Headless resolver, MCP transports, capability profiles, connector policy and reference browser | Keep optional and headless. Permit only offline or specifically verified `$0`, read-only routes. A catalog, profile or local validation does not prove entitlement, deployment or authority. |
| `agentic-graph` | `9e724fcdb3684938729b6e48d138453eae560ff1` | Mission UI/workspace, bounded source and browser evidence, graph projection, Run Manifest views, local agent-team surface, and persistent browser workspace-removal state | Make this the sole product shell. Reuse the Agent Mission dashboard and Run Manifest projections; preserve explicit browser-removal intent and keep repo-backed seed deletion separate. Do not introduce another dashboard, mission store or execution route. |
| `agentic-skills` | `d63025ea9c734012bc6240fe0c86376f2177edd7` | Portable plain-text instructions and exact-digest catalog | Load an exact-revision skill on demand and offline. Skills are advisory; they do not authorize tools, credentials, network, writes, approval or release. |
| PRD/TAD/ADR guideline owner | `915ac08c0b0239d60af8f15cb46a3e9aff37fd88` | Joined planning contract, 360° coverage, source grounding and evidence boundaries | Keep one continuity ID, one document owner, all C01–C16 dispositions, and planned versus observed evidence distinct. |

### Findings and limits

1. Graph already contains `AgentMissionDashboardView.tsx`, `AgenticOsMissionControl.tsx`, mission source/workspace projections and a Run Manifest view/schema. Reuse those owners for the manifest dashboard and mission state.
2. Graph's `agent_graph` MCP surface already provides `parser_generate`, `ingest`, `query` and `explain_edge`. The native binary parser reads bounded metadata for ELF, thin Mach-O, PE, WebAssembly v1 and ar archives; its 8 MiB input cap and format-specific record bounds are declared in `native-binary-contract.mjs`. It does not execute, emulate, disassemble or decompile binaries. Keep the current parser below the repository's 600-line file cap when extending it.
3. Graph's local team runtime is marked `runtime-ready-dev-local-model-configuration-required`. The operator must select a local model; remote-worker parity is not implemented. Its documented invocation is `/agent.team #role-based-agent-team @agent-team`. Preserve the existing review gates, mission binding and replay fencing.
4. Graph's source index documents ceilings of 20,000 files, 3,000,000 bytes per file, 100,000,000 aggregate bytes, 60 seconds, and a 450,000-byte projection. These are implementation ceilings, not recommended MVP targets. The MVP should accept a smaller operator-selected slice and reject overflow visibly.
5. The Gateway describes offline and `$0` routes, alongside capabilities that are not eligible for this MVP. It also says its Cloudflare Worker deployment is blocked/unverified pending billing and hard-cap evidence. Do not claim hosted or live-provider proof.
6. The OS team contract has a default `maxCostUsd: 5`. The product must set an explicit zero ceiling and fail before model or provider access when cost cannot be established. Local model configuration alone does not prove quality or full product readiness.
7. Skills have no execution authority. A catalog entry does not mean a consumer has adopted or pinned it.
8. Graph WebMCP exposes a mission scope containing `run.start`, `run.status`, `run.cancel`, `run.retry`, `run.query`, `run.trace`, `run.evaluate` and `run.compare`. Reuse the existing scope and apply its current grants and review rules; do not describe it as a new or universally available API.
9. The current Graph workspace includes exact-hash source map/search/read controls and a downloadable software-forensics dossier. These are source capabilities, not proof that a mission report reopens through the existing Agent Mission manifest workspace.
10. Current Agentic OS main includes PR #911's exact `agentic-skills` transition target in its existing authenticated policy. This is lifecycle target selection, not a new product runtime or authority for agent missions.
11. Graph PR #2320 persists explicit browser-workspace removals locally across refresh and restart, bounds the removal list at 512 website paths, and preserves an entry when recording fails. This improves the existing workspace's state behavior; it does not prove a reopenable mission report or expand repo-backed seed-deletion authority.

## PRD

### Buyer, user and pain

| Role | Job | Current workaround | Evidence status |
|---|---|---|---|
| Technical operator / builder | Understand an unfamiliar codebase or browser-visible product and produce a defensible architecture and next-step report | Manually combine repository inspection, source files, graph tools, browser notes and ad hoc markdown | Pain hypothesis; not customer-validated |
| Reviewer / auditor | Trace findings to evidence and identify unknowns without overstating coverage | Recheck screenshots, paths and notes by hand | Pain hypothesis; no measured time saved |
| Buyer | Obtain a fixed-scope codebase discovery or modernization map | Buy manual consulting or defer the investigation | No buyer or willingness-to-pay evidence |

**Ranked buyer pains:** (1) slow repository discovery before a change or acquisition; (2) unclear modernization scope; (3) fragmented evidence and review handoff. Validate the first pain first.

### Outcome and experience

A user opens one bounded mission from the existing Graph surface, chooses a local source slice or a browser-readable target, sees deterministic observations and their provenance, and exports a report with facts, inferences, unknowns and next actions. A team run is an explicit second step on the same immutable mission identity. Read-only analysis is the default; the mission must not silently modify the inspected target.

**Time-to-value hypotheses, not measured results:** first useful local-source report within 5 minutes; browser observation within 3 minutes. Measure from accepted scope to a report that the operator can reopen. If either target misses in 3 of 5 observed sessions, narrow input scope or defer the surface.

### MVP scope

- Reuse the current Graph Agent Mission dashboard, mission workspace and Run Manifest projection.
- Start with one operator-selected local source path or bounded file set; optionally accept a browser-readable target in observation-only mode.
- Run deterministic indexing and graph analysis before any model call. Present provenance, confidence, unsupported input and explicit unknowns.
- Use the existing Graph workspace and manifest projection for mission artifacts; do not create a parallel store.
- Keep the core usable on a mobile browser and offline for local-source analysis. Treat any edge-hosted path as optional until its exact free-tier limits, hard caps and release evidence are verified.
- Offer the existing local team runtime only after explicit model selection, exact mission binding, consent and a preflight zero-cost check. Unknown cost or model eligibility blocks the run.
- Load a portable skill only when requested or needed, by exact digest, from a local/offline source. It cannot widen authority.

### Must / Should / Won't

**Must**

- M1: Reuse the existing Agent Mission dashboard and Run Manifest surface in Graph.
- M2: Make deterministic, bounded, read-only analysis the default and model-free first path.
- M3: Bind all reports and optional runs to one exact mission identity and source revision.
- M4: Show evidence, inference, unknown, scope limit and failure separately.
- M5: Enforce a `$0` cost ceiling for all optional model/provider actions; refuse before invocation if cost is unknown or a hard cap is unavailable.
- M6: Keep skills advisory and the Gateway optional, headless and capability-scoped.
- M7: Preserve the current local-first path across mobile browser, device and offline use where supported by the existing owners.

**Should**

- S1: Reuse `agent_graph.parser_generate`, `ingest`, `query` and `explain_edge`.
- S2: Reuse `agent_team.plan/start/list/control` and the current review/replay fences.
- S3: Use the current Graph WebMCP mission scope and existing MCP routes under their exact current grants.
- S4: Route `/` command, `#` role and `@` agent/provider references through one existing invocation registry. Mentions alone must not execute. Any missing alias behavior is a thin adapter, not another registry or controller.

**Won't**

- W1: Add an agent repo, duplicate runtime, dashboard, mission store or general-purpose orchestration shell.
- W2: Enable paid plans, add-ons, overages, paid model APIs, paid hosted services or unbounded connector calls.
- W3: Claim all Gateway routes are free, all models are local, or that Worker deployment is live.
- W4: Decompile native binaries, perform device forensics, mutate inspected sources, or silently execute tasks.
- W5: Copy external code, prompts, schemas, names, fixtures, branding or repository structure, or add external runtime dependencies.

### Validation criteria (proposed; not run in this audit)

| ID | Criterion | Evidence required | Bound |
|---|---|---|---|
| VCC-AI-01 | A bounded local source mission yields a reopenable report and Graph projection | Exact input/source digest, run receipt, output paths and index limits | No model call; reject overflow before indexing |
| VCC-AI-02 | A browser mission yields an observation-backed report | Exact target, timestamp, captured evidence and explicit missing observations | Read-only; no credentials or mutation |
| VCC-AI-03 | Mission UI uses the existing dashboard and manifest projection | Component/route inventory and rendered proof on exact revision | No second dashboard or state owner |
| VCC-AI-04 | Optional team starts only against the exact mission digest after explicit local-model selection | Preflight, model identity, budget, consent and run-manifest receipts | `maxCostUsd: 0`; proposed 8,000 token and 15 minute caps per run |
| VCC-AI-05 | Gateway route is optional and eligible under explicit `$0`/offline constraints | Route/profile revision, allowlist, hard cap and offline proof | Any uncertainty blocks; no paid endpoint |
| VCC-AI-06 | Findings distinguish observed facts, inferences and unknowns | Source links/evidence references and review sample | No unsupported readiness claims |
| VCC-AI-07 | `/`, `#` and `@` route through one registry with no execution on mention alone | Registry mapping and invocation/no-op receipts | Preserve MCP/WebMCP grants |
| VCC-AI-08 | Mission is usable from a mobile browser and can complete local analysis offline | Device/browser evidence, offline state and reopen receipt | Edge deployment is not required |

## TAD

### Ownership and interfaces

| Capability | Owner | Existing interface | Boundary |
|---|---|---|---|
| Product UI and mission state | `agentic-graph` | Agent Mission dashboard and mission workspace | Single product shell and mission projection |
| Deterministic source analysis | `agentic-graph` | `agent_graph.parser_generate/ingest/query/explain_edge` | Read-only; bounded and local-first |
| Optional browser observation | `agentic-graph` | Existing browser-facing mission path and WebMCP exposure | Observe only; no silent writes |
| Team runtime surface | `agentic-graph` | `agent_team.plan/start/list/control`; `/agent.team #role-based-agent-team @agent-team` | Dev/local model configuration; consent and exact mission digest |
| Shared runtime/governance | `agentic-os` | Agent, workflow, team and function-calling contracts | No product state or shell |
| Optional capability router | `agentic-gateway` | Resolver, MCP and WebMCP transports | Offline or verified `$0` allowlisted capability only |
| Skill instructions | `agentic-skills` | Exact-digest portable catalog and skill files | Advisory; no authority or runtime |
| Run state/evidence | `agentic-graph` | Existing Run Manifest and workspace projection | Preserve existing artifact owner; no duplicate ledger |

### Invocation register

| Invocation | Disposition | Owner / limit |
|---|---|---|
| `agentic-graph.agent_graph.parser_generate` | Reuse | Graph; deterministic source generation under current bounds |
| `agentic-graph.agent_graph.ingest` | Reuse | Graph; local/source-owned ingestion contract |
| `agentic-graph.agent_graph.query` | Reuse | Graph; bounded query and projection limits |
| `agentic-graph.agent_graph.explain_edge` | Reuse | Graph; explanation must retain provenance |
| `agentic-graph.agent_team.plan/start/list/control` | Reuse, optional | Graph runtime with OS contract; local model and zero-cost gate required |
| Graph WebMCP `run.*` mission scope | Reuse within existing exposure | Existing grants, consent and review remain binding |
| Gateway MCP/WebMCP | Optional | Only explicitly allowlisted, read-only, offline or verified `$0` routes |
| Exact-digest skill load | On-demand content only | Skills; never an execution or permission grant |
| `/command #role @agent` | Thin routing through one registry | No new controller; mention/reference alone is inert |

### Applicable flows

| Flow | Applies | Plan |
|---|---|---|
| User journey | Yes | Select bounded target → inspect → review evidence → export; optional team run is a separate explicit step |
| Workflow | Yes | Intake → preflight → deterministic analysis → review → optional execution → export |
| Data flow | Yes | Source/browser observations → existing Graph workspace/manifest → report and graph projection |
| Orchestration / harness | Yes | Graph invokes owned Graph surfaces and existing OS contracts; Gateway is optional |
| Topology | Yes | Device/local/offline first; mobile browser compatibility; edge only after a separately verified free deployment path |

### Resource, privacy and recovery limits

- Start below Graph's documented index ceilings; each mission reports file, byte, duration and projection limits before work.
- Deterministic analysis uses zero model tokens. Optional local team use has a proposed per-run cap of 8,000 tokens, 15 minutes and `$0` cost. These caps are proposed product limits, not current verified runtime defaults.
- The existing OS team schema defaults to `maxCostUsd: 5`; an implementation must explicitly override this to `0`. Missing, stale or ambiguous budget evidence blocks model/provider access.
- Read only the selected source slice. Keep secrets and unsupported files excluded under the current Graph index policy. Show exclusions; do not silently claim full repository coverage.
- Preserve run receipts and source evidence through rollback. Disable a presentation adapter or optional invocation without deleting mission history.

### Deployment boundary

Local/offline source analysis is the MVP path. Browser observation uses existing local/browser surfaces. A Worker or hosted path is a separate release decision requiring exact free-tier eligibility, billing hard-cap proof, security review, protected release evidence and independent deploy receipt. Source completion, local checks, provider validation, merge, canonical sync and deployment are separate states. No deployment is claimed by this plan.

## ADRs

### ADR-001 — Keep the product shell in Graph

**Decision:** Reuse the current Agent Mission dashboard, mission workspace, codebase graph and Run Manifest view in `agentic-graph`.

**Alternatives:** Put the UI/state in OS; put it in Gateway; create a new repository. Reject each because it duplicates existing owners and adds setup before the first useful report.

**Consequence and recovery:** Keep OS and Gateway headless/shared. If the Graph surface fails acceptance, pause new product work and repair the existing owner. A rollback disables only the new mission entry path; preserve existing manifests and workspace evidence.

### ADR-002 — Deterministic analysis before optional model work

**Decision:** Every mission begins with bounded source/browser observation and deterministic analysis. Optional team execution is explicit, uses the exact same mission digest, and is blocked unless a local model and zero-cost bound are proven.

**Alternatives:** Model-first chat, automatic delegation, or hosted execution by default. Reject due cost, unsupported readiness and weaker evidence traceability.

**Revisit when:** A measured customer task cannot be completed through deterministic analysis, and a separately authorized, zero-cost local evaluation passes the same evidence and recovery gates.

### ADR-003 — Skills are instructions, not authority

**Decision:** Use the exact-digest skill catalog only as an offline, on-demand instruction source. Keep tool, network, credential, write and release authority with existing runtime owners and explicit grants.

**Consequence:** Skill presence or mention never enables a capability. If digest validation or offline availability fails, continue without the skill or stop if the task requires it.

## MVP and GTM

### Near-built path

1. Reuse the Graph Agent Mission dashboard, workspace and manifest projections.
2. Package existing deterministic source analysis into a single bounded report with evidence, unknowns and next actions.
3. Validate local-source and browser time-to-value before adding optional team execution.
4. Add team and Gateway entry paths only after the zero-cost, exact-binding and review criteria pass.

### First-dollar test

- **Offer hypothesis:** one fixed-scope repository discovery and modernization map, delivered as a reviewed report using the native mission flow.
- **Price test:** ask up to five qualified builders/operators to pay `$1` for a real, manually reviewed pilot within a 14-day window. A stated interest, free trial, click or hypothetical price is not payment evidence.
- **Pass:** at least one completed `$1` payment and at least three of five recipients reopen or retain the report within 14 days.
- **Stop/revisit:** no completed payment, fewer than three retained reports, or any report with an unsupported material claim. Narrow the buyer or offer before more implementation.
- **Status:** hypothesis only. No payer, revenue, market-size, savings or willingness-to-pay evidence is present.

### Acquisition and operations

Start with direct conversations and a manually delivered fixed-scope pilot. Do not add paid acquisition, hosted support, payment integrations or provider operations to this MVP. Record the buyer, scope, time spent, review outcome, direct costs and retention evidence for each pilot. Legal, privacy, IP, jurisdiction and contractual review is required before handling a customer's private source or offering recurring commercial service.

## 360° coverage record

The coverage below is a planning disposition, not proof that a domain has been validated. `Deferred` means the next decision is recorded but evidence is intentionally not claimed. `N/A` applies only to an audience projection not being authored here.

| ID / domain | Disposition | Grounding / evidence | Gap, owner and next check |
|---|---|---|---|
| C01 Purpose, customer and pain | Covered as hypothesis | Operator/buyer jobs and ranked code-discovery pain above | Product owner: interview five qualified operators; no pain evidence yet |
| C02 Market and timing | Deferred | No segment sizing or timing evidence in the audited stack | Product owner: size one geography/segment using two methods before expansion |
| C03 Offer and alternatives | Covered as test | Fixed-scope manual discovery offer and `$1` paid-pilot test | Product owner: record actual alternatives, payment and objections in 14 days |
| C04 Product and experience | Covered as proposed | Local-source/browser flows, mobile/offline requirement, TTV hypotheses and VCCs | Graph owner: measure 5 sessions per path and accessibility on supported devices |
| C05 Architecture and data | Covered | Four native owners, interfaces, mission identity and bounded data flow | Graph owner: verify lifecycle, export and delete/recovery behavior on exact candidate |
| C06 Quality, security and AI | Covered with open proof | Read-only default, local model gate, zero-cost rule, source limits and failure behavior | OS + Graph owners: prove budget refusal, privacy handling, fallback and model evaluation |
| C07 Decisions and tradeoffs | Covered | ADR-001 through ADR-003 state alternatives, consequences and revisit triggers | Product owner: revisit only on failed acceptance or new buyer evidence |
| C08 Smallest validated slice | Covered as plan | Deterministic local source mission with explicit VCCs; readiness remains unproven | Graph owner: run exact local checks and record rung evidence |
| C09 Acquisition through retention | Deferred | Direct pilot outreach and 14-day retention signal only | Product owner: observe channel, conversion, repeat use and support burden |
| C10 Business operations | Deferred | Manual pilot proposed; no capacity or incident evidence | Product owner: record delivery time, review effort and continuity needs per pilot |
| C11 Organization and obligations | Deferred | No entity, jurisdiction, customer-data or contract determination | Product owner: obtain relevant legal/privacy review before customer source intake |
| C12 Financial viability | Deferred | `$0` product constraint and `$1` test only; no cost/revenue model | Product owner: ledger actual time, infrastructure and support cost before scaling |
| C13 Capital and milestones | Covered | Bootstrap; no funding or paid infrastructure required by the planned core | Product owner: revisit only if a verified free path cannot support validated demand |
| C14 ADLC execution | Covered as boundary | Graph source integration and this PRD's earlier merge are recorded below; the refreshed team-profile candidate remains open; deployment is separate and unclaimed | Product owner: bind the exact candidate and required checks before promotion |
| C15 Audience projections | N/A | No pitch deck, business plan or financial model is requested | Reopen only when a specific audience projection is authorized |
| C16 Learning and next increment | Covered | 14-day paid/retention thresholds and stop conditions above | Product owner: compare actual to target and record the next decision |

### Current readiness and evidence gaps

| Claim | Status |
|---|---|
| Native owners and reusable surfaces | Grounded in committed source revisions listed above |
| Existing Agent Mission dashboard reuse | `AgentMissionDashboardView` and its workspace projections are integrated on Graph main through PR #1646; source integration is present, while rendered VCC-AI-03 proof was not captured |
| Deterministic local analysis | Graph has bounded indexing, exact-hash source context, native metadata parsing and dossier export; no run receipt proves a reopenable report in the existing Agent Mission workspace, so VCC-AI-01 remains incomplete |
| Optional local agent-team runtime | Graph main contains `team.collaborative-intelligence@1.0.1` with an 8,000-token, `$0` ceiling and the existing 180,000 ms run-time limit. PR #2318 merged exact approved head `da15e504a51db03c3076000ebcc485e004c0d0af` as `e3d2ba153684d3321d1b0a67aede0c2ae6273330`. Its `docs-contract` and `Integration Gate` checks passed in run `49769057298`; `refresh-base-adapter` was skipped. Protected push Integration run `49773252477` passed. Graph `turn:end` then produced local Dev readiness at `e3d2ba1`, after pinned Agentic OS CI run `49775198391` passed. Native END completed merge, sync, and recoverable cleanup; plan `896621ae1ed934696885a50c61e843b0ac789bb9911f844a8fd97b27b908571f` retained the branch and Git objects (`bytesDeleted:false`). Delivery remains pending; no deployment, model execution, or quality proof is claimed. The Security Review covered prior head `cbbbfbe4f77cfa256fab522266fd8f945688b5e9`, not the merged head. |
| Gateway eligibility | Route-specific; no blanket free or hosted claim |
| Skills adoption | Catalog exists; this consumer's integration is not claimed |
| End-to-end product, user value and TTV | Undocumented/unmeasured |
| Demand, revenue and first-dollar result | Unvalidated hypothesis |
| Production/browser/device proof and deployment | Not supplied by this audit |
| Source integration / protected release | Graph PRs #1646, #2318 and #2320 and Joohwee PRs #65–#68 are merged at the recorded heads. Protected push checks passed for Graph #1646/#2318 and Joohwee #65–#68; Graph #2320 push Integration run `49779343492` was in progress during this audit. Graph local Dev readiness and recoverable cleanup for #2318 are complete; delivered readiness remains `undocumented` and deployment is not claimed. |

### Implementation and handoff — 2026-12-16

- Graph PR [#1646](https://github.com/huijoohwee/agentic-graph/pull/1646) merged source-evidence workspace and mission-dashboard changes at head `30c0bffc38ecb3e3759d607537c41ea092ad6dac`, merge commit `ce4da7e655b25e00170cd1bcf54e1fec3f9e9961`. That merge commit is an ancestor of audited Graph main `9e724fcdb3684938729b6e48d138453eae560ff1`.
- Graph PR [#1643](https://github.com/huijoohwee/agentic-graph/pull/1643) remains open at exact head `10a9322b6438d424e0e69fdcdda27ea83e8c890b`, with GitHub reporting a conflict against current main. The requested handoff was recorded on [the PR](https://github.com/huijoohwee/agentic-graph/pull/1643#issuecomment-7766707727); its owner should disposition only unique remaining changes. Do not transplant its already-merged implementation.
- Graph PR [#2318](https://github.com/huijoohwee/agentic-graph/pull/2318) updated the existing team profile and owner docs at refreshed head `da15e504a51db03c3076000ebcc485e004c0d0af`, based on `cf287d86adee96a77c247eae6b044841a49b9e9d`, and merged as `e3d2ba153684d3321d1b0a67aede0c2ae6273330`. It sets `maxTokens: 8000`, `maxCostUsd: 0`, and retains `maxRunTimeMs: 180000`. `docs-contract` and `Integration Gate` passed on the PR head in run `49769057298`; `refresh-base-adapter` was skipped. The exact refreshed head was approved for merge, and protected push Integration run `49773252477` passed. After pinned Agentic OS CI run `49775198391` passed, Graph `turn:end` produced local Dev readiness at `e3d2ba1`; native END completed merge, sync, and recoverable cleanup with plan `896621ae1ed934696885a50c61e843b0ac789bb9911f844a8fd97b27b908571f` (`bytesDeleted:false`, branch and Git objects retained). Delivery remains pending and no deployment is claimed. The Security Review result belongs to prior head `cbbbfbe4f77cfa256fab522266fd8f945688b5e9` and is not represented as a fresh review of `da15e504`.
- Graph PR [#2320](https://github.com/huijoohwee/agentic-graph/pull/2320) merged candidate head `41901bc9138ac79152a2512efba38720dfb57cba` as current main `9e724fcdb3684938729b6e48d138453eae560ff1`. It persists explicit browser workspace removals across refresh/restart, caps normalized removals at 512 website paths, and keeps repo-backed seed deletion separate. Its protected push Integration run `49779343492` was in progress when audited.
- Joohwee PR [#65](https://github.com/huijoohwee/joohwee/pull/65) merged v0.4.1 at head `c32129e4b7cca9fe9836133700fd0965c5d3bfe0`, merge commit `0a683046303707bb10eaee93c67c711dd97af566`; protected push check `49765604450` passed. Joohwee PR [#66](https://github.com/huijoohwee/joohwee/pull/66) merged v0.4.2 at head `c54efa998da2e60649c7151e6c05eb2a5e06ace8`, merge commit `ff6a494e4cccdb92402e469c733d5be91979ef0a`; protected push Integration run `49773577831` passed.
- Joohwee PR [#67](https://github.com/huijoohwee/joohwee/pull/67) merged v0.4.3 as `10a0f6312b10aed964e75deadb5db0729c819419`; protected push check `49777577499` passed. Joohwee PR [#68](https://github.com/huijoohwee/joohwee/pull/68) merged v0.4.4 at approved head `0211f4d07ef08d6391603c1b19fe166ce04a4d6f`, merge commit `ec1ef8906674470675a2c23a656521ebd9b8e2bc`; required PR check `153357965736` and protected push Integration run `49779861077` passed. Native END completed merge, canonical sync and clean lane removal; cleanup receipt `0ed2caf90dd1459f2fea38c15f77ae866b4be4cf0b2be767bdac83f50bccc367` retained the branch and Git objects.
- No model execution, reopenable-report acceptance, rendered mobile/offline proof, customer validation, deployment, or production evidence is claimed. Keep local readiness `spec-complete` and delivered readiness `undocumented` until each remaining criterion has current evidence.

## Execution bounds and handoff

The next implementation sprint, if separately admitted, is capped at 4 active hours, 4 changed modules and 40 KiB net source diff. Keep the deterministic core at zero model tokens. Optional local team runs are capped at 8,000 tokens, 15 minutes and `$0`, subject to exact runtime enforcement. External infrastructure remains disabled unless free-tier and hard-cap evidence is recorded. Reuse valid checks only for the exact input, base and revision; after drift or an external wait, reacquire state and rerun the applicable checks.

This plan records product intent and proposed acceptance criteria. It does not grant implementation, source-integration, release or deployment authority. For product implementation, follow the owning repository START and RELEASE workflows and bind the exact candidate, required checks and recovery boundary. Keep source integration, canonical sync and deployment as separate receipts.

## Source register

Target baseline at this refresh start: `joohwee` canonical `ec1ef8906674470675a2c23a656521ebd9b8e2bc`, where PR #68 made v0.4.4 tracked. That baseline draft measured 31,925 bytes and 280 lines. This v0.4.5 owner-pin correction records the current source revision and does not change product readiness.

Native source paths read at the revisions in the owner audit:

- OS: `docs/START-WORKFLOW.md`, `docs/adlc-runtime-rules.md`, `docs/RELEASE-WORKFLOW.md`, `guides/SYSTEM-PROMPT-RUNTIME.md`, `runtime/agents/README.md`, `runtime/agents/docs/AGENT-TEAM.md`, `runtime/agents/docs/FUNCTION-CALLING.md`, `runtime/agents/docs/AGENT-SWARM.md`.
- Gateway: `README.md`, `docs/prd-tad-adr-mvp-gtm-agentic-gateway.md`, `mcp/*`, `connectors/*`, `provider-profiles.mjs`.
- Graph: `docs/documents/prd-tad-adr-mvp-gtm-agentic-graph-reverse-engineering-surface.md`, `docs/workspace-seeds/agentic-reverse-engineering-demo.md`, `docs/agent-team-runtime.md`, `mcp/agent-graph/runtime.mjs`, `mcp/agent-graph/workspace-codebase-indexing.mjs`, `mcp/agent-graph/native-binary-contract.mjs`, `mcp/agent-graph/native-binary-parser.mjs`, `mcp/agent-team-runtime.js`, `canvas/src/features/agent-ready/AgentMissionDashboardView.tsx`, `canvas/src/features/agent-ready/AgenticOsMissionControl.tsx`, `canvas/src/features/agent-ready/agentMissionSourceFiles.tsx`, `canvas/src/features/agent-ready/agentMissionWorkspace.ts`, `canvas/src/features/observability-workspace/ObservabilityWorkspace.tsx`, `canvas/src/features/agent-ready/useAgentMissionCodebaseIndex.ts`, `web/src/lib/run-manifest-view.js`, `contracts/run-manifest.schema.js`, `canvas/src/features/agent-ready/webMcpToolExposure.mjs`, `canvas/src/features/workspace-fs/workspaceBrowserRemovalState.ts`.
- Skills: `README.md`, `catalog/skills.json`.
- Planning guideline: `guidelines/prd-tad-adr-mvp-gtm-guidelines.md`.

Clean-room rule: only the native owners and revisions registered here authorize implementation. Functional inspiration is expressed as generic requirements; no external names, URLs, code, prompts, schemas, fixtures, branding, repository structure or runtime dependency are included.
