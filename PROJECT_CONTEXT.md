# FoxBot — Project Context

> Persistent project background and engineering handoff for developers and coding agents.

| Field | Value |
|---|---|
| Product | FoxBot |
| Context revision | 2.0 — API-first |
| Context baseline date | 2026-12-08 |
| Owner | FoxBot project owner |
| Proposed repository | `foxbot-engine` — new independent repository |
| Target | v1.0.0 — validated demo release |
| Current verified implementation stage | Unknown; Phase 0 discovery pending |
| Default operating mode | `PAPER`, broker writes disabled |
| Requirements | [PRD.md](PRD.md) |
| Engineering roadmap | [PLAN.md](PLAN.md) |
| Agent instructions | [AGENTS.md](AGENTS.md) |

## 1. Purpose of this file

This file preserves the project background, prior work, assumptions, architecture decisions, constraints and current verification status across coding sessions. It allows a developer or coding agent to understand FoxBot without relying on access to earlier conversations.

Read this file together with the three companion documents. The PRD is authoritative for intended product behavior; PLAN.md defines the implementation sequence and release gates; AGENTS.md defines engineering conduct. PROJECT_CONTEXT.md records context and evidence, not a separate set of product requirements. Do not use it to authorize a broker operation or override safety controls. Resolve conflicting instructions through the documented owner/ADR process rather than guessing.

This is an initial context baseline, not a repository audit. No source repository, account connection, deployment or strategy performance was verified while writing it. Reported historical activity is explicitly distinguished from verified current capabilities below.

## 2. Project origin and evolution

FoxBot began as an MT5-oriented trading automation project. Earlier discussions focused on receiving Telegram trading signals, parsing structured entry/stop/target instructions, monitoring positions, interacting with a broker through Python and notifying the owner. The owner now wants to extend FoxBot into an independent market-analysis and quantitative trading platform.

The design was inspired by a trading-system video discussed on 2026-12-08. Its relevant concepts, as captured in the earlier review and expanded in the PRD, are selective trade filtering, quantitative market measurements, news awareness, seven ordered agents and human oversight. A complete audio transcript and the presenter's source code are not available. FoxBot's concrete interfaces, thresholds, risk policies, modules and release sequence are proposed engineering additions, not a claim to reproduce the presenter's proprietary implementation.

The intended transition is:

```text
Earlier direction: external signals -> parsing -> MT5 interaction -> notifications
New direction: market data -> causal features -> candidate generation
               -> ordered validation -> durable approval and risk admission
               -> simulated or authorized demo execution -> reconciliation
               -> research, audit and performance feedback
```

Preserve the old repository unchanged. Reuse reviewed legacy components in the new repository only when compatible; legacy Telegram integration is deferred, not required for G1A. Its messages, if integrated, are untrusted observations and cannot grant execution authority or bypass the new pipeline. Discover and document the integration before migrating it.

### 2.1 Latest owner decision: API-first gateway

On 2026-12-08 the owner selected a clean `foxbot-engine` project and asked to start with an API system controlling MT5, because simultaneous connections to their Linux MT5 environment do not work reliably. The legacy bot is a reference, not a target for modification. The exact error/root cause and installed version pair are not yet verified. Design requirement: many concurrent authenticated HTTP clients, one exclusive upstream session and serialized native operations per configured terminal/account. The first milestone is the independently usable gateway API, before quant/strategy/agent implementation. Real reads require explicit authorized demo validation; mutations remain simulated/disabled until existing research and execution gates. Future engine clients, dashboard, legacy integration and execution coordinator use HTTP, not separate native sessions.

The owner also supplied `skills.tar.gz`, a POSIX tar archive despite its filename. It contains 15 skill manifests representing 11 unique skill names, including duplicate copies of four Prowl workflows. AGENTS.md records the exact names, triggers and adaptations. The archive was inspected as data, not installed or executed. The presence of manifests does not establish that Prowl, RTK, Codex, dependencies or any skill path is installed on the future development machine.

## 3. Product vision and definition of success

FoxBot is an explainable multi-agent quantitative trading and market intelligence system. Its principle is **filtering, not predicting**. It should reject an opportunity whenever the evidence, market conditions, strategy rules or risk controls do not justify entry. No trade is a valid outcome.

The target product collects valid market data, detects versioned setups, checks market and news conditions, applies deterministic financial controls, records each agent decision, and supports reproducible research and controlled demo execution. The owner should be able to inspect why each opportunity was accepted or rejected, pause entries, review performance after costs, and investigate operational failures.

Success is reliable, safe, traceable behavior, not a guaranteed return, an arbitrary trade frequency, or a particular win rate. A profitable backtest is not proof of future profitability. If research is insufficient or fails the approved gate, the system stays paper-only. Version numbers and successful builds do not authorize demo broker writes.

## 4. Historical context versus verified state

The following context comes from previous project discussions and the existing specification. Treat historical reports as leads for discovery, not as current integration-test evidence.

| Area | Earlier reported or planned context | Current verification |
|---|---|---|
| Language and framework | Python, FastAPI, uv, SQLAlchemy | Inspect repository and lockfile |
| Storage | PostgreSQL/Neon for analytics; Redis/Celery proposed for background work | Schema, deployment and versions unknown |
| Market | Gold, XAUUSD; `XAUUSD.m` used in a previous demo environment | Verify exact broker alias and symbol metadata |
| MT5 bridge | Linux/Docker, Wine-hosted MT5, mt5linux and RPyC; earlier client/server compatibility issue reported resolved | Verify actual terminal, bridge and compatible versions |
| Broker interaction | Earlier owner reported successful initialization, account/symbol reads, demo orders, position closure and history queries | No current connection or execution evidence available |
| Signal ingestion | Telegram channel signals discussed as earlier FoxBot direction | Inspect code, parsing behavior, auth and tests |
| Notifications | Telegram notifications planned | Actual implementation unknown |
| Hosting | Linux VPS/Docker and continuous monitoring discussed | Current host, secrets, network and service topology unknown |
| Quantitative strategies | Trend, momentum, breakout and mean reversion proposed | No measured performance or promoted strategy established |
| New seven-agent architecture | Defined in PRD and PLAN | Implementation unverified |
| Repository status | Existing FoxBot code may be reusable; `foxbot-engine` is proposed name | Repo URL, branch, commit, tag and working tree unknown |

Do not include account numbers, tokens, passwords, raw broker credentials or private connection details in this file. Capture only sanitized evidence in `docs/discovery.md`, ADRs and controlled test artifacts.

## 5. Scope and boundaries

### 5.1 Initial scope

- One owner/operator, one instrument (XAUUSD), and initially one authorized demo account when demo capability is permitted.
- M15 entry signals, H1 confirmation and H4 trend context. Use D1 research features only where required and causally available.
- Read-only market ingestion, validated closed candles, deterministic features, a versioned baseline strategy and an auditable seven-agent workflow.
- Economic calendar locks, optional LLM summaries, broker-aware position sizing, simulation, approvals, reconciliation, notifications and operator controls.
- Historical replay, cost-aware backtesting, walk-forward validation and monitored forward paper evaluation before any demo entry.
- Modular monolith with separate processes and explicit ports/adapters.

### 5.2 Explicitly outside the initial release

Real-money execution, funded account challenges, copy trading, commercial signal distribution, high-frequency trading, arbitrage guarantees, multi-tenant hosting, arbitrary uploaded strategy code, autonomous LLM order placement, pending entries, pyramiding, martingale, grid averaging and automated trailing stops are not part of the MVP. Protective actions remain supported according to the PRD. Later expansion requires a separate reviewed scope and evidence; it must not be enabled as a hidden mode or fallback.

## 6. Architecture decisions and technology preferences

These summarize the proposed decisions already recorded in PRD §7 and §14. Verify them during Phase 0 and formalize them as ADRs.

| Decision | Rationale |
|---|---|
| D-01: Modular monolith, isolated gateway and execution coordinator | One shared terminal session; separate privileged operations from engine and clients |
| D-08: API-first, one gateway owner | Owner-requested solution for reported Linux connection conflict; many HTTP clients, serialized native calls, fake-first |
| D-09: Greenfield repository | New foxbot-engine; review and reuse legacy components only as reference |
| D-10: Codex skill routing | Use uploaded manifest names and compatible conventions, verify tools and repository paths; no blind Dawamis assumptions |
| D-02: Demo-only target, manual approval first | Unvalidated strategies and existing demo-focused project scope |
| D-03: PostgreSQL durable authority | Preserve decisions, controls, risk reservations, audit and order lifecycle across failures |
| D-04: Ordered deterministic agents; optional advisory AI | Auditable decisions and predictable safety rules |
| D-05: Single instrument and baseline strategy first | Limit complexity and establish a testable reference |
| D-06: Research before demo writes | Validate data, costs, failure behavior and strategy evidence before submission |
| D-07: Actual broker metadata rather than hardcoded contract assumptions | Instrument precision, volume, margin and execution rules vary by broker |

| Layer | Proposed implementation |
|---|---|
| Runtime | Python 3.12+ subject to MT5 compatibility; uv and committed lockfile |
| API | FastAPI, Pydantic v2 |
| Persistence | PostgreSQL, SQLAlchemy 2.x, Alembic |
| Scheduling/cache | Celery and Redis; Redis is not durable risk authority |
| Market adapter | FastAPI MT5 Gateway + typed httpx client, one owner lane, private mt5linux/RPyC or native host |
| Quantitative research | NumPy, Pandas, optional SciPy/reference TA library; event-driven simulator |
| AI | Provider abstraction, optional OpenAI API or local model |
| User interface | React and TypeScript |
| Operations | Docker Compose, structured logs, health checks, optional Prometheus/Grafana |
| Quality | pytest, Ruff, Pyright; PostgreSQL concurrency tests |

Local PostgreSQL is preferred for development and latency-sensitive durable execution state. Neon is an optional hosting/analytics choice after connectivity, reliability and latency review. Never make a safety decision depend solely on an unverified remote connection. Do not introduce microservices merely to match module names.

## 7. System mental model and module ownership

```mermaid
flowchart TD
    MT[Linux MT5 terminal] --> GW[Single-owner MT5 Gateway API]
    GW --> A[Market feed and economic calendar]
    A --> B[Validated immutable market snapshot]
    B --> C[Seven ordered evaluation agents]
    C --> D{All agents pass?}
    D -->|No| E[Reject and persist evidence]
    D -->|Yes| F[Immutable trade candidate]
    F --> G[Approval and admission policy]
    G --> H[Fresh preflight and durable risk reservation]
    H --> I[Simulator or authorized execution coordinator]
    I -. Gated commands .-> GW
    I --> J[Reconciliation and position protection]
    J --> K[Audit, metrics and notifications]
```

All data, authorization and control checks remain applicable. This diagram is a high-level summary, not an implementation contract. See PRD §5–7 for the full workflow.

| Module | Ownership |
|---|---|
| `domain`, `application`, `config` | Typed values, ports, invariants, use cases and policy revisions |
| `market`, `quant`, `strategies` | Normalization, causal features, versioned deterministic candidates |
| `intelligence` | Calendar coverage, event locks, news provenance, optional AI |
| `agents` | Seven-agent orchestration, ordered evidence and vetoes |
| `risk` | Broker-aware sizing, exposure, controls and durable reservations |
| `gateway` | Single exclusive upstream session; typed API, queue, lifecycle, command status, metrics and private adapter |
| `execution` | Simulator, HTTP gateway client, authorized coordinator, reconciliation; no native bridge access |
| `research` | Datasets, replay clock, cost-aware simulation, experiments |
| `persistence` | PostgreSQL models, repositories, constraints and transactions |
| `api`, `workers` | Authenticated API and idempotent background tasks |
| `notifications`, `observability` | Telegram, outbox delivery, monitoring, alerts |

Pure domain/application code must not depend on ORM, FastAPI, Celery, native MT5, Redis or LLM SDKs. Strategies and agents do not access a broker writer. Runtime process boundaries must enforce this separation, not rely only on naming conventions.

## 8. Seven-agent contract at a glance

| Order | Agent | Role |
|---|---|---|
| 1 | Clock | Trading session, control state, calendar coverage and news lock |
| 2 | Feed | Closed bars, warm-up, quote freshness, spread and data quality |
| 3 | Structure | Causal higher-timeframe context and market regime |
| 4 | Setup | Versioned strategy evaluation and deterministic candidate selection |
| 5 | Risk & Size | Protective SL/TP, costs, legal volume, risk, margin, exposure |
| 6 | Memory | Reconciled history, duplicate prevention, cooldown and loss limits |
| 7 | Final Review | Complete evidence, policy identity, final veto and optional AI restriction |

Use typed results (`PASS`, `REJECT`, `ERROR`; orchestrator marks downstream `SKIPPED`). Stop after the first non-PASS, preserve ordered evidence and reject safely. Only Setup creates a candidate; Risk attaches validated size and risk evidence. Later agents cannot weaken earlier restrictions. `APPROVED` is a decision state, not permission to submit an order.

The agents are application components, not seven independently privileged LLM processes. Most should use deterministic Python. The LLM is an optional untrusted advisory input: validate its structured response and provenance, and never let it send orders or remove mandatory locks.

## 9. Operating defaults and risk assumptions

The following values are copied from or summarized from PRD §9. They are proposed research/demo parameters, not proven profitable or safe for live trading. Use the PRD and versioned configuration schema for the exact contract.

| Parameter | Initial proposed value |
|---|---|
| Mode | `PAPER` |
| Broker execution | Disabled |
| Account allowlist | Empty until explicitly configured |
| Canonical instrument / alias | XAUUSD / `XAUUSD.m` (verify alias) |
| Timeframes | M15 / H1 / H4 |
| Time standard | UTC |
| Maximum open positions / unresolved intents | 1 / 1 |
| Candidate TTL / maximum quote age | 90 s / 10 s |
| Risk per trade / aggregate stop risk | 0.5% / 0.5% |
| Maximum daily / weekly loss | 1.5% / 4.0% |
| Consecutive loss limit | 3 |
| Minimum net reward-to-risk | 2.0 |
| High-impact calendar lock | 30 minutes before and after |
| Required calendar max age | 3600 s |
| LLM | Advisory; 10 s timeout |
| Strategy versions | None enabled until validation |
| Scoring | Disabled; proposed 80/100 only if validated |
| Entry order type | MARKET only |
| Uncertain submission | Halt and reconcile; one submission attempt |
| Spread, deviation, post-trade free-margin limits | Unset; must be calibrated before execution |

Supported modes: `BACKTEST`, `PAPER`, `DEMO_MANUAL`, `DEMO_AUTO`. No live mode. `DEMO_AUTO` requires separate authorization and release-gate evidence; the default is off. Percent values are percentage points, not fractional multipliers. Position size uses verified broker metadata and calculation functions or the approved simulator contract, including costs. Round volume downward, reject below legal minimum, and recalculate risk/margin. Tiny demo balances may make any eligible entry impossible.

## 10. Safety invariants and failure behavior

- Fail closed on missing, stale, invalid or contradictory required evidence, agent errors, timeouts, unknown account type or unresolved broker outcomes.
- Never use a model score, human approval or configuration flag to bypass hard calendar, account, exposure, sizing or loss limits.
- Check verified demo account class, identity and server before each permitted submission and after reconnect.
- Require a valid immutable candidate, required approval, fresh quote, preflight, legal volume, protection, executor ownership and durable intent/reservation before submission.
- Never retry a potentially submitted order blindly. Record uncertainty, halt new entries and reconcile orders, deals and positions before resuming.
- Pause/halt blocks entries but not permitted monitoring, reconciliation or protective actions. Alert on unprotected positions; never report an unconfirmed protective action as successful.
- No secret exposure in logs, fixtures, prompts, commits or this context file. Keep the bridge, database and Redis on intended private networks.
- Use PostgreSQL constraints and transactions to enforce durable identities and transitions. A Redis lock or UI control alone is not a sufficient safety mechanism.

See AGENTS.md and the PRD for the complete invariants, state machines and verification requirements. An unimplemented mandatory check must reject, not return PASS.

## 11. Data and research assumptions

Use only closed candles for strategy features. Distinguish market event, observation and ingestion timestamps, and preserve point-in-time availability for higher-timeframe bars, news revisions and calendar events. Record dataset manifests, configuration hashes, strategy versions, costs, random seeds and evidence. Do not fill missing tradable prices with invented values or optimize using future information.

Start with the planned baseline trend-pullback strategy; add breakout and mean reversion only after the applicable validation steps. Freeze parameters before independent holdout evaluation. Include spread/bid-ask, commissions, slippage, applicable financing, intrabar uncertainty and execution constraints. Evaluate net expectancy, drawdown, profit factor, trade count and stress scenarios together. Keep unsuccessful trials and report inadequate coverage rather than implying a working filter or profitable strategy.

The research gate must use owner-approved pre-registered criteria and verified safety tests. PLAN.md G7 proposes positive modeled net expectancy, an agreed drawdown budget, adequate independent out-of-sample trades (initial proposal 100 where available), stress tests and forward paper observation. These are proposed research criteria, not guaranteed returns. Insufficient evidence leaves demo entries blocked.

## 12. Development status and release sequence

No checklist item was marked complete while preparing these documents. The existing implementation may contain useful components, but its current stage cannot be inferred from previous reports.

| Phase | Target | Current status |
|---|---|---|
| 0 | Discovery, constraints and ADRs | Not verified; first work item |
| 1A | MT5 Gateway API (first runnable deliverable) | Not started; fake-first, actual reads unverified |
| 1 | v0.1.0 Foundation and market feed via gateway | Not verified |
| 2 | v0.2.0 Quantitative features | Not verified |
| 3 | v0.3.0 Strategies | Not verified |
| 4 | v0.4.0 Calendar and AI intelligence | Not verified |
| 5 | v0.5.0 Ordered agents | Not verified |
| 6 | v0.6.0 Risk, controls and approvals | Not verified |
| 7 | v0.7.0 Simulation, research and G7 | Not verified |
| 8 | v0.8.0 Authorized demo execution | Blocked until G7 and applicable gates pass |
| 9 | v0.9.0 Dashboard and operations | Not verified; essential controls precede demo writes |
| 10 | v1.0.0 Release validation | Not verified |

PLAN.md is the authoritative checklist. Independent modules may be implemented in parallel only when their dependency contracts are stable. Do not equate an earlier working signal bot with a completed phase of the new architecture.

## 13. Open decisions and blockers

| Open question | Required evidence / decision | Reference |
|---|---|---|
| New repository baseline | Owner chose foxbot-engine; inspect actual Git status, initialization and optional legacy source | DISC-001–004 |
| Linux connection conflict root cause | Authorized read-only evidence, exact bridge/version, ownership and failure behavior; avoid parallel native sessions | DISC-014 / GW-T09 |
| Skills/tool availability | Inspect selected installed manifests and commands; archive alone proves no installed capability | DISC-013 |
| Which existing components are reusable? | Inventory reader, execution adapter, Telegram workflow and data models | DISC-001–004 |
| Which native/bridge MT5 environment is supported? | Verify OS, terminal, Python and exact compatible dependency pair | DISC-005 |
| What is the account class and accounting mode? | Sanitized read-only verification of authorized demo account | DISC-006 |
| What are actual symbol constraints? | Tick/point, volume, stops, costs, spread, margin, session, filling behavior | DISC-007–009 |
| Which hosting, authentication and database arrangement? | Owner-approved ADR and operational constraints | DISC-010–011 |
| Which calendar and historical data sources? | Rights, coverage, freshness, revisions and costs | DISC-011–012 |
| Which LLM provider and budget? | Owner decision, data terms, bounded latency and retention | PRD §14 |
| What is the approved research gate? | Pre-register criteria, holdout, cost/stress scenarios and drawdown budget | DISC-012, G7 |
| Are strategies eligible for demo promotion? | Independent research and forward observation evidence | BT-009–011, G7 |

Unknown values remain unknown until verified. Do not invent broker properties, credentials, datasets, strategy performance, deployment status or owner approval. Block only the dependent capability where safe isolated work is possible; no workaround may weaken safety gates.

## 14. First development session

Start `DISC-001–004`, `DISC-013` and `DISC-014`. Inspect the new repository, verify available skills and tools, identify any reusable legacy reference code, and create `docs/discovery.md`. No actual broker writes, no legacy repository changes. Follow DISC-005–012 for safe discovery and G0. Implement minimal FND scaffold and GW-001–015, tests GW-T01–10 in order. The first demonstration must be the fake gateway accepting simultaneous HTTP requests with max one upstream operation. Real read-only bridge verification requires explicit authorized demo credentials/environment and is separately recorded. Complete G1A before market ingestion; complete G1 before quant agents. If actual broker unavailable, record mock-only status and blockers.

Use the kickoff prompt in PLAN.md §21. Read the AGENTS.md skill matrix and selected manifests first; do not assume Dawamis paths or tool installation. Maintain verified-state register, queue/connection metrics evidence, API contract version, ADRs and handoff; only mark tasks verified after actual checks. Do not expose raw terminal RPC or create additional MT5 client sessions.

## 15. Maintaining context across sessions

This document is intended to stay current. Update it after material discoveries, approved architectural decisions, dependency changes, milestone completion or a meaningful blocker. Record the evidence location, date, relevant commit and verification status. Move detailed design decisions into ADRs, task completion into PLAN.md, and test output into appropriate reports instead of duplicating all implementation details here.

Keep the historical background distinct from verified current facts. Never convert a reported capability into a verified one without evidence. Do not update risk defaults, product requirements or release permissions merely to make a context summary consistent; use the appropriate reviewed change in the source document. If repository access is missing, state that explicitly.

### 15.1 Verified-state register

| Item | Initial state | Evidence to add |
|---|---|---|
| Gateway API implementation | Not verified / not started | G1A evidence, OpenAPI, queue/owner metrics and GW tests |
| Skill archive inventory | 15 manifests, 11 distinct names; 4 duplicate copies | Actual installed skill paths, tools and selected versions during DISC-013 |
| Repository URL / branch / commit | Unverified; workspace .git is read-only and uninitialized | [Phase 0 discovery](docs/discovery.md) |
| Current application version | Unknown | Tag, package metadata and release evidence |
| Dependency and bridge versions | Unknown | Lockfile and compatibility checks |
| Database schema revision | Unknown | Alembic revision and migration verification |
| Available data coverage | Unknown | Dataset manifests and QA reports |
| Active policy revision | None established in this documentation | Versioned policy and approval records |
| Strategy promotion status | No verified promotion | Research report and owner decision |
| Last passing quality checks | Not run for this documentation task | Actual commands and results |
| Broker write authorization | Not established; disabled by design | Explicit gate evidence and owner authorization |
| Latest milestone | None verified | PLAN.md checklist and gate sign-off |

### 15.2 Initial handoff

**2026-12-08 workspace update.** Phase 0 inventory and the Python 3.12 uv bootstrap are available. Complete the outstanding discovery and architecture items before G0. The [discovery report](docs/discovery.md) records the legacy reference, Git restriction, gateway unknowns and next tasks. The original planning handoff follows.

```text
Context date: 2026-12-08
Work completed: API-first revision of PRD, PLAN, AGENTS and PROJECT_CONTEXT; uploaded skill manifest inventory
Repository implementation status: not inspected or verified
Current phase: begin Phase 0 discovery
Next tasks: DISC-001 through DISC-004, DISC-013 and DISC-014; then G0 and G1A
Required evidence: docs/discovery.md and sanitized repository inventory
Known blockers: repository baseline, broker constraints, dataset coverage,
                strategy validation, hosting/auth decisions
Safety posture: PAPER; broker writes disabled; no live mode
Tests run: none against the application; document package checks only
Owner decisions: greenfield foxbot-engine, API-first MT5 gateway, skill usage; verify remaining implementation/policy details during discovery
```

### 15.3 Handoff update template

```text
Date / commit:
Current phase and task IDs:
Verified capabilities (with evidence):
Changes since previous session:
Decisions and ADR references:
Actual tests / commands / outcomes:
Remaining unknowns and blockers:
Safety and execution status:
PLAN.md checklist changes:
Next eligible task group:
```

**End of project context.**
