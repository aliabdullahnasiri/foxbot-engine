# FoxBot — Detailed Implementation Plan

> Repository execution guide for the multi-agent quantitative trading platform.

| Field | Value |
|---|---|
| Product | FoxBot |
| Document | PLAN.md |
| Revision | 2.0 — API-first |
| Date | 2026-12-08 |
| Source of requirements | [PRD.md](PRD.md) |
| Project background | [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) |
| Engineering instructions | [AGENTS.md](AGENTS.md) |
| Target | v1.0.0, validated demo release |
| Initial repository | `foxbot-engine` — new project; legacy FoxBot read-only reference |
| Initial instrument | XAUUSD, broker alias `XAUUSD.m` |
| Initial mode | PAPER; broker writes disabled |
| Status | Proposed implementation backlog; no tasks have been executed or marked complete |

## 1. How to use this plan

This is the engineering implementation companion to the PRD. It defines dependency order, task IDs, deliverables, verification, release gates, and safety requirements. Treat the PRD as the authoritative product specification and this plan as the implementation sequence. If implementation reveals a conflict, record an architectural decision and update both documents before proceeding. No task is complete merely because files exist or code compiles.

The planned architecture uses seven ordered agents: Clock, Feed, Structure, Setup, Risk & Size, Memory, and Final Review. A rejected or failed agent ends the evaluation. The optional LLM can interpret news and add restrictions; it cannot send orders or loosen a risk policy. Simulation, research and demo execution reuse the same decision logic. MT5 integration starts read-only; account-specific demo submission is gated until Phase 8.

**For the coding agent:** work on one task or tightly related task group per change. Inspect the repository, check existing interfaces, propose the smallest coherent diff, implement tests, run the relevant checks, document decisions, and update checklist status only after verification. Do not silently rewrite established integrations or invent broker behavior. Keep the system fail-closed. Never run order submission tests against real accounts. Do not expose credentials, access tokens or account numbers in commits, fixtures, logs or pull requests.

### 1.1 Progress and task management

- `[ ]` = not started or incomplete; `[x]` = implemented and independently verified.
- Use task IDs in GitHub issues, commit messages, test reports and PR descriptions.
- P0 requirements block the applicable release; do not mark a feature deferred without an owner-approved decision.
- Phase gates are dependencies, not calendar deadlines. A phase with a failing gate cannot unlock later broker write capabilities.
- Research outcomes may remain negative or inconclusive. A working paper system is still a valid engineering milestone; no trade must be forced to meet a release target.

### 1.2 Milestone dependency map

```mermaid
flowchart LR
  P0[Phase 0: Greenfield discovery] --> GW[G1A: MT5 Gateway API]
  GW --> P1[v0.1: Foundation and feed]
  P1 --> P2[v0.2: Quant]
  P2 --> P3[v0.3: Strategies]
  P1 --> P4[v0.4: Calendar and AI]
  P3 --> P5[v0.5: Seven agents]
  P4 --> P5
  P5 --> P6[v0.6: Risk and approval]
  P6 --> P7[v0.7: Backtest and simulation]
  P7 --> G{Research and safety gate}
  G -->|Pass| P8[v0.8: Demo execution]
  G -->|Fail or inconclusive| R[Paper only and research revision]
  P8 --> P9[v0.9: Dashboard and operations]
  P9 --> P10[v1.0: Release verification]
```

Calendar work, auth foundations and isolated research utilities may be implemented in parallel where their contracts are stable. Phase 5 may use typed risk-agent stubs that explicitly reject `RISK_NOT_IMPLEMENTED` until Phase 6. No stub may return a permissive PASS. Phase 7 must pass before any automated code can transmit a demo entry request. Phase 9 monitoring infrastructure can be built earlier; essential alerts and operational controls must be ready before Phase 8 submits any demo order.

## 2. Definition of done and engineering standards

A task is done only when the code is merged, all applicable tests pass, configuration and interfaces are documented, relevant migrations are verified, and its acceptance evidence is linked. Behavior changes require tests for both success and failure. Financial calculations require explicit units, rounding and edge cases. Any external integration is tested with a mock/simulator first, then an isolated authorized demo connection where applicable.

| Area | Standard |
|---|---|
| Python | Type hints on public interfaces; Python 3.12+ target subject to adapter compatibility spike |
| Dependencies | `uv.lock` committed; exact bridge compatibility verified; no unreviewed updates in production-like environments |
| Formatting | Ruff format and lint; Pyright type checking; no ignored critical warnings without documented rationale |
| Tests | pytest; unit, integration, contract, failure-injection, replay and smoke markers |
| Transactions | PostgreSQL integration tests for locks and unique constraints; SQLite is not a substitute for concurrency validation |
| Money | Decimal at financial/domain/API boundaries; explicit currency and broker precision; floating-point acceptable for vectorized features with declared tolerance |
| Time | UTC-aware datetimes; injectable clock; never call system clock from pure strategy logic |
| Logging | Structured and redacted; correlation IDs; stable reason codes |
| Configuration | Typed schema, explicit units and immutable version/hash; reject unsafe/missing required inputs |
| Security | Secret scanning, least privilege, authn/authz, private bridge and explicit demo account check |
| Documentation | README and module docs updated, OpenAPI generated from implementation, runbooks tested |

Suggested quality checks to configure and run in CI after the project skeleton exists:

```bash
uv sync --locked --group dev
uv run ruff check .
uv run ruff format --check .
uv run pyright
uv run pytest -m unit
uv run pytest -m integration
uv run pytest -m contract
uv run pytest -m safety
```

The task markers, groups and commands above are intended project conventions and must be implemented/configured; they are not claims about the existing repository. Default CI must use simulator/mocks and an ephemeral PostgreSQL/Redis service. Demo tests are excluded from default CI, require an explicit protected opt-in, and use only a verified allowlisted demo account.

## 3. Phase 0 — Discovery, safety boundary and architectural decisions

**Dependencies:** None. **Output:** reviewed repository baseline and an agreed integration contract. **PRD coverage:** FR-001–007, FR-039, FR-050, NFR-01/05/07.

### P0.1 — Inspect new repository and optionally audit legacy FoxBot

- [ ] `DISC-001` Inspect the new repository and branch state; record empty or initialized state. If explicitly available, inspect legacy README, lockfile, MT5 integration, Telegram signal parser, database models, environment names, tests and Docker files as reference only. Record current version, working modules and technical debt in `docs/discovery.md`.
- [ ] `DISC-002` Identify reusable MT5 reader and execution methods, instrument alias handling, bridge authentication, error handling and tested order lifecycle. Record differences from the PRD. Copy only reviewed reusable components behind the new gateway adapter; never modify the legacy repo as part of greenfield work.
- [ ] `DISC-003` Verify license/ownership, source/data use rights and environment boundaries. Search Git history and working tree for accidentally committed secrets; rotate any exposed credentials through the appropriate owner workflow.
- [ ] `DISC-004` Create an initial issue backlog and document legacy compatibility and migration approach. Do not delete the previous Telegram-signal workflow without a separate decision; if retained, treat its messages as untrusted observations, not authority to execute.

### P0.2 — MT5 read-only capability spike

- [ ] `DISC-005` Confirm OS, terminal version, Python version and whether native MT5 or the existing Linux/Wine bridge is used. Record compatible bridge/RPyC versions if applicable and lock the tested pair. Isolate bridge/VNC from public network access.
- [ ] `DISC-006` Connect read-only to an authorized demo account. Verify actual account class, server, currency, accounting mode (netting or hedging), trade permission metadata and stable instrument alias. Capture sanitized fixtures.
- [ ] `DISC-007` Inspect XAUUSD symbol metadata: digits, point, tick size/value, contract size, volume min/max/step, stop and freeze levels, margin behavior, execution/filling capability and broker session schedule. Record which properties are absent or require explicit configuration.
- [ ] `DISC-008` Demonstrate quotes, closed M15/H1/H4 bars, account state, positions/orders/history and calculation methods without calling `order_send`. Capture response/error shapes, UTC and current-bar behavior.
- [ ] `DISC-009` Test timeout, reconnect and mismatched account handling with read calls. Reproduce the reported Linux multi-connection problem only with an authorized read-only isolated experiment if feasible; do not assume its cause. Determine bounded timeouts, gateway ownership and private network arrangement.

### P0.3 — Decisions to record

- [ ] `DISC-010` Add ADRs in `docs/adr/` for modular monolith, durable PostgreSQL authority, broker execution isolation, demo-only modes, UTC event model, dataset/LLM provenance and backtesting cost assumptions. Add ADR for one gateway owner/session, API boundaries, no direct RPC, fake-first integration and command idempotency.
- [ ] `DISC-011` Owner chooses supported account accounting mode, host, database placement, data/calendar sources and auth mechanism. Record unconfirmed values as blockers for demo activation, not as guessed settings.
- [ ] `DISC-012` Define safe research data collection and a pre-registered strategy evaluation protocol before tuning strategies. Record proposed cost/stress scenarios, independent test periods, minimum sample and drawdown acceptance budget.

- [ ] `DISC-013` Discover the available Codex skills using AGENTS.md skill matrix; identify duplicate Prowl manifests, verify selected paths/versions and tools (`prowl`, `rtk`, `gh`, `uv`) before invoking them. Record unavailable tools and applicable fallback. Do not install, edit or execute hooks from the supplied archive automatically.
- [ ] `DISC-014` Write gateway discovery report: configured terminal/account reference, bridge versions, process ownership, network layout, authorized test limits, current connectivity failure evidence and unknowns. Choose fake transport by default and document exact conditions for a real read-only spike.

**Gate G0:** new repository baseline inventoried; DISC-013/014 complete; legacy reference (if available) inventoried; demo account and read capabilities verified or mocked with blocker recorded; no real orders or public bridge; unresolved broker parameters prevent submission. Freeze a first architecture revision.

## 4. Phase 1 — v0.1.0: Gateway API first, then foundation and market data

**Dependencies:** G0. **Goal:** independently usable MT5 Gateway API as the first deliverable (G1A), then engine foundation and validated market ingestion (G1). **PRD:** GW-FR-001–015, FR-001–007, FR-066, NFR-02/05/07/08. Implement only the minimal scaffold/config/auth/test pieces of FND-001–008 necessary to build the gateway before full engine ingestion; do not start quant/agents until G1.

### P1.1 — Repository scaffold

- [ ] `FND-001` Create or align `src/foxbot/` layout and application entry points. Add `pyproject.toml`, `uv.lock`, `.python-version`, `.gitignore`, `.dockerignore`, `README.md`, `.env.example`, configuration schema and safe default policy.
- [ ] `FND-002` Define domain enums and immutable types: `TradingMode`, `ControlState`, `Timeframe`, `Side`, `AgentStatus`, `ReasonCode`, `InstrumentSpec`, `Quote`, `Candle`, `AccountSnapshot`. All numeric/time validation at boundaries.
- [ ] `FND-003` Implement `Clock` protocol, `SystemClock` and `ReplayClock`; add stable ID/hashing conventions with canonical serialization of UTC times and decimals.
- [ ] `FND-004` Define read-only broker protocol and typed exceptions (`BrokerUnavailable`, `AccountMismatch`, `InvalidMarketData`, `UnsupportedInstrument`); separate write protocol initially unavailable. Supply `FakeBrokerReader` for tests.
- [ ] `FND-005` Configure FastAPI app factory, settings, dependency injection, consistent error envelope, request IDs, `/api/v1/health/live`, `/api/v1/health/ready` and `/api/v1/status`. Readiness is distinct from execution permission.
- [ ] `FND-006` Establish SQLAlchemy session/unit-of-work pattern, Alembic, PostgreSQL service, Redis service and Docker Compose development environment. Implement migrations and test upgrade from empty DB and representative prior schema.
- [ ] `FND-007` Establish auth/roles, protect non-health endpoints, restrict mutating requests, service identity permissions and audit context. Choose OIDC or a well-tested local identity solution; avoid hand-rolled password/token cryptography.
- [ ] `FND-008` Add CI jobs for lint, type checking, unit/integration tests, dependency and secret scanning. Enforce branch protection and protected deployment/demo environment where available.

### P1.G — First runnable product: MT5 Gateway API

**Order:** minimal FND scaffold → GW-001–004 fake-first → GW-005–010 endpoints/security → GW-011–015 operational and command contracts → gateway tests → G1A. Complete remaining FND/MKT tasks only after gateway contracts are stable. No trading algorithms, LLM, dashboard or actual order writes in this milestone.

| Task | Implementation and concrete acceptance |
|---|---|
| [ ] `GW-001` | Create `src/foxbot/gateway/` with app factory, typed settings, protocols and separate `foxbot.gateway.main:app`; establish `GatewayTransport`, `FakeMT5Transport`, DTOs and failure enums. Fake starts without Wine/credentials. |
| [ ] `GW-002` | Implement bounded serialized owner lane, single session lifecycle, startup/shutdown, queue capacity, per-operation deadline, priority/fairness, process-local instrumentation. All SDK calls including last_error run on owner lane. Prove max active = 1. |
| [ ] `GW-003` | Implement private MT5 transport based on tested mt5linux/RPyC or native host. Lock compatible dependencies; only gateway has access to bridge, credentials and SDK. Adapter normalizes results and None/empty semantics. No reconnect per request. |
| [ ] `GW-004` | Implement connection state machine, generation, identity check, liveness/readiness, bounded backoff, error mapping, stale states, recovery fence. Do not release lane on caller cancellation. Quarantine stuck owner; require proof of termination before replacement. |
| [ ] `GW-005` | Build terminal/account/status and symbol/tick endpoints; strict schemas, time/decimal conversion, sanitized responses, account identity and freshness. |
| [ ] `GW-006` | Implement bounded candle/tick history, current positions/orders, deal and order history endpoints, cursor/range limits, chunking and stable errors. Closed-only default; no long job monopolizes owner. |
| [ ] `GW-007` | Add typed profit/margin calculations and non-submitting precheck; explicitly distinguish precheck from authorization. Never call order_send. |
| [ ] `GW-008` | Implement read/calculate/admin/execute service scopes, private service auth, request ID, rate limits, redacted audit/error handling, 401/403/409/422/429/503/504 contracts. Use thin routers, Pydantic schemas, services and ports. |
| [ ] `GW-009` | Create gateway owner/command/attempt migrations with constraints, PostgreSQL transaction ownership and durable idempotency. Commands default disabled for actual broker; fake command store uses same interface. Test migration and duplicate keys. |
| [ ] `GW-010` | Implement audited reconnect command for pinned identity only, idempotency, status endpoint and safe conflict when unresolved or in-flight. No arbitrary login/session API. |
| [ ] `GW-011` | Define future private execution command schema (intent ID, action, expected version), query status and fake submission/close/cancel scenarios. Wire no real order_send in Phase 1. Externally accessible direct order endpoints are forbidden. |
| [ ] `GW-012` | Implement typed async `GatewayBrokerClient` using HTTP with bounded timeout, error translation, service auth, read-only retry policy and correlation IDs. Inject into engine ingestion; no direct MT5 dependencies or bridge network outside gateway. |
| [ ] `GW-013` | Create Compose profiles `fake` and opt-in `mt5-read` with one gateway replica, one ASGI worker, no reloader, private `broker-private` and `engine-private` networks; terminal lifecycle externally managed or verified container. Publish gateway to loopback/private interface only. Add healthchecks and safe start/stop runbook. |
| [ ] `GW-014` | Expose metrics for queue depth/wait, operation time, inflight, init/reconnect count, generation, stale reads, timeout, overload, failure, unknown command; add structured logs and minimal alert conditions. |
| [ ] `GW-015` | Produce gateway OpenAPI, example requests and error/status contracts, `docs/gateway.md`, architecture ADR, fake/real-read setup and security/operational runbooks. Provide scripts for concurrent read-only load check and fixture capture, no credentials in examples. |

**Suggested module map:** `gateway/{main,settings,schemas,routers,services,transport,owner,lifecycle,commands,auth,metrics}.py` (split by concern as needed), `execution/gateway_client.py`, `tests/gateway/{unit,contract,integration,safety}/`. Use the API/schema/service/test skills as applicable; adapt to FoxBot paths and unit-of-work boundary. Use Alembic skill for GW-009. Use Prowl code-search/change-safety when an index exists. Prefer protocols plus dependency injection; no static class pattern if it breaks owner lifetime.

**Gateway verification checklist:**

- [ ] `GW-T01` Fake transport: 20 concurrent clients, at least 100 mixed reads; all accepted requests resolve or fail explicitly; assert max upstream inflight 1, init count 1 absent deliberate reconnect; no response cross-contamination. GW-AT-01/02.
- [ ] `GW-T02` Capacity/deadlines: queue full returns 429/503, stale queued tasks not executed, bounded history chunks, priorities do not starve ordinary reads. GW-AT-03.
- [ ] `GW-T03` Fault injection: caller cancel/timeout while native operation still running, bridge disconnect, stuck operation, shutdown/restart; assert no overlapping owner and no blind reconnect. GW-AT-04/09.
- [ ] `GW-T04` Wrong account, server, class and generation, stale snapshots: no readiness or execution permission; no arbitrary account selection. GW-AT-05.
- [ ] `GW-T05` HTTP contracts: account/symbol/tick/bar/position/order/deal/calc, UTC/Decimal, pagination, error mapping, `None` versus empty, invalid and unsupported values. GW-AT-06.
- [ ] `GW-T06` Permission matrix, invalid/expired credentials, rate limit, reconnect conflict, secret/log redaction, disabled direct write routes, no raw RPC network access for engine. GW-AT-07/11.
- [ ] `GW-T07` PostgreSQL concurrency and migrations; idempotent command replay, same-key different payload conflict, duplicate command/attempt prevention, restart status. GW-AT-08/09.
- [ ] `GW-T08` Fake write commands: ambiguous send/close/cancel outcome, no retry, status UNKNOWN and halt, protected reconciliation; no native order_send. GW-AT-08/12 (simulated evidence only).
- [ ] `GW-T09` Opt-in authorized real read-only smoke: connect one session; exercise concurrent HTTP readers, version/metadata, clean reconnect and shutdown, record measured latency/overlap and sanitized evidence. GW-AT-10. If bridge inaccessible, record blocked rather than claim passed.
- [ ] `GW-T10` Compose/network review, contract client smoke, OpenAPI, Ruff, Pyright, pytest, migration and operational runbook; demonstrate no normal CI connection to real MT5. GW-AT-02/11.

**G1A (first deliverable) — MT5 Gateway:** fake gateway passes tests; API is independently runnable; one owner is enforced; reads and administration are authenticated; actual writes disabled; engine client contract frozen; queue/failure semantics tested. Real integration is explicitly a separate read-only evidence gate (GW-T09) and remains blocked if unavailable. A mock-only G1A is labeled fake-only; it cannot unlock claims of working MT5 connectivity or any broker writes. Gate G1 requires actual read-only smoke or a recorded blocker that limits release to fake/paper data only. Do not proceed into quant development until the gateway/API and G1 foundation pass the applicable gates.

**First local verification (after scaffold, adapt actual commands):** `uv sync --locked --group dev`, `uv run ruff check .`, `uv run ruff format --check .`, `uv run pyright`, `uv run pytest tests/gateway`, `docker compose --profile fake up --build`, and authenticated health/read requests using a test token. Run the real read profile only with authorized demo environment, not as normal CI. Do not assume these files/commands already exist.

### P1.2 — Market data adapter and ingestion

- [ ] `MKT-001` Implement engine `BrokerReader` using `GatewayBrokerClient` (GW-012); normalize gateway DTOs into domain types. Never connect to MT5 directly. Distinguish empty/error/stale and preserve generation and provenance.
- [ ] `MKT-002` Validate terminal/account identity and instrument metadata on startup and reconnect. Store account references and versioned symbol snapshots; do not store broker passwords in DB.
- [ ] `MKT-003` Add initial migrations for accounts, instruments, candles, candle revisions, source health, dataset manifests and account snapshots. Unique candle key and OHLC constraints; UTC timestamp indexes.
- [ ] `MKT-004` Implement closed-bar reader and persistence. Exclude forming bars using broker clock/bar close rules (zero bar is current); handle market close where the last bar may need validated closure rather than blindly trusting index. Preserve actual availability time.
- [ ] `MKT-005` Validate finite values, positive prices, candle OHLC, ordering, duplicates, expected timeframes, quote age and expected gaps based on approved session schedule. Reject unknown session coverage rather than filling gaps with invented candles.
- [ ] `MKT-006` Build historical backfill with bounded chunks, cursor, deduplication, correction history and resumability. Record gaps and provenance. Never overwrite immutable dataset manifests in place.
- [ ] `MKT-007` Add scheduled ingestion tasks, periodic account snapshot and connection health checks. Use durable work identity and single scheduler; retries limited to safe read operations.
- [ ] `MKT-008` Implement read API for instruments, candles and account metadata with cursor/range limits. No credentials in responses.
- [ ] `MKT-009` Build dataset export/import manifest tool for replay fixtures. Include data checksum, source, timeframe, time range, actual availability and instrument metadata revision.

### P1.3 — Verification

- [ ] `MKT-T01` OHLC constraints, duplicate upsert, correction tracking, nonfinite values, gaps and invalid timeframe tests.
- [ ] `MKT-T02` UTC/DST fixtures, forming-bar exclusion, exact higher-timeframe boundary, clock drift and weekend/session-gap handling.
- [ ] `MKT-T03` Fake broker contract tests for empty and failed responses, timeout/reconnect, alias mismatch and wrong-account detection.
- [ ] `MKT-T04` PostgreSQL migration, unique constraint and concurrent ingestion tests; replay export/import checksum validation.
- [ ] `MKT-T05` Read-only demo smoke check with `order_send` disabled by construction; record captured metadata and latency. If environment unavailable, mark the integration gate blocked.

**Gate G1 / v0.1.0:** G1A passes; gateway and engine service start; local database migrations succeed; ingestion deduplicates closed bars; health reflects missing data and broker state; all relevant tests pass; no actual broker write port is wired (fake command contract permitted). Publish release notes including actual data coverage and unresolved broker compatibility.

## 5. Phase 2 — v0.2.0: Quantitative feature engine

**Dependencies:** G1. **Goal:** causal, versioned and reproducible market features. **PRD:** FR-008–012, FR-053, AT-01/02/17.

- [ ] `QNT-001` Define immutable `FeatureSpec`, `FeatureValue`, `FeatureSnapshot`, `Readiness` and versioned `SnapshotBuilder`. Include feature parameters, input candle IDs, source data hash and decision timestamp.
- [ ] `QNT-002` Implement SMA/EMA with explicit seed, warm-up, numerical tolerance and missing-value handling. Compare fixtures to hand calculations and a pinned reference library where possible.
- [ ] `QNT-003` Implement RSI, ATR and ADX using documented Wilder smoothing, previous-close behavior and denominator-zero rules. Verify rising, falling, flat and gap scenarios.
- [ ] `QNT-004` Implement Bollinger Bands, Z-score, ROC, MACD and daily 20-return annualized volatility with explicit period and annualization assumptions. Add 50-day SMA-relative trend feature. Do not annualize M15 returns using a daily multiplier.
- [ ] `QNT-005` Implement causal swing high/low detection with configurable left/right confirmation bars; record confirmation time. Define deterministic tie-handling and prohibit access to future confirmation bars. Add trend, range and high-volatility classification with precedence rules and UNKNOWN fallback.
- [ ] `QNT-006` Align M15 decisions to the latest *closed and available* H1/H4/D1 data. Build snapshots using historical availability and an injected clock. If a required timeframe is absent or not warmed up, return NOT_READY.
- [ ] `QNT-007` Persist feature evidence references and versions; add `/market/features` endpoint. Cache recomputable features by immutable input hash; never use cache alone as decision evidence.
- [ ] `QNT-008` Benchmark snapshot and feature calculation on realistic one-symbol data. Document runtime and memory; optimize only measured bottlenecks.
- [ ] `QNT-T01` Add indicator golden-vector tests and property checks (nonnegative ATR, valid RSI bounds, valid bands), flat/missing/gapped data and warm-up tests.
- [ ] `QNT-T02` Run causality test: append future bars and verify the feature output for an earlier decision remains unchanged. Test pivot confirmation and partial higher-timeframe candles.
- [ ] `QNT-T03` Check repeat computation under frozen dependency versions and numerical tolerance; compare exported features against dataset manifest hashes.

**Gate G2 / v0.2.0:** quantitative features reproduce from frozen input, explicitly expose readiness, and pass future-data leakage tests. No strategy code may trade on incomplete features.

## 6. Phase 3 — v0.3.0: Strategy engine

**Dependencies:** G2. **Goal:** deterministic versioned strategy contract and a research baseline. **PRD:** FR-013–018.

- [ ] `STR-001` Define `Strategy`, `StrategyParams`, `StrategyResult`, `CandidateDraft`, `SetupEvidence`, versioned registry and immutable parameter hash. Strategies receive snapshots only; no network, mutable broker state or wall-clock access.
- [ ] `STR-002` Implement `TrendPullback v0.1.0` as specified in PRD §6.3: H4 EMA50/EMA200 plus ADX, H1 EMA50 confirmation, M15 EMA20 crossover with RSI, ATR-based stop and gross target. Use an illustrative 2.5 gross reward/risk target to permit a separate 2.0 net-ratio test after costs; reject if net ratio fails. Verify exact side conditions and boundaries.
- [ ] `STR-003` Implement tick-aligned draft entry/stop/target representation. At signal stage, preserve reference quote and do not claim a fill. Simulated entry must use first available executable quote after evaluation; final broker preflight checks actual price deviation and protective levels.
- [ ] `STR-004` Add deterministic candidate arbitration; conflicting directions reject. Rank qualified same-side candidates by configured rule score if validated; otherwise use explicit strategy priority then stable ID. Record all considered candidates and rejection reasons.
- [ ] `STR-005` Define a scoring rubric per strategy before enabling score filtering. Start with binary pass/no-setup if no validated rubric exists. Store factor values, weight version and threshold; never label score as win probability.
- [ ] `STR-006` Persist strategy registry and revisions; support explicit enablement/approval and `/strategies` read endpoint. Newly added versions remain disabled for demo execution.
- [ ] `STR-007` Add experimental breakout and mean-reversion strategy skeletons or implementations only after the baseline gate. Document lookback, thresholds, entry/exit semantics, market regime requirements and causal evidence. Keep disabled until separately validated.
- [ ] `STR-T01` Test exact long/short/no-setup truth tables, flat/insufficient inputs, timestamp causality, stop side and tick rounding.
- [ ] `STR-T02` Test conflict rejection, stable tie-break, parameter change hash, disabled strategy and duplicate registration.
- [ ] `STR-T03` Test strategy isolation from broker APIs and nondeterministic clock/network dependencies; use immutable snapshot fixtures.

**Gate G3 / v0.3.0:** baseline strategy produces reproducible draft decisions with evidence; invalid/missing conditions yield NO_SETUP; no strategy is promoted for demo writes. Score gating remains off until its rubric passes validation.

## 7. Phase 4 — v0.4.0: Economic calendar and AI intelligence

**Dependencies:** G1; can overlap Phase 2/3. **Goal:** deterministic news lock with optional bounded LLM interpretation. **PRD:** FR-027–032, AT-03/04.

### P4.1 — Required calendar

- [ ] `NEWS-001` Approve official/licensed calendar sources and coverage requirements (initially USD events affecting XAUUSD). Specify event types, impact classifications, source precedence, polling, usage rights, timezone and reschedule semantics. BLS/Fed are candidate sources; do not assume one source covers all relevant events.
- [ ] `NEWS-002` Implement source interface and one reliable structured adapter first. Store source event identity, original zone, scheduled UTC time, `known_at`, source URL, fetch health and revisions. Use mocked fixtures for DST, changes and malformed records.
- [ ] `NEWS-003` Add `CalendarCoverage` and deterministic `NewsLockPolicy` with inclusive configurable before/after windows. Required stale/unknown/out-of-coverage data vetoes new entries. Use versioned affected-instrument mapping.
- [ ] `NEWS-004` Add schedule refresh, backoff, dedupe and event revision history. Recompute pending locks on reschedule; expose `/calendar/events` and current source coverage/readiness.
- [ ] `NEWS-005` Implement point-in-time historical calendar dataset adapter. If archived knowledge-time data is unavailable, mark that research run as lacking historical calendar coverage and use a separately labeled market-only experiment; it cannot satisfy news-aware promotion evidence.

### P4.2 — Optional LLM

- [ ] `AI-001` Define `NewsItem`, `NewsAnalysis`, `Impact`, `Sentiment`, `Recommendation` and strict JSON output validation (enums, evidence IDs, expiration, length bounds).
- [ ] `AI-002` Implement provider protocol, fake provider and one owner-approved LLM provider. Use structured output where available, timeouts, cost/token budgets and no tools/broker credentials. Pin prompt and schema versions; allow provider failure.
- [ ] `AI-003` Treat source article text as untrusted; bound input, enforce schema, validate cited evidence, redact sensitive metadata and disallow execution instructions. Persist model, prompt, evidence and output hashes and timestamps within license/retention limits.
- [ ] `AI-004` Support `disabled`, `advisory`, `required_veto`. Advisory unavailable does not bypass deterministic locks. In required mode, invalid/stale/missing AI result vetoes entry. The model can request additional vetoes, never grant permission or alter risk limits.
- [ ] `AI-005` Cache valid analyses by evidence/model/prompt version with expiration; queue bounded independent tasks and prevent LLM outages from delaying protective exits.
- [ ] `NEWS-T01` Test timezone conversion, event-window boundaries, calendar stale/unknown coverage, duplicate/rescheduled events, changed times and historical availability.
- [ ] `AI-T01` Test malformed JSON, unknown evidence, excessive output, timeout, provider failure, stale response and injected article instructions; assert no execution client is reachable.
- [ ] `AI-T02` Test all LLM modes and ensure deterministic NEWS_LOCK cannot be overridden by favorable model output.

**Gate G4 / v0.4.0:** required calendar health and locks work independently of the LLM; AI schema and prompt-injection tests pass or optional LLM remains disabled. Source coverage limitations are visible and fail closed for required trading evaluation.

## 8. Phase 5 — v0.5.0: Seven-agent orchestration

**Dependencies:** G3, G4. **Goal:** immutable evaluation snapshots, ordered decisions, audit and operator read API. **PRD:** FR-019–026, FR-060/061/067.

### P5.1 — Contracts and persistence

- [ ] `AGT-001` Define `EvaluationContext`, `AgentResult`, `EvidenceRef`, typed candidate patches and stable `ReasonCode`. Require agent name/version/order, status, reason, duration and evidence. Validate no later agent can loosen risk or modify approved setup.
- [ ] `AGT-002` Implement `EvaluationKey` from mode namespace, account, instrument, closed bar, strategy bundle and policy revision. Store immutable snapshots, evaluation deadlines and results. Add migrations for strategy/policy revisions, evaluation runs, snapshots, agent results, candidates and audit events.
- [ ] `AGT-003` Implement evaluation orchestration in fixed order; fail-closed on timeout, exception, unknown result or mismatch. After a veto mark downstream agents SKIPPED. Persist results durably and transition evaluation once; repeated jobs return existing state or resume via controlled recovery.
- [ ] `AGT-004` Implement deterministic scheduler identity, bounded evaluation jobs and one evaluation per configured closed bar. Duplicate Celery delivery must not cause duplicate decisions. Stale incomplete evaluations expire; never treat an incomplete evaluation as approved.

### P5.2 — Agents

- [ ] `AGT-005` Clock: verify session, clock health, calendar coverage and active event locks, relevant controls; log exact policy and event IDs.
- [ ] `AGT-006` Feed: verify data QA, freshness, required warm-up, quote/spread and broker read status; reject absent mandatory thresholds in executable mode.
- [ ] `AGT-007` Structure: consume causal features, classify regime and trend, enforce strategy-independent structural constraints; log comparisons.
- [ ] `AGT-008` Setup: execute allowed strategy revisions and deterministic arbitration, generate candidate draft or veto; record score or unavailable reason.
- [ ] `AGT-009` Risk & Size: define port and fail-closed stub if Phase 6 not yet implemented; no approved final candidate without valid sizing.
- [ ] `AGT-010` Memory: define port for reconciled risk history and cooldown checks; until Phase 6 data available, veto unknown state. Do not require an LLM or vector database for trade memory.
- [ ] `AGT-011` Final Review: verify exactly seven PASS results, policy/evidence completeness, snapshot freshness and optional validated AI veto; reject if mandatory evidence changed. Persist immutable candidate hash and expiry only on valid approval eligibility.
- [ ] `AGT-012` Add `/evaluations` and `/evaluations/{id}`, `/candidates`; cursor pagination, filters, reason and evidence timeline. Add manual evaluation request route with idempotent identity and bounded authorization; no order route in this phase.

### P5.3 — Verification

- [ ] `AGT-T01` Table-driven tests with veto at each of seven positions; verify no later evaluation occurs, downstream statuses SKIPPED and correct rejection reason.
- [ ] `AGT-T02` Timeout/exception/invalid schema, mutation attempts, missing or mismatched evidence, expiry and policy change cases; no final approval.
- [ ] `AGT-T03` Duplicate scheduler deliveries, simultaneous workers, process restart, incomplete transaction and durable uniqueness integration tests.
- [ ] `AGT-T04` API tests for auth, query filters, stable errors and complete evidence serialization; verify decision snapshot never exposes secrets.

**Gate G5 / v0.5.0:** orchestration and audit work for all seven paths. Risk or memory stubs, if present, must still block approval. All deterministic failure paths end safely. No broker submission functionality enabled.

## 9. Phase 6 — v0.6.0: Risk, approval and durable controls

**Dependencies:** G5. **Goal:** broker-aware sizing, state machines, risk ledger and safe intent lifecycle (simulated only). **PRD:** FR-033–042, FR-044, FR-064/066, AT-06–10/15/20–22/26.

### P6.1 — Financial domain and risk rules

- [ ] `RSK-001` Implement validated typed policy revision: percentage-point units, account currency, required demo metadata, risk fractions, aggregate exposure, daily/weekly loss, free-margin buffer, max positions, spread and deviation thresholds. Unsafe or absent required thresholds block entries.
- [ ] `RSK-002` Implement monetary sizing calculator using approved broker calculation port and simulator equivalent. Size down to legal volume grid; recompute loss, commission/cost/slippage buffers and net reward/risk. Verify no double counting of spread and no rounding above budget.
- [ ] `RSK-003` Implement stop/target validation and direction-aware tick rounding, min stop/freeze constraints and entry-price tolerance. Reject changed/invalid levels rather than silently relaxing protection.
- [ ] `RSK-004` Implement margin estimate and policy limits with account currency conversion as applicable; missing profit/margin estimates veto. Margin is not a substitute for loss/risk budget.
- [ ] `RSK-005` Implement daily/weekly equity loss ledger with period-start baselines, net external cash-flow adjustment, open floating P&L, realized results, fees and restart-safe boundaries. Use UTC day and Monday UTC week; require reconciled start state.
- [ ] `RSK-006` Implement aggregate estimated stop-risk and outstanding risk reservation accounting, consecutive closed-round-trip losses, external exposure and cooldown. Treat unresolved intent and unknown position ownership as blockers.
- [ ] `RSK-007` Replace Risk & Size and Memory stubs with complete deterministic implementations. Persist monetary inputs, computed volume, estimated risk, margin, costs and rule evidence.

### P6.2 — Approval and controls

- [ ] `CTL-001` Implement persistent `DISABLED/PAUSED/READY/DEGRADED/HALTED` state and mode transitions. Default PAPER and execution off. There is no live mode. Resume requires healthy/reconciled state and explicit permission, not just worker restart.
- [ ] `CTL-002` Create immutable approval object bound to candidate hash, account, policy revision, expiry, actor and mode; separate approve/decline/revoke. Authenticated API, idempotency keys and optimistic version checks. Demo-auto activation remains unavailable until later release gate.
- [ ] `CTL-003` Implement execution intent model, unique candidate linkage, state machine and append-only attempt evidence. Persist authorization before queue notification; do not call MT5 in this phase.
- [ ] `CTL-004` Implement transactional reservation acquisition/release, account-scoped locking and one unresolved intent limit. Establish lock order; test PostgreSQL concurrency. Retain reservations on uncertain state.
- [ ] `CTL-005` Implement policy creation/activation with paused entry, explicit actor/reason, revision hash, audit and invalidation of unsubmitted candidates. Existing position management remains independent.
- [ ] `CTL-006` Add `/risk/status`, `/policies`, `/controls/*`, candidate approval/decline and intent read routes. Enforce permissions and reauthentication for high-impact mode changes; API approval cannot bypass revalidation.
- [ ] `CTL-007` Add audit/idempotency and transactional outbox events for approval, pause and critical state transitions. Persist notifications before worker retries; do not let notification delivery affect risk/intent state.

### P6.3 — Risk and control verification

- [ ] `RSK-T01` Golden fixtures for long/short, account currencies, min/max/step, small equity, non-linear fee calculation, invalid tick size, invalid stop and rounding. Property-test accepted size never exceeds modeled budget.
- [ ] `RSK-T02` Test USD 100 equity / 0.5% test risk gives USD 0.50 budget; if minimum lot loss is USD 2, assert rejection. Test that gaps can exceed modeled risk and are reported, not clipped.
- [ ] `RSK-T03` Test daily/weekly boundaries, deposits/withdrawals, floating loss, partial closes, commissions, breakeven and restart restoration without double-counting.
- [ ] `CTL-T01` Concurrent approval, idempotency replay/body mismatch, expired/tampered hash, changed policy, disabled/wrong account and insufficient permission tests.
- [ ] `CTL-T02` PostgreSQL lock/risk reservation tests: two workers cannot reserve conflicting exposure; unknown intent retains reservation; rollback does not free committed reservations incorrectly.
- [ ] `CTL-T03` Pause/halt during evaluation and after approval but before submission; control and audit survive Redis loss and process restart. Ensure exit/reconciliation workflow remains permitted.

**Gate G6 / v0.6.0:** sizing and ledger verified; durable state/approval/risk rules complete; full seven-agent approval possible in simulated mode only. No broker writes. Passing risk rules is not evidence that the baseline strategy is profitable.

## 10. Phase 7 — v0.7.0: Backtesting, paper simulation and research gate

**Dependencies:** G6. **Goal:** realistic, reproducible simulation and failure-injection evidence before broker writes. **PRD:** FR-051–059, NFR-08, AT-17/24/25.

### P7.1 — Dataset and historical clock

- [ ] `BT-001` Implement immutable dataset manifest with OHLC/tick data, instrument metadata, time range, hash, point-in-time availability, missing-data policy, calendar coverage and modeled broker costs. Validate license and storage integrity.
- [ ] `BT-002` Implement `ReplayClock` and event queue: quote, bar-close availability, calendar knowledge, evaluation, intent, fill, exit and mark-to-market. Define deterministic ordering for same-time events; a fill cannot use a price before decision/authorization.
- [ ] `BT-003` Construct historical snapshots through the same feature and agent contracts. No future OHLC, later event revisions, future-trained model or modern LLM historical hindsight. Label calendar/AI coverage gaps explicitly.

### P7.2 — Simulated broker and execution engine

- [ ] `SIM-001` Implement `SimBrokerReader` and `SimBrokerExecutor`; valid symbols, margin, tick/volume rules, account equity, costs and bid/ask quote model. No dependency on real MT5 credentials.
- [ ] `SIM-002` Model market fills at the next executable quote with configurable slippage and costs, broker rejection, partial fills, unfilled residual, gaps and financing where applicable. Use conservative stop-first when both SL and TP touch within an ambiguous bar; count ambiguous bars.
- [ ] `SIM-003` Implement simulated preflight, intent state transitions, protective order handling, position/deal ledger and risk reservation conversions with shared domain rules. Explicitly label approval emulation in historical/paper modes.
- [ ] `SIM-004` Build failure-injection controls for timeout-before-call, timeout-after-possible-fill, crash windows, delayed/duplicate replies, external position, wrong account, missing stops and connectivity loss. Preserve state across process restarts in integration tests.
- [ ] `SIM-005` Implement paper runner driven by current market data and simulation broker; isolate paper funds and positions from MT5 demo state. Persist paper decisions and outcomes in a separate mode/account namespace.

### P7.3 — Experiment and analytics framework

- [ ] `BT-004` Implement bounded backtest run service/CLI and `/backtests` API. Track status, progress, failure, cancellation, dataset/strategy/policy versions, seed and output artifact. Separate workers/limits from entry and reconciliation processes.
- [ ] `BT-005` Define chronological train/tune, validation and untouched final holdout. Implement walk-forward windows and gap/purge where labels overlap; prevent holdout selection through tuning UI or repeated optimizer access.
- [ ] `BT-006` Implement metrics in PRD §12: net round-trip P&L, expectancy, R multiple, win rate, profit factor, drawdown, risk-adjusted returns, fill and rejection funnel, costs, exposure, slippage, sample size and ambiguity flags. Undefined metrics remain null with reason.
- [ ] `BT-007` Produce machine-readable JSON/CSV plus human-readable Markdown report, equity/drawdown series, trade ledger, decision evidence, assumptions and configuration manifest. Include code revision, dependency lock hash and run ID.
- [ ] `BT-008` Add stress runs for higher spreads/slippage/fees, gap losses, missing/late data, alternate plausible parameters and adverse regimes. Report sensitivity and failure cases, not only the best run.
- [ ] `BT-009` Run pre-registered baseline experiments; compare against no-trade and appropriate simple baseline where meaningful. Freeze candidate strategy parameters before final holdout. Record failed trials.
- [ ] `BT-010` Run forward paper evaluation with operational monitoring. Review actual available data, costs assumptions and agreement between simulation and broker quote behavior. Do not treat paper results as actual fills.
- [ ] `BT-011` Create `docs/research/promotion-<strategy>-<version>.md` with gate criteria, data limitations, evidence IDs and owner decision. If inconclusive/failed, keep strategy disabled for demo entry; research revisions use fresh holdout evidence.

### P7.4 — Verification

- [ ] `BT-T01` Replay causality regression: add future candles or future event revisions and assert prior decisions unchanged. Ensure current/higher-timeframe bars are not visible early.
- [ ] `BT-T02` Golden miniature simulation with known bid/ask, commission, entry/exit, stop/target and P&L. Validate partial fills, gap exits, ambiguous intrabar path and costs.
- [ ] `BT-T03` Replay same dataset/config/seed and compare ordered decisions, simulated trades and metrics. Report tolerances and manifest hashes.
- [ ] `BT-T04` Execute safety failure matrix against fake broker and persistence; crash windows preserve UNKNOWN, lock and reservations, never repeat a possible submission.
- [ ] `BT-T05` Verify metric edge cases: zero trades, only wins, zero volatility, breakeven, deposits, open positions, missing prices. Separate mode series and disclose limitations.

**Gate G7 / v0.7.0:** all applicable safety tests pass, deterministic replay and cost models reviewed, paper monitoring operational, and a strategy passes owner-approved pre-registered research gates. Proposed PRD gate uses positive net expectancy after modeled costs, agreed drawdown budget, adequate out-of-sample independent trade count (initial proposal 100 where available) and stress tests. These are engineering/research hypotheses, not guarantees. If data or research is insufficient, continue PAPER only; do not proceed to demo order submission.

## 11. Phase 8 — v0.8.0: MT5 demo execution and reconciliation

**Dependencies:** G7 passed for entry-capable demo mode; read-only adapter work may proceed earlier. **Goal:** one isolated demo execution authority, verified protection, no blind retries. **PRD:** FR-041–050, NFR-01/02/04/05, AT-08–16/18/26/27.

### P8.1 — Entry preflight and isolated executor

- [ ] `EXE-001` Extend the existing gateway owner with the gated MT5 write adapter; executor process coordinates authorized intent IDs over private gateway HTTP without a second bridge session. Restrict gateway secrets and execution-service scope; other clients receive read-only interfaces. Verify account is an explicitly allowlisted demo account via authoritative terminal metadata on every entry and reconnect.
- [ ] `EXE-002` Implement durable singleton/fenced ownership per account. Use explicit DB serialization and epoch/lease checks, with no automatic takeover of an unresolved submission. Redis is not authoritative. Design old-process termination/credential/network fencing for any ownership replacement; broker does not enforce DB epochs, so uncertain handoff must stay halted.
- [ ] `EXE-003` Implement intent claim, fresh preflight and atomic risk reservation. Recheck account, mode, control revision, approval hash, expiry, price/deviation, spread, calendar, risk ledger, position exposure, current spec and margin. Require supported symbol order/filling behavior and `order_check` result.
- [ ] `EXE-004` Build MT5 request using actual broker-supported execution/filling mode, valid price/volume, SL/TP, correlation magic/comment where supported. Do not rely on comments as guaranteed idempotency. Validate request against approved candidate and risk budget.
- [ ] `EXE-005` Commit SUBMITTING and append linked intent/gateway attempt evidence before the single gateway owner invokes `order_send`. Keep external call outside DB transaction. Recheck local control/ownership immediately before call and define pause semantics for in-flight calls: pause prevents new submissions, cannot retract an already transmitted request. Serialize control transition and executor admission to avoid a new send after confirmed pause.
- [ ] `EXE-006` Map broker retcodes and responses to ACKNOWLEDGED, PARTIALLY_FILLED, FILLED, REJECTED or UNKNOWN. Treat unrecognized response/transport timeout as uncertain. Do not mark accepted order as completed fill without evidence.
- [ ] `EXE-007` On timeout/crash/lost response, persist or recover UNKNOWN; hold reservation, halt new entries, alert and reconcile. Never automatically repeat a potentially transmitted request. Rejected/expired intent requires fresh eligible decision and approval before any later entry.

### P8.2 — Reconciliation and protective actions

- [ ] `REC-001` Implement idempotent import of broker orders, deals and positions, separate identities, timestamps and accounting mode. Use durable cursor with overlap and dedupe; verify exact linkage to intent using returned IDs and corroborated metadata.
- [ ] `REC-002` Implement startup/reconnect full reconciliation before READY; scan SUBMITTING, ACKNOWLEDGED, PARTIALLY_FILLED, UNKNOWN and open positions. Unknown attribution triggers incident and halt; no guessed outcome or automatic duplicate.
- [ ] `REC-003` Reconcile partial and multiple deals, residual cancellation and actual filled volume. Release unused reservation only after definitive result; convert filled risk into open-position exposure. Rebuild realized results from deals including costs.
- [ ] `REC-004` Verify broker position has intended protective SL/TP after fill and periodically. Detect unprotected position and unexpected exposure; pause entry, send urgent alert, apply only documented, authorized remediation. Never claim a close or stop exists until confirmed.
- [ ] `REC-005` Implement managed-position close and residual cancel request state machines, role/expected-version validation, preflight and reconciliation. Ambiguous close/cancel also requires reconciliation before another attempt. Do not auto-close external/manual positions.
- [ ] `REC-006` Add read endpoints for intents/orders/deals/positions, incidents, close/cancel requests and incident resolution; log operator and correlation IDs. Resolve incident does not auto-resume trading.

### P8.3 — Safety and demo smoke verification

- [ ] `EXE-T01` Mocked adapter contract tests for all supported response classes, fill policy, tick/volume validation, failed order_check, missing metadata and mismatched account. Verify no broker calls on veto paths.
- [ ] `EXE-T02` Concurrent executor, stale lease, duplicate task, crash before/after submit, lost response, DB outage, Redis loss and restart tests. Count actual fake broker invocations; assert no duplicate after possible send.
- [ ] `REC-T01` Test partial fill, residual canceled, order vs deal vs position IDs, external/manual position, netting/hedging supported mode, duplicate history import, unprotected position and changed account.
- [ ] `EXE-T03` Test pause and policy change before/after admission; in-flight requests stay tracked. Protective actions/reconciliation continue with entries blocked. Verify alert path before demo submission.
- [ ] `EXE-T04` Run read-only dry-run and preflight against allowlisted demo account. Record observed symbol constraints and sanitized requests. If broker minimum exceeds budget, reject; do not increase risk just to obtain a test fill.
- [ ] `EXE-T05` With explicit owner authorization, and only if G7 and account/risk checks pass, submit one eligible manually approved demo entry, verify broker result, protective stops, positions/deals, reconciliation and operator-managed exit. Record evidence without secrets. If no eligible candidate exists, do not manufacture one; gate remains pending or release stays paper-only.

**Gate G8 / v0.8.0:** preflight, durable reservation, demo identity checks, ambiguity handling and reconciliation tests pass; operations/alerts functional; manual authorized demo flow verified when an eligible setup exists. Demo auto remains OFF. If environment or strategy blocks the smoke test, publish a conditional/paper-only release with the exact missing evidence.

## 12. Phase 9 — v0.9.0: Dashboard, notifications and operations

**Dependencies:** read views can begin after G5; controls after G6; full demo operations require G8. **Goal:** usable operator workflow, monitoring and forward observation. **PRD:** FR-060–067, NFR-03/06/09/10/11/12.

### P9.1 — React dashboard

- [ ] `UI-001` Create or integrate React/TypeScript application (separate `foxbot-dashboard` repository only if desired). Generate/validate API client from OpenAPI; configure auth and safe environment-based base URL. No broker credentials in frontend.
- [ ] `UI-002` Build overview: mode, account class, entry control state, market/calendar readiness, connection, last decision, equity, drawdown and risk limits. Clearly differentiate BACKTEST/PAPER/DEMO values and unknown data.
- [ ] `UI-003` Build instrument/chart page with M15/H1/H4 views, indicator and regime evidence, confirmed swing annotations and UTC/local display. Do not imply forming candles were used in decisions.
- [ ] `UI-004` Build evaluation history and detailed seven-agent timeline; show rejected/skipped/error states, evidence and reason codes. Include search, time/mode/reason filters and pagination.
- [ ] `UI-005` Build candidate review: exact price reference, side, SL/TP, size, modeled risk/costs, score if available, expiry, account and policy revision. Require explicit approval and confirmation of immutable candidate hash; display expired/conflicting response without retrying approval as new trade.
- [ ] `UI-006` Build intent/order/deal/position views, fill and protection status, unresolved incidents, managed close/cancel confirmation and reconciliation progress. Never render unknown as success.
- [ ] `UI-007` Build risk/policy management and pause/halt/resume controls with actor/reason, version, reauthentication where required and disabled-state explanation. No UI bypass of server rules.
- [ ] `UI-008` Build research run/analytics views, separate mode series, assumptions, sample sizes, no-trade/null metrics and artifact export. Provide drawdown/equity charts and rejection breakdown.
- [ ] `UI-009` Add responsive layout, keyboard focus, readable status labels beyond color, loading/errors, no fabricated data, session expiry and unauthorized route handling. Add frontend type/lint/unit and end-to-end tests with mock API.

### P9.2 — Telegram, observability and deployment

- [ ] `OPS-001` Implement outbox worker and Telegram notification adapter. Templates for approval candidate, fill, rejection summary, news lock, connection/reconciliation incident, halt and missing protection. Sanitize account details; messages link to authenticated dashboard for actions. Deduplicate and rate-limit.
- [ ] `OPS-002` Add structured logs and metrics across services; health/readiness endpoints and private metrics ingress. Critical alerts: unknown submission, unprotected position, wrong account, stale feed/calendar, DB failure, persistent queue lag and backup failure.
- [ ] `OPS-003` Create Docker images and Compose profiles for dev, paper and demo. Services: mt5-gateway (singleton), engine API, scheduler (singleton), safe worker(s), notification worker, PostgreSQL, Redis, private broker bridge, execution coordinator (demo profile only), optional monitoring/dashboard. Health checks, bounded resource limits, named volumes, private networks and secret mounts. Default profile cannot write broker orders.
- [ ] `OPS-004` Document local vs remote DB placement, backup policy, encrypted backups and restore drills. If Neon used, test connectivity, TLS, migrations and failure behavior; never fall back to ephemeral risk state when network lost.
- [ ] `OPS-005` Add production-like CI image build/publish with immutable tags/digests, SBOM/scanning if available, deployment approvals and migration job. Use protected environment secrets and least-privilege registry/runner access.
- [ ] `OPS-006` Implement `docs/runbooks/` for start, pause, recovery, unknown order, missing stop, wrong account, calendar outage, restart, backup/restore and rollback. Validate each through safe simulator or demo drills.
- [ ] `OPS-007` Implement bounded retention, disk usage checks, log rotation, dataset backups and evidence access controls. Ensure audit/intent tables are not silently pruned by a market data cleanup job.
- [ ] `OPS-008` Observe approved paper/manual demo workflow over pre-agreed active-market window. Record decision/fill/rejection metrics, outages, slippage, costs, discrepancies and incidents. Proposed 30 active-market-day observation is a research gate candidate, not an obligation to trade.

### P9.3 — Verification

- [ ] `UI-T01` End-to-end tests: view rejected setup, approve eligible candidate, stale hash/expired candidate, pause, unauthorized mutation, unknown intent and incident view. API remains ultimate authority.
- [ ] `OPS-T01` Notification duplicate/delivery-failure tests: no trading state changes, bounded retries/dead-letter handling.
- [ ] `OPS-T02` Restart all services and interrupt broker/Redis/DB; verify control persistence, safe readiness, reconciliation and alerting. Measure proposed latency and recovery SLOs.
- [ ] `OPS-T03` Restore DB/manifest backup into isolated environment, reconcile from broker read-only evidence and require explicit resume. Verify rollback images against schema compatibility.
- [ ] `OPS-T04` Security review: network exposure, authentication/authorization, TLS, secrets, prompt input/output, dependency scanning and access logs. No public raw MT5/VNC/Redis/DB ports.

**Gate G9 / v0.9.0:** dashboard supports the operational workflow, essential alerts verified, recovery/runbooks exercised, forward observation documented. If strategy evidence or broker smoke test remains blocked, show PAPER-only clearly. No automatic live or demo-auto activation.

## 13. Phase 10 — v1.0.0: Release validation

**Dependencies:** applicable gates G0–G9. **Goal:** documented, reproducible, validated demo-capable release. **PRD:** all P0/P1 applicable items, NFRs, AT-01–27.

- [ ] `REL-001` Trace every FR/NFR to implemented task, test IDs, code revision and evidence in `docs/verification/requirements-matrix.md`. Explicitly record deferred P1/P2 items and blocked acceptance tests.
- [ ] `REL-002` Run full safety, integration, replay, API, migration, frontend and security suites against frozen release candidate. Confirm all P0 tests pass and no high-severity open defects.
- [ ] `REL-003` Review exact configuration, demo account verification, broker symbol/contract/cost assumptions, research promotion evidence, risk thresholds, operator authority and secret separation.
- [ ] `REL-004` Review backup/restore, rollback, incident drill, durable leases/reservations and manual emergency workflow. Confirm entry control is OFF by default after clean install or restore.
- [ ] `REL-005` Document forward observation results and limitations. Any strategy with inconclusive evidence stays disabled; if demo capability is not actually verified, label the artifact paper-only rather than validated demo release.
- [ ] `REL-006` If owner requests DEMO_AUTO, review separate authorization and evidence, enable only in protected demo deployment after validation. Keep manual approval default. No LIVE mode or real account support.
- [ ] `REL-007` Generate release notes, API specification, example policy, dependency lock/hash, image digest, migration revision, test evidence and operator guide. Tag annotated `v1.0.0` only when applicable acceptance gates pass; otherwise use a prerelease or paper-only release label.
- [ ] `REL-008` Complete a post-release review: incident owners, support/monitoring, known limitations, research backlog and criteria to revisit any deferred feature. Future live support requires a new PRD, independent risk/security/legal assessment and explicit owner approval.

**Gate G10:** release sign-off by owner; actual capability and evidence match release claims. No strategy profit or live-trading guarantee. Default execution remains disabled until an authorized configuration is applied.

## 14. Repository layout and implementation contracts

The layout is proposed for the new foxbot-engine repository. Inspect greenfield baseline; reuse only reviewed legacy adapter code without modifying the old project.

```text
foxbot-engine/
├── AGENTS.md
├── PRD.md
├── PLAN.md
├── PROJECT_CONTEXT.md
├── README.md
├── CHANGELOG.md
├── pyproject.toml
├── uv.lock
├── .python-version
├── .env.example
├── .gitignore
├── .dockerignore
├── Dockerfile
├── compose.yaml
├── alembic.ini
├── configs/
│   ├── paper.example.yaml
│   └── demo.example.yaml
├── migrations/
│   ├── env.py
│   └── versions/
├── src/foxbot/
│   ├── main.py
│   ├── gateway/
│   │   ├── main.py
│   │   ├── settings.py
│   │   ├── schemas.py
│   │   ├── routers.py
│   │   ├── services.py
│   │   ├── transport.py
│   │   ├── owner.py
│   │   ├── lifecycle.py
│   │   ├── commands.py
│   │   ├── auth.py
│   │   └── metrics.py
│   ├── config/
│   │   ├── settings.py
│   │   ├── policy.py
│   │   └── revisions.py
│   ├── domain/
│   │   ├── enums.py
│   │   ├── types.py
│   │   ├── market.py
│   │   ├── trading.py
│   │   ├── errors.py
│   │   └── ports.py
│   ├── application/
│   │   ├── evaluate.py
│   │   ├── approve.py
│   │   ├── controls.py
│   │   ├── reconcile.py
│   │   └── research.py
│   ├── market/
│   │   ├── candles.py
│   │   ├── validation.py
│   │   ├── sessions.py
│   │   ├── ingestion.py
│   │   └── snapshots.py
│   ├── quant/
│   │   ├── indicators.py
│   │   ├── statistics.py
│   │   ├── structure.py
│   │   ├── regimes.py
│   │   └── scoring.py
│   ├── strategies/
│   │   ├── base.py
│   │   ├── registry.py
│   │   ├── trend_pullback.py
│   │   ├── breakout.py
│   │   └── mean_reversion.py
│   ├── agents/
│   │   ├── base.py
│   │   ├── clock.py
│   │   ├── feed.py
│   │   ├── structure.py
│   │   ├── setup.py
│   │   ├── risk.py
│   │   ├── memory.py
│   │   ├── reviewer.py
│   │   └── pipeline.py
│   ├── intelligence/
│   │   ├── calendar.py
│   │   ├── locks.py
│   │   ├── sources/
│   │   ├── news.py
│   │   ├── llm.py
│   │   └── schemas.py
│   ├── risk/
│   │   ├── sizing.py
│   │   ├── stops.py
│   │   ├── margin.py
│   │   ├── ledger.py
│   │   ├── exposure.py
│   │   └── reservations.py
│   ├── execution/
│   │   ├── ports.py
│   │   ├── gateway_client.py
│   │   ├── gateway_command_client.py
│   │   ├── simulator.py
│   │   ├── intents.py
│   │   ├── preflight.py
│   │   ├── ownership.py
│   │   ├── daemon.py
│   │   ├── reconciliation.py
│   │   └── protection.py
│   ├── research/
│   │   ├── datasets.py
│   │   ├── replay.py
│   │   ├── backtest.py
│   │   ├── metrics.py
│   │   ├── walk_forward.py
│   │   └── reporting.py
│   ├── persistence/
│   │   ├── db.py
│   │   ├── models/
│   │   ├── repositories/
│   │   └── uow.py
│   ├── api/
│   │   ├── auth.py
│   │   ├── dependencies.py
│   │   ├── errors.py
│   │   ├── schemas/
│   │   └── routers/
│   ├── workers/
│   │   ├── celery_app.py
│   │   ├── schedules.py
│   │   ├── ingestion.py
│   │   ├── evaluation.py
│   │   ├── research.py
│   │   └── outbox.py
│   ├── notifications/
│   │   ├── telegram.py
│   │   └── templates.py
│   └── observability/
│       ├── health.py
│       ├── logging.py
│       └── metrics.py
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── contract/
│   ├── safety/
│   ├── replay/
│   ├── demo/                 # explicitly opted in only
│   └── fixtures/             # sanitized deterministic datasets
├── scripts/
│   ├── backup.sh
│   ├── restore.sh
│   ├── smoke.sh
│   └── verify_release.sh
├── docs/
│   ├── discovery.md
│   ├── adr/
│   ├── architecture/
│   ├── api/
│   ├── research/
│   ├── runbooks/
│   └── verification/
└── .github/workflows/
    ├── ci.yml
    ├── build.yml
    └── deploy.yml
```

### 14.1 Core domain interfaces (design sketches)

These are proposed contracts for implementation, not complete runnable code. Domain value types must be defined and validated first. Keep external IO behind ports.

```python
from datetime import datetime
from decimal import Decimal
from typing import Protocol


class Clock(Protocol):
    def now(self) -> datetime: ...


class BrokerReader(Protocol):
    async def account(self) -> AccountSnapshot: ...
    async def instrument(self, symbol: str) -> InstrumentSpec: ...
    async def quote(self, symbol: str) -> Quote: ...
    async def closed_candles(
        self, symbol: str, timeframe: Timeframe, limit: int
    ) -> tuple[Candle, ...]: ...
    async def positions(self) -> tuple[PositionSnapshot, ...]: ...
    async def estimate_profit(
        self, side: Side, symbol: str, volume: Decimal,
        entry: Decimal, exit_price: Decimal,
    ) -> Decimal: ...
    async def estimate_margin(
        self, side: Side, symbol: str, volume: Decimal, price: Decimal,
    ) -> Decimal: ...


class BrokerExecutor(Protocol):
    async def precheck(self, request: OrderRequest) -> CheckResult: ...
    async def submit_once(self, request: OrderRequest) -> SubmissionResult: ...
    async def reconcile(self, reference: ReconciliationQuery) -> BrokerEvidence: ...


class Strategy(Protocol):
    key: str
    version: str
    def evaluate(
        self, snapshot: FeatureSnapshot, params: StrategyParams,
    ) -> StrategyResult: ...


class Agent(Protocol):
    name: str
    version: str
    async def evaluate(self, context: EvaluationContext) -> AgentResult: ...
```

The executor protocol is not dependency-injected into strategies, agents, API routers or general Celery workers. `submit_once` expresses application intent; it is not a guarantee of broker-provided idempotency. The execution daemon must own durable reservation/admission state and ambiguity handling. Only the gateway owner lane may wrap blocking MT5 calls; executor uses typed HTTP commands and never opens another session. A timeout of the calling Python coroutine does not prove a native/bridge call was canceled. Treat a timed-out possible submission as UNKNOWN.

### 14.2 Evaluation pipeline logic

```text
load or create evaluation by unique key
if evaluation already terminal: return recorded decision
build immutable snapshot and deadline
for agent in fixed ordered registry:
    if deadline elapsed or previous result not PASS:
        record skipped/expired outcome; do not run remaining work
        finalize rejection/error/expiry and audit
        return
    evaluate with bounded timeout
    validate result schema, version and permitted patch
    persist evidence and transition
    on REJECT or ERROR: record downstream skipped; finalize; return
assert exactly seven PASS results and valid candidate
commit APPROVED decision + immutable candidate + expiry
publish notification event through transactional outbox
return candidate for approval gate (not direct order submission)
```

Atomicity and recovery: use DB uniqueness and versioned transitions, make agent computations replayable from frozen snapshot, and do not send broker orders as a side effect of evaluation. If recovery cannot safely reconstruct an evaluation, mark it ERROR/EXPIRED. Never synthesize missing evidence.

### 14.3 Execution admission and reconciliation logic

```text
claim authorized unexpired intent with account executor authority
verify demo account identity, mode and control state
refresh quote, account, calendar, exposure and symbol properties
recalculate approved risk and validate exact candidate hash/tolerance
perform broker precheck; reject if not valid
in short DB transaction: acquire account lock, reserve risk, record request
commit SUBMITTING + durable attempt before external write
admit call under serialized control/ownership boundary
send authorized command once through the existing single-owner gateway; only gateway calls native broker
if response definitive: persist outcome and reconcile deals/positions
if response uncertain or process failure possible: UNKNOWN + HALT
retain reservation until reconciliation confirms final outcome
verify SL/TP on filled position; alert and pause if missing
publish audit/outbox; allow new entries only if all gates healthy
```

A crash after SUBMITTING but before the broker call may cause a conservative false UNKNOWN; accept this safe outcome rather than resending blindly. A crash after the broker accepts but before local persistence is indistinguishable without reconciliation. Operator review must use confirmed broker evidence; a lack of a record in one query is not proof of no execution.

## 15. Database migration sequence

Use Alembic revisions with explicit ordering, meaningful messages and PostgreSQL-tested constraints. Each migration must document rollback compatibility and data backfill. The following labels are planned logical groups, not actual revision hashes.

| Group | Tables / changes | Phase | Critical verification |
|---|---|---|---|
| M01 | users, roles, user_roles, broker_accounts, instruments, source_health | 1 | Identity/alias uniqueness, secrets absent |
| M01-GW | gateway_owners, gateway_commands, gateway_attempts (after M01; nullable intent ref for admin/fake only; actual intent FK added in M06) | 1/G1A | Owner uniqueness, bounded command state, idempotency and restart safety |
| M02 | candles, candle_revisions, account_snapshots, dataset_manifests | 1 | UTC, OHLC, composite uniqueness, correction audit |
| M03 | calendar_events, news_items, news_analyses | 4 | Source revision/known-at history, expiry |
| M04 | strategy_versions, policy_revisions, evaluation_runs, market_snapshots, agent_results, trade_candidates | 3–5 | Unique evaluation/agent/candidate, immutable versions |
| M05 | audit_events, idempotency_keys, control_states, approvals | 5–6 | Actor/identity, control version, single-use approval |
| M06 | execution_intents, execution_attempts, risk_reservations, risk_periods, outbox_events; gateway command intent FK and mutation linkage constraints | 6 | Unique intent/attempt, account locks, reservation durability |
| M07 | broker_orders, broker_deals, positions, reconciliation_runs, incidents, executor_leases | 6–8 | Broker ticket scope, exposure, reconciliation and fencing |
| M08 | backtest_runs, backtest_metrics, artifacts metadata | 7 | Dataset/version provenance, mode isolation |
| M09 | operational indexes, retention policies and safe schema changes | 9–10 | Query performance, retention, restore drills |

Where Phase 6 risk ledger or Phase 7 simulator requires M07 entities, create the needed tables before their first use rather than delaying them until Phase 8. M03/M04 ordering can be adjusted based on parallel branches; migration graph must remain consistent. Never leave placeholder permissive defaults in safety tables. Existing broker/trade records require reviewed migration mapping if the repository already contains them.

Migration workflow: generate revision; inspect SQL; test upgrade on clean and prior DB; test constraints and representative data; verify data backfill; document whether downgrade is safe. For incompatible schema changes, pause entries, take and verify backup, run migration, validate and reconcile before explicit resume. Rolling back app images alone may not undo schema changes; restoring a backup may omit subsequent broker activity, so reconciliation and operator review are mandatory.

## 16. Background scheduling and concurrency

| Job/process | Proposed cadence / trigger | Retry and safety behavior |
|---|---|---|
| Quote/account health | Configurable short interval, e.g. 2–5 s initially; measure host | Bounded read retry; stale state veto |
| Candle ingestion | After expected M15/H1/H4 close plus measured availability delay; periodic catch-up | Idempotent by candle key; validate closed state |
| Evaluation | One valid closed entry candle / configuration / account | Durable unique key; no duplicate evaluation or entry |
| Calendar refresh | E.g. every 15 min plus source-specific reschedule poll | Bounded retries; expired coverage blocks entries |
| Optional news analysis | New evidence or expired analysis | Bounded LLM calls and cost; no execution authority |
| Reconciliation | Startup/reconnect, after each broker action, periodic while open/unresolved | Read retries; halt on uncertainty; no blind broker write retries |
| Risk period update | UTC day/week boundaries plus account/deal changes | Durable period identity; restart-safe |
| Execution daemon | Authorized intent event plus periodic durable scan | Single account authority; no automatic retry after possible submission |
| Outbox delivery | Poll pending due rows | Bounded retries/dedupe; dead-letter alert |
| Backtest worker | Explicit research request | Resource-limited independent queue; reproducible run key |
| Backup/retention | Owner-approved schedule and tested recovery targets | Separate safe job; never delete active intent/risk records |

Intervals are engineering starting points to calibrate, not broker guarantees. Use one periodic scheduler instance, but do not assume scheduler uniqueness prevents all duplicates. DB uniqueness and idempotent work handlers are mandatory. Queue payloads carry identifiers rather than secrets or large mutable snapshots. Redis is not the risk ledger, approval ledger or broker submission authority. Reconciliation and protective actions must not be starved by expensive backtests or LLM calls.

Gateway runtime constraints: one active terminal owner, one ASGI worker and one native operation in flight. The API accepts concurrent HTTP requests; the owner serializes them. Do not configure `--workers 4`, reload, autoscale or Celery MT5 tasks against a real terminal. No connection per request. When hung, block/recover only after fencing the old owner. Use bounded queues and timeouts; async cancellation is not a native abort. Multiple engine workers may use HTTP client, but no extra MT5 SDK session.

## 17. API development sequence and contract tests

| Phase | Route groups from PRD §8 | Verification |
|---|---|---|
| 1 (G1A first) | Gateway `/api/v1/mt5/*`, process health, typed reads, admin reconnect, simulator command status | GW-T01–10 and OpenAPI; native writes disabled |
| 1 (G1 after G1A) | Health/status, accounts, instruments, candles, auth | OpenAPI, authorization, range/cursor validation, secret redaction |
| 2 | Market features | Readiness, feature versions, timestamp causality |
| 3–4 | Strategies, calendar | Immutable revision, calendar locks/coverage |
| 5 | Evaluations, candidates | Ordered agent evidence, idempotent evaluation identity |
| 6 | Approvals, policies, controls, risk, intents | Actor/hash/expiry, state conflicts, no bypass |
| 7 | Backtests, artifacts, analytics | Bounded jobs, mode separation, provenance |
| 8 | Positions, orders, deals, close/cancel, incidents | Ownership checks, async status, ambiguity handling |
| 9–10 | Audit, full operator views, finalized contracts | Auth scope matrix, schema regression, documented error codes |

Contract tests must include 401/403, 409 conflicts, 422 invalid payload, 503 readiness/degraded behavior, pagination, decimal serialization, UTC timestamp parsing and `Idempotency-Key` replays with same/different request body. Generated OpenAPI and example request/response payloads must agree with code. Mutating API endpoints write durable commands only; execution occurs in the isolated authorized daemon. Readiness endpoints do not imply trade permission.

## 18. Test strategy and requirement traceability

### 18.1 Test layers

| Layer | Scope |
|---|---|
| Unit | Pure indicator math, strategies, time/session logic, sizing, state transitions and policies |
| Property / boundary | Volume/price grids, budget invariants, causality, UTC rollovers, invalid inputs |
| Integration | Real PostgreSQL/Redis in isolated CI, migrations, constraints, transactions, locks, outbox and worker redelivery |
| Contract | Fake and real read-only MT5 adapter behavior, strict LLM schema, API clients and broker response translation |
| Safety/failure injection | Kill process at each durable/external call boundary, ambiguous response, stale lease, wrong account, pause/halt and recovery |
| Replay | Deterministic historical snapshots, realistic modeled execution, metrics, no future information |
| UI end-to-end | Human review, approval/decline, control state, expired candidate, incidents and auth |
| Demo smoke | Explicitly protected owner-authorized environment only; preflight, eligible order and confirmed reconciliation where permitted |

Suggested initial quality target: at least 85% branch coverage on deterministic risk, orchestration, execution state machine and safety modules, with every critical branch explicitly tested. Coverage is a guide, not proof of safety. Integration and failure tests cannot be replaced by a global coverage number.

### 18.2 Acceptance scenario mapping

| PRD test | Implementation verification | Release gate |
|---|---|---|
| AT-01/02 | MKT-T01/02, QNT-T02 | G1/G2 |
| AT-03/04 | NEWS-T01, AI-T01/02 | G4 |
| AT-05 | AGT-T01/02 | G5 |
| AT-06/07 | RSK-T01/02/03 | G6 |
| AT-08/09/10 | AGT-T03, CTL-T01/02, EXE-T02 | G6/G8 |
| AT-11 | EXE-T01 | G8 |
| AT-12/13 | BT-T04, EXE-T02 | G7/G8 |
| AT-14 | REC-T01, BT-T02 | G7/G8 |
| AT-15/16 | EXE-T01/03, REC-T01 | G8 |
| AT-17 | QNT-T02, BT-T01/02 | G7 |
| AT-18/19 | CTL-T03, EXE-T02, OPS-T01 | G8/G9 |
| AT-20/21/22 | CTL-T01/03, RSK-T03, UI-T01 | G6/G9 |
| AT-23 | OPS-T03 | G9 |
| AT-24/25 | BT-T03, BT-011, REL-005 | G7/G10 |
| AT-26/27 | REC-T01, EXE-T02 | G8 |

### 18.3 Requirement coverage by task group

| PRD requirement IDs | Implementation groups |
|---|---|
| GW-FR-001–015 / GW-AT-01–12 | DISC-013–014, GW-001–015, GW-T01–10, EXE/REC (actual mutation gate) |
| FR-001–007 | DISC, FND, GW, MKT |
| FR-008–012 | QNT |
| FR-013–018 | STR |
| FR-019–026 | AGT, RSK, CTL |
| FR-027–032 | NEWS, AI |
| FR-033–040 | RSK, CTL, REC |
| FR-041–050 | CTL, SIM, EXE, REC |
| FR-051–059 | BT, SIM |
| FR-060–067 | FND, AGT, CTL, UI, OPS |
| NFR-01/02/04 | CTL, SIM, EXE, REC, safety suites |
| NFR-03/06/09/10 | QNT, OPS, release verification |
| NFR-05/07/08/11/12 | FND, BT, AI, UI, OPS, security review |

At release, replace this group mapping with one row per requirement and concrete test result/link. Do not use the proposed mapping as evidence that any requirement is already implemented.

## 19. Configuration, deployment and secrets

### 19.1 Environment variables to define

| Variable | Purpose | Handling |
|---|---|---|
| `FOXBOT_ENV` | dev/test/paper/demo deployment environment | Validate allowed values; not permission by itself |
| `FOXBOT_POLICY_PATH` | Versioned YAML policy | Safe paper default; revision activation through explicit command |
| `DATABASE_URL` | PostgreSQL connection | Secret; TLS for remote DB |
| `REDIS_URL` | Queue/cache | Private network and auth as applicable |
| `MT5_GATEWAY_URL` | Engine-to-gateway HTTP base URL | Private service DNS; never direct RPyC address |
| `MT5_GATEWAY_TOKEN` | Scoped service credential, or chosen auth equivalent | Secret injection; no broker password outside gateway |
| `MT5_GATEWAY_TRANSPORT` | fake / verified mt5 transport | Fake default; real read explicit |
| `MT5_GATEWAY_QUEUE_CAPACITY`, `MT5_GATEWAY_DEADLINE_MS` | Bounded queue and deadlines | Positive typed settings, calibrated in testing |
| `MT5_HOST`, `MT5_PORT` | Bridge endpoint if used | Gateway-only private network and environment |
| `MT5_ACCOUNT`, `MT5_SERVER` | Demo account identity | Sensitive config; compare to allowlist |
| `MT5_PASSWORD` | Terminal credential if required | Secret mount/manager; gateway process only |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` | Notifications | Secret; never logged |
| `LLM_PROVIDER`, `LLM_MODEL` | Optional intelligence provider | Pin/review model behavior; disabled/advisory default |
| `LLM_API_KEY` | Optional API token | Secret; never available to execution or frontend |
| `AUTH_ISSUER`, `AUTH_AUDIENCE`, `AUTH_*` | Selected auth mechanism | Validate actual provider contract; keys secret |
| `LOG_LEVEL` | Structured logging level | Avoid debug logging of sensitive payloads |

Names are proposed contracts; do not duplicate or overwrite established settings without migration notes. `.env.example` contains placeholders only, no usable secrets. Never rely on a boolean environment variable alone to establish that an MT5 account is demo. Verify account metadata and durable authorization at runtime.

### 19.2 Planned developer workflow

```bash
# After the repository has been scaffolded and dependencies locked:
cp .env.example .env
uv sync --locked --group dev
# Configure local secrets and PAPER mode; keep execution disabled.
docker compose up -d postgres redis
uv run alembic upgrade head
uv run uvicorn foxbot.gateway.main:app --host 127.0.0.1 --port 8001 --workers 1
# After G1A, in a separate shell with the private gateway URL configured:
# uv run uvicorn foxbot.main:app --host 127.0.0.1 --port 8000
```

Compose service names and module entry points above are planned deliverables. The app must be implemented with those names or documentation updated to actual names. Add explicit CLI commands with `--help` and safe defaults for read-only connectivity checks, dataset import/export, historical replay, paper run, status and reconciliation preview. There should be no unrestricted `send-order` CLI. Any actual demo submission must use durable approval, preflight and the executor pipeline.

### 19.3 Deployment checklist

- [ ] Verify image digest, code and policy revision; review migrations and known issues.
- [ ] Pause new entries before changes; keep broker protection/reconciliation available or arrange an explicit maintenance procedure.
- [ ] Verify backup, available disk, DB/queue health, secrets permissions, clock sync and private network.
- [ ] Run migration once through authorized job; fail on error. Do not start multiple incompatible application versions against unsafe schema.
- [ ] Start read/evaluation services in disabled or paused entry state; run health and reconciliation.
- [ ] Confirm intended account class/identity, no unresolved intents, protective levels and active policy. Resume only through authorized control operation after review.
- [ ] Monitor health, error/rejection metrics, outbox and risk/exposure; rollback only with schema compatibility and verified reconciliation.

### 19.4 Operational runbook: uncertain submission

1. Persist/confirm HALTED and block new entries for the account.
2. Keep the intent UNKNOWN and reservation active; capture correlation ID, approved request hash, timestamps and sanitized transport evidence.
3. Query broker orders, deals and positions, including overlapping history windows; verify account identity and reconcile exact external identifiers and corroborated metadata.
4. If a fill is confirmed, record actual quantity, P&L/risk and protection state; remediate missing protection only via authorized workflow. If rejection/no execution is definitively established, record evidence and release reservation according to policy.
5. If outcome remains uncertain, maintain halt and escalate to owner/broker support. Do not repeat the order just because one history query is empty.
6. After resolved incident, validate positions, risk ledger, controls and execution ownership; require explicit resume. A fresh entry needs a fresh evaluation and approval.

### 19.5 Operational runbook: restore and rollback

Restore only to an isolated environment first; disable entry and broker writes. Verify checksum, migration revision, data integrity and intent/risk state. Reconcile read-only against current broker state, since fills or protective exits may have occurred after backup. Review any missing local attempt/audit evidence. Do not reset UNKNOWN to unsubmitted or auto-enable execution. Document effective RPO/RTO and owner sign-off before moving to READY.

### 19.6 Gateway-specific runbook

1. Start fake profile, verify liveness/readiness, auth and concurrent reads. Ensure execution disabled.
2. For authorized real-read verification, stop legacy scripts/direct clients and confirm terminal process, pinned dependency pair, configured demo identity and private routing. Start exactly one gateway owner; verify account class and generation. Do not send any trades.
3. If disconnected, readiness false; stop admitting new operations and return bounded typed errors. Reconnect only through the owner lane after any in-flight operation completes. If stuck, terminate/fence old owner and verify absence of bridge access before replacement. Never launch a second session to "fix" the first.
4. For unknown write (Phase 8 only), retain command/intent/attempt/reservation, halt entries, reconcile orders/deals/positions, notify operator. No HTTP retry or duplicate send. Only explicit authorized resume after reconciled health.
5. Before upgrading, pause entries, drain reads, resolve unknown commands, stop sole gateway owner, back up DB, deploy pinned image, start one owner, verify identity/generation and reconcile. Rolling back does not undo broker actions.

## 20. GitHub issue, PR and versioning conventions

Use one repository initially and semantic version tags aligned with milestones. `v0.x.0` is a milestone capability release; `v0.x.y` can contain compatible bug fixes. A version tag does not authorize demo or live trading. Keep migrations and deployment compatibility in release notes.

Suggested issue labels: `phase:01` through `phase:10`, `priority:P0`, `priority:P1`, `area:market`, `area:quant`, `area:agents`, `area:risk`, `area:execution`, `area:research`, `area:security`, `area:ops`, `blocked`, `needs-evidence`. Issue title example: `RSK-002: Implement broker-aware risk sizing with downward volume rounding`.

```text
Branch: feat/rsk-002-position-sizing
Commit: feat(risk): implement broker-aware downward-rounded sizing (RSK-002)
PR: RSK-002 — position sizing and risk evidence
```

PR checklist:

- [ ] Requirements and task IDs linked; changes scoped.
- [ ] Tests cover positive and negative paths, including monetary/time/concurrency boundaries where relevant.
- [ ] No credential or private account data in diff, fixtures or logs.
- [ ] Relevant lint/type/test and migration checks pass; evidence included.
- [ ] New defaults are safe and no existing hard veto is loosened silently.
- [ ] Docs/config/API and decision log updated if behavior changed.
- [ ] Demo write tests excluded from ordinary CI; protected environment approval if applicable.

Suggested release artifacts: tag, immutable container digest, changelog, policy version, Alembic head, OpenAPI file, test evidence, research limitations and runbook link. Use protected branches and explicit review for risk/execution changes. Avoid pushing secrets or using a self-hosted runner with unrestricted broker credentials for untrusted PRs.

## 21. Initial work order for the next development session

| Order | Task IDs | Concrete result |
|---|---|---|
| 1 | DISC-001–004, DISC-013 | Greenfield inventory, optional legacy references, skills discovery; no code assumption |
| 2 | DISC-005–012, DISC-014 | Broker read-only compatibility or explicit blocker; gateway ADR and G0 |
| 3 | FND-001–005 (gateway subset), GW-001–004 | Fake app with single serialized owner and lifecycle |
| 4 | GW-005–008, GW-010 | Authenticated read/calculation/control endpoints |
| 5 | FND-006–008 (gateway subset), GW-009, GW-011 | Durable commands and simulated mutation contract; no real writes |
| 6 | GW-012–015, GW-T01–10 | Client, private deployment, metrics, tests and G1A |
| 7 | Remaining FND/MKT-001–009, MKT-T01–05 | Engine foundation and data ingestion exclusively over gateway |
| 8 | G1 | v0.1.0 foundation sign-off; then quant engine |

Use the skill routing in AGENTS.md for each work group. For a clean repo first commit the documents only if explicitly asked. No need to initialize the old FoxBot or migrate Telegram into this first release.

**Codex kickoff prompt (copy as-is):**

```text
Implement foxbot-engine as a new greenfield repository. Read AGENTS.md,
PROJECT_CONTEXT.md, PRD.md and PLAN.md completely. Discover applicable
installed skills and read their SKILL.md; use the routing matrix in AGENTS.md.
Start with Phase 0 and DISC-013/014. Inspect the actual repo and environment;
record verified facts and missing tools in docs/discovery.md. Use legacy
FoxBot only as optional reference. Then implement Phase 1.G, the MT5 Gateway
API, fake transport first, one upstream session and one serialized owner.
Use API, schema, service and test skills for implementation and Alembic for
migrations; use Prowl for code discovery, impact, review and durable knowledge
when available. Adapt Dawamis-specific conventions to FoxBot. Do not execute
raw MT5 calls anywhere outside the gateway. No real broker writes or public
RPC. Run applicable tests, Ruff and Pyright and record actual evidence. Update
PLAN.md and PROJECT_CONTEXT.md after verified work. Stop at G1A and report the
first runnable gateway, tests, limitations and next eligible tasks. Do not
start quant or agent implementation, commit, push, deploy or activate trading
without the applicable gate and authorization.
```

The prompt is a workflow guide, not a guarantee of tool availability or successful execution. Skills do not grant permissions or bypass project safety rules.

## 22. Deferred backlog (after validated v1.0.0)

Do not implement these until core controls and research validation are stable. Each feature needs its own scope, risk model and tests.

| ID | Potential feature | Prerequisite |
|---|---|---|
| FUT-001 | More strategy plugins and score calibration | Separate frozen research evidence per strategy |
| FUT-002 | ML market-regime classifier | Point-in-time training, walk-forward validation and drift monitoring |
| FUT-003 | Multiple instruments | Correlation/exposure and portfolio risk tests; broker metadata per symbol |
| FUT-004 | Multiple demo accounts | Independent ownership, isolation, authorization and risk ledgers |
| FUT-005 | Advanced exit management | Explicit strategy and protective-action state machines, gap and race tests |
| FUT-006 | More news sources / richer LLM summaries | Coverage, rights, cost and prompt-injection review |
| FUT-007 | Optional Telegram authenticated approval | New threat model, strong binding, expiry and replay protection |
| FUT-008 | Dedicated research/infrastructure repositories | Operational need and clear version/interface boundaries |
| FUT-009 | Real-money support | Separate product decision and PRD; independent risk, legal, broker and security review; not enabled by current plan |

## 23. Assumptions, open decisions and completion record

| Decision / blocker | Owner action / evidence required | Blocks |
|---|---|---|
| Actual repository and legacy code not inspected | Complete DISC-001–004 | Accurate migration/scaffold decisions |
| MT5 bridge version and demo account accounting mode unknown | Complete DISC-005–009 | Verified demo integration |
| Actual broker min lot, costs, spread/session/margin constraints unknown | Capture metadata and calibrate policy | Demo preflight and risk settings |
| Historical and calendar data coverage not established | Approve sources and build immutable manifests | Research promotion |
| Baseline strategy not validated | Run pre-registered experiments, stress tests and forward observation | Demo entry and auto-mode gate |
| Hosting/auth/monitoring/data retention choices proposed | Owner reviews ADRs and budget | Deployment sign-off |
| Video inspiration is not a complete technical specification | Use the PRD as proposed engineering design, not a transcript | No missing presenter claims are assumed |

All task checkboxes are deliberately unchecked. The documents define the work; they do not assert that the existing FoxBot implementation already satisfies these requirements. No repository was modified, no trades were placed, and no strategy performance was measured. The baseline parameters, architecture, thresholds and release gates are proposals for owner review and validation. If evidence cannot establish safety or strategy eligibility, the correct outcome is to keep entry execution disabled.

### Final release sign-off template

```text
Release candidate/tag:
Commit / image digest:
PRD revision / policy revision:
Alembic revision:
Dataset / research run IDs:
Supported demo account classification and mode verified: YES / NO
Applicable P0 requirements passed: YES / NO
Safety / fault-injection suite passed: YES / NO
Manual demo smoke verified (or explicitly blocked):
Research gate result: PASS / FAIL / INCONCLUSIVE
Forward observation evidence:
Backup/restore and reconciliation drill result:
Open issues and deferred features:
Allowed release capability: PAPER ONLY / VERIFIED DEMO MANUAL / APPROVED DEMO AUTO
Default execution disabled: YES / NO
Owner sign-off / date:
```

**End of implementation plan.**
