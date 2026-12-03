---
title: "Shop Locator — PRD/TAD/ADR/MVP/GTM"
doc_type: "PRD-TAD-ADR-MVP-GTM"
version: "0.1.0"
date: "2026-11-11"
lang: "en-US"
owner: "Technical Writer function"
local_rung: "spec-complete"
delivered_rung: "undocumented"
lane: "authoring"
universal_scope: false
worktree_id: "workspace-root"
agent_id: "codex"
continuity_id: "PRD-TAD-ADR-SHOP-LOCATOR-001"
grounding_revision: "0.1.0"
prd_revision: "0.1.0"
tad_revision: "0.1.0"
adr_revision: "0.1.0"
mvp_revision: "0.1.0"
gtm_revision: "0.1.0"
guideline_revision: "3.4.0"
lifecycle_status: "proposed"
runtime_readiness_policy: "fail-closed"
---

# Shop Locator

**Implementation repository:** pending product ownership decision. This provisional draft records product and delivery hypotheses.

**Join:** `PRD-TAD-ADR-SHOP-LOCATOR-001@0.1.0`.

This joined artifact reverse engineers an observed location-comparison web app and adapts its proven interaction model into a neutral shop-locator product. It also reuses the native repository principles already present in the local runtime and commerce repositories: local-first scope, explicit evidence, mobile-browser reach, offline fallback, fail-closed boundaries, and smallest-useful MVP sequencing. This document is a planning artifact only. It makes no claim of deployment, demand, payment, or runtime proof.

## Identity and opening directive (CID)

**DIR-SL-01** — Context: the observed reference app already demonstrates a lean comparison loop for place search, radius filtering, rank ordering, card-plus-map presentation, and navigation handoff. The native local repositories already demonstrate strong discipline around bounded scope, offline-capable authoring, explicit boundaries, and zero-assumption delivery rules. Intent: adapt those behaviors into a shop-locator that helps a buyer find the best nearby store or service point for a destination, product, or category need. Directive: define one reviewable product, architecture, decision, MVP, and GTM artifact that preserves the useful interaction loop while replacing parking-specific logic with retail/service search, inventory, pricing, and visitability signals. Role: Product/Architecture author. Action: specify requirements and architecture. Outcome: one grounded shop-locator plan with explicit assumptions, boundaries, and next experiments.

## Reference Implementation — Observed app

The following observations are grounded in the inspected deployed app and its public assets. They are reference-implementation facts, not mandatory implementation choices.

### Observed functional behaviors

| Observed surface | Reference-implementation observation | Adaptation consequence |
|---|---|---|
| Search input | User enters a destination and can also choose quick-pick landmarks. | Keep destination search plus curated quick-pick entry for fast starts. |
| Decision controls | User adjusts visit duration, arrival time, radius, and sort order before reviewing results. | Replace parking-duration logic with shopping-intent filters such as category, product/service, open time, budget/value, and radius. |
| Result ranking | Results are scored by distance and price, with explicit sort modes and one highlighted best pick. | Keep a transparent ranking engine with `best`, `nearest`, and `lowest-price` or `best-value` modes. |
| Presentation | List cards and map pins stay synchronized; clicking a card focuses map state. | Preserve the dual-pane list-plus-map interaction because it lowers scan time. |
| Navigation handoff | Each result offers an external navigation deep link. | Keep one-tap handoff to the user’s preferred navigation app. |
| Data loading | App tries a live hosted dataset first, then falls back to packaged sample data. | Keep live-source adapter plus offline sample dataset so the MVP still works without network. |
| Place resolution | App geocodes a typed query and falls back to local quick-pick/sample matches if lookup fails. | Use the same fail-soft pattern for destination lookup and nearby store discovery. |

### Observed technical choices

| Concern | Reference-implementation observation | Neutral takeaway |
|---|---|---|
| Runtime shape | Static browser app with plain HTML, CSS, and browser-side JavaScript. | The MVP can stay thin and static-first. |
| Map surface | One interactive map plus synchronized markers. | Keep map provider swappable behind one adapter. |
| Data contract | Each record contains name, area, coordinates, pricing, type, and capacity-like metadata. | Shop records need name, category, coordinates, hours, stock/service hints, price band, and confidence metadata. |
| Ranking formula | Best-pick score combines normalized distance and cost. | Reuse weighted normalized scoring, but swap in retail-specific factors. |
| Offline posture | Packaged sample data prevents a blank product when live data is unavailable. | Offline fallback is a Must for the MVP. |

## Reference Implementation — Native local repositories

The following observations are grounded in the local native repositories and are included as reference-implementation guidance.

| Native source | Observed reference-implementation capability | Product consequence |
|---|---|---|
| `agentic-os` | Exact-scope lifecycle, explicit evidence, mobile-browser and offline-first MVP preference, free/FOSS bias, fail-closed runtime posture. | Keep the shop locator lean, local-first, and explicit about what is and is not proven. |
| `agentic-os` | Route and capability thinking separates invocation, authority, delivery, and proof. | Separate user discovery from operator/admin mutation and from any delivery claims. |
| `agentic-commerce-os` | Local-first browser surface, cached drafts, shared shell discipline, and explicit runtime boundaries. | Favor one mobile-first shopper surface first; add admin ingestion later rather than coupling both from day one. |
| `agentic-commerce-os` | Runtime evidence and delivery readiness are treated separately from source existence. | Do not overstate a live rollout, pricing, or merchant adoption until evidence exists. |

## PRD

### Problem statement

People trying to buy something nearby often know either where they are going or what they need, but not which nearby store is worth visiting. Existing map search often answers “what exists nearby” rather than “which option is best for this trip right now.” Merchants and property operators also need a lightweight way to expose location, hours, pricing, availability, and visit intent without forcing a heavy native app or paid stack.

### Users and jobs

| User | Job to be done | Current workaround |
|---|---|---|
| Shopper on the move | Find the best nearby place to buy a product or complete a service errand. | Search maps, compare multiple listings manually, and guess freshness. |
| Mall or district visitor | See which stores around a destination are worth walking to. | Open map search, browse store directories, and switch between tabs. |
| Merchant or operator | Publish and refresh store facts so nearby buyers can discover the location. | Static directory pages, social posts, or stale listings. |
| Solo operator | Run and demo the product locally with clear offline behavior and bounded cost. | Assemble ad hoc scripts or rely on hosted dashboards. |

### Target outcome

A buyer can type a destination, product, category, or service need, set a search radius and simple filters, and receive a ranked list of nearby stores on a synchronized map. The buyer can compare distance, open status, price/value, and confidence of availability, then launch navigation in one tap. The MVP must still work with packaged sample data when the network or live catalog is unavailable.

### Non-goals for `0.1.0`

- No checkout, order placement, reservation, or payment capture.
- No full merchant admin suite in the first slice.
- No proprietary mobile app requirement.
- No paid-only infrastructure or quota-sensitive core dependency.
- No claim of real-time inventory truth beyond the freshness/confidence signals explicitly shown.

### Must / Should / Could / Won't

**Must**
- M1: Accept a typed destination or quick-pick place and show nearby shops on a map and list.
- M2: Provide radius filter plus three transparent sort modes: `best`, `nearest`, `best value`.
- M3: Show the fields needed for an in-person decision: distance, estimated walk time, open status, category, price band or price sample, and freshness/confidence indicator.
- M4: Offer one-tap external navigation handoff.
- M5: Run with packaged sample data when live catalog or geocoding is unavailable.
- M6: Stay mobile-browser first and offline-capable for the demo slice.

**Should**
- S1: Support search by product, category, or service tag in addition to destination.
- S2: Let operators import or update shop data from a simple file-based source.
- S3: Surface “why this result ranks high” in a compact explanation row.

**Could**
- C1: Add saved quick-pick journeys such as “work”, “home”, and “weekend mall”.
- C2: Add lightweight store promos or limited-time highlights.

**Won't**
- W1: Build a multi-tenant commerce control plane in the MVP.
- W2: Promise real-time stock truth without observed source freshness.
- W3: Add a second admin app before the shopper loop proves useful.

### Acceptance criteria (VCCs)

| ID | Criterion | Named check | Evidence needed to claim satisfied |
|---|---|---|---|
| AC-01 / VCC-01 | A user can search a destination and see ranked nearby shops on list and map in one flow. | `shop-locator-search-flow-check` | Local run evidence with destination query, map pins, and visible result cards. |
| AC-02 / VCC-02 | Radius and sort changes update ranking deterministically without page reload. | `shop-locator-ranking-check` | Captured before/after states showing ranking changes for the same input set. |
| AC-03 / VCC-03 | When live source lookup fails, packaged sample data still renders a usable result set. | `shop-locator-offline-fallback-check` | Local run with network or adapter disabled and non-empty sample results. |
| AC-04 / VCC-04 | Each result shows enough decision data to choose a visit and start navigation. | `shop-locator-result-card-check` | Screenshot or video showing distance, walk estimate, status, value signal, and navigation control. |
| AC-05 / VCC-05 | Mobile-browser layout remains usable at narrow widths without horizontal page overflow. | `shop-locator-mobile-layout-check` | Narrow viewport evidence with working search, results, and map interaction. |

### Success metrics and TTV

| Metric | Initial target | Status |
|---|---|---|
| Time to first useful nearby recommendation | <= 30 seconds from page open to ranked results | Hypothesis only |
| Search-to-navigation handoff | <= 2 taps after results load | Hypothesis only |
| Offline demo readiness | 100% of MVP flows available with sample data | Planned |
| Merchant update effort | <= 10 minutes to refresh one catalog file | Planned |

## TAD

### System shape

The MVP is a static-first web application with adapter boundaries around place resolution, live catalog access, map rendering, and external navigation handoff. Packaged sample data is a first-class source, not an afterthought. The system favors local execution and explicit fallback over hidden remote dependence.

### Core components

| Component | Responsibility | Notes |
|---|---|---|
| Search controller | Accepts user intent and orchestrates destination lookup plus nearby ranking. | Pure browser-side state in MVP. |
| Place resolver adapter | Resolves typed places or quick picks into coordinates. | Must fail softly to local matches or saved quick picks. |
| Shop catalog adapter | Loads live shop records when configured and falls back to packaged sample data. | Read-only in MVP. |
| Ranking engine | Scores shops using weighted distance, value, open status, and availability freshness/confidence. | Deterministic and explainable. |
| Map adapter | Renders destination, radius, and result pins. | Provider-neutral interface. |
| Navigation adapter | Opens external turn-by-turn navigation. | One deep-link builder per platform/provider. |
| Local cache | Stores quick picks, last search, and packaged snapshot metadata. | No secrets in browser storage. |

### MVP data model

| Entity | Required fields |
|---|---|
| `shop` | `id`, `name`, `category`, `lat`, `lng`, `address`, `opening_hours`, `price_band`, `freshness_ts`, `availability_confidence`, `navigation_label` |
| `offer_or_service` | `shop_id`, `label`, `kind`, `price_sample`, `tags`, `availability_hint` |
| `quick_pick` | `name`, `lat`, `lng`, `kind` |
| `search_session` | `query`, `destination`, `radius_km`, `sort`, `selected_tags`, `timestamp` |

### Ranking contract

`best` score is a weighted normalized score across:

- proximity
- expected value or price band
- open-now fit for the user’s intended visit time
- freshness/confidence of the offer or service signal

Default starting weights:

- `distance_weight = 0.40`
- `value_weight = 0.25`
- `open_weight = 0.20`
- `confidence_weight = 0.15`

The UI must expose which mode is active and give a short explanation for the highlighted best pick.

### Five required flows

**1) User journey flow**

```mermaid
flowchart LR
  open[Open app] --> search[Enter destination or need]
  search --> filter[Adjust radius and sort]
  filter --> compare[Review nearby shops in list and map]
  compare --> choose[Select best store]
  choose --> navigate[Launch external navigation]
```

**2) Workflow flow**

```mermaid
flowchart TD
  input[User submits query] --> resolve[Resolve destination]
  resolve --> load[Load live catalog or sample data]
  load --> score[Compute ranking]
  score --> render[Render cards and pins]
  render --> interact[Card and pin interaction]
  interact --> handoff[Navigation deep link]
```

**3) Data flow**

```mermaid
flowchart LR
  query[Query and filters] --> resolver[Place resolver adapter]
  resolver --> coords[Destination coordinates]
  coords --> ranking[Ranking engine]
  catalog[Live catalog or sample snapshot] --> ranking
  ranking --> results[Ranked shop records]
  results --> list[List UI]
  results --> map[Map UI]
```

**4) Harness and fallback flow**

```mermaid
flowchart TD
  start[App boot] --> live[Attempt live adapters]
  live -->|success| ready[Render live-backed result set]
  live -->|failure or absent config| sample[Load packaged sample data]
  sample --> ready
  ready --> stale[Show freshness and source label]
```

**5) Topology flow**

```mermaid
flowchart LR
  browser[Mobile or desktop browser] --> app[Static-first shop locator]
  app --> resolver[Place resolver adapter]
  app --> catalog[Shop catalog adapter]
  app --> map[Map adapter]
  app --> nav[Navigation adapter]
  catalog --> sample[Packaged offline sample]
```

### Boundaries and quality

- Fail closed on missing config, but fail soft to packaged sample data for the shopper experience.
- Keep map, geocoding, catalog, and navigation behind replaceable adapters.
- No secret-bearing operations in the browser bundle.
- Preserve explicit source labeling such as `sample`, `snapshot`, or `live`.
- Keep file/module budgets lean and avoid duplicate admin and shopper shells.

## ADR

### ADR-01 — Local-first static app with pluggable adapters

- **Decision:** build the MVP as a static-first web app with adapter boundaries for place lookup, map rendering, live catalog access, and navigation handoff.
- **Alternatives considered:** tightly couple the app to one hosted backend; build a mobile-native app first; require live-only data.
- **Why:** this preserves the observed fast interaction loop while matching the native repo preference for low-cost, offline-capable, bounded systems.
- **Consequence:** adapters must be explicit, and packaged sample data becomes part of the product contract.
- **Revisit trigger:** if a required merchant workflow cannot be delivered without authenticated server-side mutation.

### ADR-02 — One explainable ranking engine, three user-facing sort modes

- **Decision:** keep one internal ranking engine but expose three modes: `best`, `nearest`, and `best value`.
- **Alternatives considered:** dozens of filters up front; opaque recommendation ranking; distance-only default.
- **Why:** the observed reference app proves that a small number of understandable controls is enough to guide choice quickly.
- **Consequence:** all ranking inputs must be normalized and explainable in UI copy.
- **Revisit trigger:** if user testing shows repeated confusion about why results rank as they do.

### ADR-03 — Shopper loop first, operator ingestion second

- **Decision:** prioritize a strong shopper discovery loop before building a richer operator/admin surface.
- **Alternatives considered:** merchant dashboard first; combined shopper-admin interface in one MVP.
- **Why:** the smallest path to value is helping a buyer choose where to go now. Merchant tooling should only be added once the discovery loop is clearly useful.
- **Consequence:** data ingestion begins as file-based import or packaged snapshots, not a full control plane.
- **Revisit trigger:** if catalog freshness becomes the primary blocker during pilots.

## MVP

### Smallest validated slice

The MVP is a mobile-first local web app that:

1. resolves a destination from quick picks or typed input,
2. loads shop records from packaged sample data or an optional live adapter,
3. ranks nearby shops by distance plus value/open/confidence factors,
4. renders synchronized cards and map pins,
5. hands the user off to navigation in one tap.

### Demo skeleton

| Beat | Demo action |
|---|---|
| Hook | Open the app and search for a destination or category need. |
| Probe | Adjust radius and sort mode to show the ranking engine reacting live. |
| Reveal | Highlight the best pick and show why it outranks nearby alternatives. |
| Action | Tap a result card, focus its map pin, and launch navigation. |
| Close | Disable live adapters and prove that packaged sample data still supports the full loop. |

### MVP VCCs

- MVP-VCC-01: AC-01 through AC-04 pass locally with sample data only.
- MVP-VCC-02: At least one live catalog adapter can be connected without changing the ranking or UI contracts.
- MVP-VCC-03: Narrow-width mobile view remains usable for search, compare, and navigation handoff.

### Deferred beyond MVP

- Merchant-authenticated edits
- Real-time stock signals
- Saved favorites and accounts
- Booking, click-and-collect, or payment
- Personalized ranking

## GTM

### Initial buyer and payer hypotheses

| Segment | Pain | Possible first-dollar path |
|---|---|---|
| Independent merchants | Hard to surface nearby discoverability with fresh facts. | Setup fee for searchable local store listing. |
| Mall operators or districts | Need one buyer-friendly way to compare nearby tenants or service points. | Directory deployment plus monthly refresh support. |
| Specialty retail chains | Need location plus product-availability guidance near a destination. | Pilot integration fee for one category or district. |

### Offer hypothesis

“Help nearby buyers decide where to go now” is the initial promise. The MVP sells decision support and location discovery, not transaction processing. The first commercial path should be a paid setup or pilot for one district, mall, merchant cluster, or category-specific locator.

### GTM sequence

1. Prove local demo usefulness with sample data and five user walkthroughs.
2. Pilot one real merchant or property dataset in a narrowly bounded geography.
3. Sell setup plus monthly freshness updates before considering broader self-serve tooling.
4. Expand from one category or district only after a measured repeat-use signal appears.

### Learning plan

| Experiment | Question | Success signal |
|---|---|---|
| E1 | Do users prefer ranked shop recommendations over raw map search? | 4 of 5 pilot users reach a chosen store in under 30 seconds. |
| E2 | Is destination-first or product-first search the better opening move? | One opening mode shows materially lower time to first click. |
| E3 | Will a merchant pay for freshness and discoverability rather than a generic directory page? | At least one paid pilot or explicit willingness-to-pay commitment. |
| E4 | Is packaged sample data enough for offline demos and sales conversations? | 100% of demo flows succeed without network dependence. |

### Stop / pivot thresholds

- If users only want generic map search and do not value ranked comparison, narrow to a directory or data-service product.
- If catalog freshness cannot be maintained cheaply, focus on operator-managed districts rather than individual merchant self-serve.
- If one category shows much stronger conversion than general retail, pivot to a vertical locator rather than a universal marketplace.

## Planning record

| Role | Current outcome |
|---|---|
| PRD | Shopper-facing shop-locator problem, users, scope, and acceptance are defined. |
| TAD | Static-first, adapter-based architecture with five flows and explicit fallbacks is defined. |
| ADR | Three material decisions are recorded: adapterized local-first runtime, explainable ranking, shopper-first sequencing. |
| MVP | Smallest demonstrable slice is list-plus-map search with offline sample data and navigation handoff. |
| GTM | First-dollar path is paid pilot/setup for one merchant cluster, mall, or district. |

## Reference Implementation — Grounding references

- Guideline owner: `huijoohwee.github.io:guidelines/prd-tad-adr-mvp-gtm-guidelines.md`
- Native lifecycle guidance: `agentic-os:docs/START-WORKFLOW.md`
- Native lifecycle policy: `agentic-os:docs/adlc-runtime-rules.md`
- Native runtime SSOT: `agentic-os:guides/SYSTEM-PROMPT-RUNTIME.md`
- Native repo entry: `agentic-os:README.md`
- Native commerce repo entry: `agentic-commerce-os:README.md`
- Observed reference app root: `https://parksmart-singapore.vercel.app/`
- Observed reference app assets: `app.js`, `config.js`, `data/carparks.js`, `style.css`
