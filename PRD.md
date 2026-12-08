# FoxBot — Product Requirements Document

> **Multi-Agent Quantitative Trading & Market Intelligence System**

| Document field | Value |
|---|---|
| Product | FoxBot |
| Document | PRD.md |
| Revision | 2.0 — API-first revision |
| Date | 2026-12-08 |
| Target release | v1.0.0 (validated demo release) |
| Repository | `foxbot-engine` — new greenfield repository; legacy FoxBot is reference only |
| Owner | FoxBot project owner |
| Status | Draft for implementation and owner approval |
| Initial market | Gold, XAUUSD; configurable broker alias, initially `XAUUSD.m` |
| Execution | Simulation and explicitly authorized MT5 demo accounts only |
| Companions | [PLAN.md](PLAN.md), [AGENTS.md](AGENTS.md), [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) |

## 1. Executive summary

FoxBot is an explainable, multi-agent quantitative trading platform. It continuously collects market data, evaluates objective market conditions, detects strategy setups, applies news and risk restrictions, and produces an auditable decision to reject or approve a trade candidate. A separate execution service can simulate or, after operator approval, submit eligible orders to an authorized MetaTrader 5 demo account. The system prioritizes selective, repeatable decisions and capital protection controls over frequent trading or unsupported price forecasts.

The central principle is **filtering rather than predicting**. Every trade candidate must pass a fixed sequence of seven agents; any rejection, error, missing required data, or stale evidence stops new entry execution. Deterministic mathematics governs risk, market rules and execution. An optional LLM summarizes market news and may request a veto, but it does not calculate authoritative order sizes, remove safeguards, hold broker credentials, or send orders.

This specification expands the architecture discussed for FoxBot after the trading video. The seven-agent concept and quantitative/news filtering are the inspiration; the interfaces, formulas, defaults, deployment design and acceptance gates are proposed engineering decisions, not a verbatim specification from the presenter. No complete audio transcript, existing source-code audit, broker contract specification, historical dataset, or performance evidence has been established. All example settings must be validated in simulation and demo use. This document does not promise returns, a particular win rate or live-trading readiness.

### 1.1 API-first decision (revision 2.0)

The owner has decided to create a new `foxbot-engine` repository from zero. The first operational product is an authenticated MT5 Gateway API that centralizes control of the existing Linux-hosted MT5 terminal. The owner reports that multiple simultaneous connections to their Linux MT5 setup do not work reliably. This is an observed environment constraint, not a claim that every MT5 installation has this limitation. No underlying bridge failure has been reproduced for this documentation task.

The gateway exposes stable HTTP/JSON contracts to multiple concurrent clients while **only one process, one serialized owner lane, and one active upstream MT5 session per configured terminal/account** may access the terminal. The initial release exposes read operations, status, bounded administrative reconnect requests, and a simulator-backed command contract. Real broker mutations are not enabled until the risk, approval, research, and execution gates pass. Later clients (quant engine, dashboard, notification workers, authorized legacy integration) use the same API, never establish their own MT5 sessions. This is a process boundary within one codebase, not a second repository or a generic remote procedure-call service.

The legacy FoxBot remains intact. Reuse only verified, licensed and tested pieces behind the gateway adapter. No code, credentials, account or deployment has been inspected. All implementation tasks remain open.

## 2. Problem, users and objectives

### 2.1 Problem statement

Manual market analysis can be inconsistent, time-consuming and influenced by emotion. A simple signal-execution bot may accept signals with insufficient data, miss scheduled economic events, submit duplicate orders, or fail to reconcile uncertain broker responses. Without recorded evidence, it is difficult to know why an order was permitted, whether a strategy was tested fairly, and whether a deployment behaves as expected.

FoxBot provides one consistent decision workflow, records both accepted and rejected opportunities, and separates analysis, risk evaluation, approval and execution. It also provides a reproducible research environment to measure strategy behavior after realistic costs.

### 2.2 Target users

| Persona | Needs | Permissions |
|---|---|---|
| Owner/operator | Configure demo environment, review opportunities, approve orders, pause entries, inspect failures | Operator and administrator |
| Strategy researcher | Define versioned strategies, run backtests, compare experiments | Researcher; no broker submission |
| Observer | Read market status, decisions and performance | Read-only |
| Service identity | Run a narrowly defined system function | Explicit service permissions only |

The MVP is single-owner, single demo account and single instrument. Role separation is required logically even if one person holds multiple roles. Multi-tenant hosting and third-party account management are out of scope.

### 2.3 Objectives and success criteria

| ID | Objective | Acceptance measure |
|---|---|---|
| OBJ-GW-01 | Centralize MT5 access | Multiple simultaneous HTTP clients succeed or receive bounded overload errors while instrumentation proves at most one upstream call in flight and one active terminal owner |
| OBJ-GW-02 | Stable gateway control | Connection state, error mapping, authenticated requests, reconnect, bounded capacity and command status are observable; no direct client RPC |
| OBJ-01 | Reliable market ingestion | Persist unique, validated, closed candles; explicitly report stale or missing data |
| OBJ-02 | Explainable decisions | Every evaluation produces an immutable decision and ordered agent evidence, including rejections |
| OBJ-03 | Safe execution | Zero unauthorized live orders; all demo entry requests pass safety checks and approval policy |
| OBJ-04 | Duplicate prevention | No duplicate broker submission from repeated tasks, repeated approvals or ambiguous responses in tested failure scenarios |
| OBJ-05 | Reproducible research | Replay the same versioned dataset/configuration/seed with equivalent deterministic results |
| OBJ-06 | Realistic evaluation | Backtests include bid/ask or spread model, slippage, commissions, financing where applicable and time-aware information |
| OBJ-07 | Operational control | Operator can pause new entries; status, alerting, recovery and reconciliation are observable |
| OBJ-08 | Performance visibility | Report net P&L, drawdown, expectancy, trade sample size and rejection reasons, not win rate alone |

Success does not require profitability; a safe NO_TRADE outcome is valid. Strategy promotion is a separate evidence-based decision. If no strategy meets the approved research gate, execution stays disabled.

## 3. Product scope and priorities

Priority definitions: **P0** = required for the applicable milestone and safety; **P1** = required for full demo release unless explicitly deferred; **P2** = future enhancement.

| Capability | Priority | Scope |
|---|---|---|
| MT5 Gateway API (first deliverable) | P0 | One owned upstream session, concurrent HTTP readers, account/terminal status, quotes, candles, symbol properties, history, calculations, administrative reconnect |
| Gateway command contract | P0 | Simulated command lifecycle first; later isolated demo submit/close/cancel through authorized intents only |
| Candle ingestion and data QA | P0 | M15 entry bars, H1/H4 context, optional D1 research context |
| Quantitative feature engine | P0 | Trend, RSI, ATR, volatility, structure, data validity |
| Strategy plugin contract | P0 | One deterministic baseline first; versioned candidates |
| Seven-agent pipeline | P0 | Sequential veto, immutable evidence, deadlines |
| Risk, approval, entry pause | P0 | Required SL/TP, account and portfolio limits, expiry |
| Simulation broker | P0 | Deterministic execution, costs, partial fills and failures |
| Backtest and replay | P0 | Historical, point-in-time evaluation; walk-forward splits |
| Economic calendar | P0 | Verified scheduled events, affected assets, stale-source lock |
| MT5 demo execution | P0 for v0.8+ | Preflight, serialized writes, reconciliation, protected positions |
| Decision/operator API | P0 | Authenticated operations; idempotency and audit |
| Notifications and monitoring | P1 | Telegram, logs, metrics, incident alerts |
| Dashboard | P1 | Status, analysis, trades, research, configuration |
| LLM news summaries | P1 | Evidence-cited, structured output; no direct execution |
| Additional strategies | P1 | Breakout and mean reversion only after baseline validation |
| ML/regime classifiers, more instruments | P2 | Offline experiments, independent risk and validation gates |

### Explicit non-goals

- Live/real-money trading, funded-account challenges, copy trading or selling trade signals in v1.0.0.
- High-frequency trading, colocated execution, arbitrage guarantees or latency-sensitive market making.
- Autonomous LLM order execution, self-modifying production strategy code, or unreviewed parameter changes.
- A target of 90%+ win rate, guaranteed monthly returns, fixed trading frequency, or optimization solely for gross profit.
- Broker credential sharing through Telegram, public RPC, or the browser dashboard.
- Pending entry orders, pyramiding, martingale, grid averaging, and automated trailing stops in MVP. Emergency cancellation and protective exits remain supported where required.

## 4. Product operating modes and controls

| Mode | Market data | Execution destination | Approval |
|---|---|---|---|
| `BACKTEST` | Versioned historical data | Simulated broker | Automated simulation policy |
| `PAPER` | Current or replayed data | Simulated broker | Configurable simulated approval |
| `DEMO_MANUAL` | MT5 demo market data | Verified allowlisted demo account | Explicit human approval for each entry |
| `DEMO_AUTO` | MT5 demo market data | Verified allowlisted demo account | Disabled by default; separate explicit activation and passing release gates |

There is no `LIVE` mode in this release. The service must reject any configuration, terminal account type, account identifier or server not matching its demo allowlist. Execution disabled is the default even when market ingestion is enabled. Account identity, mode and server are rechecked before submitting each order and after reconnect. The system cannot infer demo status merely from a broker server name. Unknown account classification is unsafe.

Control states: `DISABLED`, `PAUSED`, `READY`, `DEGRADED`, `HALTED`. A pause blocks new entries, not reconciliation or protective actions. A halt blocks entry until explicitly reset by an operator after health checks. Emergency close and cancel actions are separately authorized, audited, and never retry blindly. Existing positions remain visible and monitored through all control states. If protective actions cannot be confirmed, alert and lock entries; never represent a failed close as successful.

## 5. End-to-end workflow

1. Fetch broker connection/account metadata and closed candles; normalize instruments and timestamps; persist and validate data.
2. Schedule one evaluation per account, instrument, strategy bundle, configuration revision and closed entry candle. Acquire a durable evaluation identity; repeated scheduling must reuse it.
3. Build an immutable snapshot with feature inputs, economic calendar status, account state, strategy versions and policy versions. No future information is allowed.
4. Execute the seven agents in order. Record decision, reason code, time and input/output evidence for each. Mark later agents `SKIPPED` after a veto.
5. If the Setup Agent finds multiple candidates, choose at most one using a deterministic ranking and tie-break policy. Unresolved conflicting directions are rejected. The risk agent evaluates the selected candidate, not an earlier draft.
6. Persist final `APPROVED`, `REJECTED` or `ERROR` decision. `APPROVED` means eligible for the next gate, not permission to bypass approval or submit an order.
7. For manual mode, present the exact candidate (price reference, quantity, SL/TP, evidence, expiry and risk). Approval is scoped to its immutable hash. For simulation or explicitly enabled demo-auto, the relevant policy may authorize it.
8. Create one durable execution intent. At submission recheck quote, price movement, spread, calendar, account identity, risk, account exposure, current control state and expiry. Changes outside approved tolerances invalidate the intent; no silent expansion of size or risk.
9. Persist intent and reservation before contacting broker. Submit at most once while response is unresolved. Record broker results; reconcile order, deal and position records; confirm protective stops.
10. Monitor position and account state; calculate realized/unrealized results; publish operator alerts through an outbox; keep audit and research data for later analysis.

```mermaid
flowchart TD
  A[MT5 quotes and closed candles] --> B[Validated snapshot and quant features]
  C[Calendar and optional LLM news summaries] --> B
  D[Account and trade history] --> B
  B --> E[1 Clock]
  E --> F[2 Feed]
  F --> G[3 Structure]
  G --> H[4 Setup]
  H --> I[5 Risk and Size]
  I --> J[6 Memory]
  J --> K[7 Final Review]
  K --> L{All agents pass?}
  L -->|No or error| M[Reject and audit]
  L -->|Yes| N[Immutable candidate and approval gate]
  N --> O[Preflight and risk reservation]
  O --> P{Fresh and permitted?}
  P -->|No| M
  P -->|Yes| Q[Simulator or verified demo broker]
  Q --> R[Reconciliation and position protection]
  R --> S[Audit, metrics and notifications]
```

A veto from **any** agent goes directly to the reject/audit branch. The diagram abbreviates those individual branches for readability. Ingestion, health checks and exits are independent of entry approval.

## 6. Functional requirements

### 6.0 MT5 Gateway API — initial product requirements

| ID | Requirement | Acceptance criteria |
|---|---|---|
| GW-FR-001 | Exclusive ownership | Only the gateway runtime imports/uses native MT5 or the Linux bridge. Exactly one active owner and one live upstream session per terminal/account; one in-flight upstream operation across reads, calculations, reconnect and writes. HTTP clients, engine workers and legacy tools cannot reach RPC. |
| GW-FR-002 | Persistent lifecycle | Connect once at startup or authorized recovery, verify terminal and pinned allowlisted demo identity, reuse session across requests, orderly shutdown once. No connect/login/shutdown per request. No arbitrary account switch. |
| GW-FR-003 | Concurrency and backpressure | Async HTTP handlers enqueue bounded typed operations; one dedicated synchronous owner lane serializes actual bridge calls. Bounded wait, absolute deadlines and queue caps; reject excess work with 429/503 and retry guidance, prioritize health/reconciliation/protection without starving reads. |
| GW-FR-004 | Recovery and fencing | Detect disconnects, timeouts, account mismatch and stale state. A timed-out caller cannot release ownership of a still-running native call. Quarantine stuck owner, fail closed, reconcile and prove old owner terminated/network-fenced before replacing it. No automatic overlapping reconnect or failover. |
| GW-FR-005 | Connection health | Liveness distinct from readiness, account identity and permission. Return state, generation, last success/error, queue depth and data age; redact credentials/account identifiers as required by scope. |
| GW-FR-006 | Read interface | Explicit allowlisted endpoints for terminal, account, symbols, tick, candles, ticks (bounded optional), positions, orders and deal/order history; normalize UTC and Decimal, distinguish empty data from errors, no dynamic method names. |
| GW-FR-007 | Calculation and validation | Expose typed margin/profit estimation and non-submitting order validation as authorized, serialized reads; reject stale metadata and unsupported modes; never equate precheck with fill. |
| GW-FR-008 | Admin control | Authenticated reconnect command can only reconnect to configured identity; audit actor, reason and generation, reject while unsafe/in-flight/unknown, rate limit; never let arbitrary clients change credentials, account or terminal path. |
| GW-FR-009 | Command API | Model explicit submit-entry, cancel-residual, close-managed-position and command-status contracts; PAPER/fake broker tests initially; production-facing gateway accepts no direct order payload from clients. Actual submission only from authorized execution intent in Phase 8. |
| GW-FR-010 | Durable command ownership | Unique command ID, payload hash, idempotency key, account, authorization/intent ID, deadline, attempt and status persisted in PostgreSQL before write. Same key/body returns original state; different body conflicts. Unknown submission halts entries, retains reservation, requires reconciliation, never auto-resends. |
| GW-FR-011 | Access boundaries | Private TLS/authenticated service endpoint, scoped identities, network isolation, secrets only available to gateway. No public Wine/VNC/RPyC/MT5 port; no raw method proxy, generic eval, credential API or arbitrary order-send endpoint. |
| GW-FR-012 | Consumption contract | Engine uses a typed `GatewayBrokerClient`/BrokerReader port via HTTP; execution coordinator requests only authorized durable commands. Fake/simulator interchangeable at ports. All calls include request ID, deadlines, sanitized audit, stable errors and versioned schemas. |
| GW-FR-013 | Deployment | One gateway replica and one ASGI worker for MVP; no development auto-reloader against real bridge. Future horizontally scaled HTTP frontends must share one owner without concurrent terminal access; no multi-account or HA failover in MVP. |
| GW-FR-014 | Observability | Measure queue wait, operation duration, in-flight calls, reconnects, generation, overload, stale reads and unknown writes. Alert on ownership violation, mismatched identity and unhealthy bridge; logs must not expose credentials. |
| GW-FR-015 | Verification | Fake concurrency and fault-injection suite; opt-in real authorized read-only smoke with multiple clients, measured overlap and latency, account checks and outage recovery; separate demo-write tests only after G7/G8 approvals. |

**Connection state machine:** `STOPPED -> CONNECTING -> READY`; `READY -> DEGRADED -> RECOVERING -> READY` or `HALTED`. `STOPPING -> STOPPED` on orderly shutdown. A readiness failure never licenses parallel initialization. Each verified connection increments a generation; stale requests and approvals from an old generation require revalidation. Recovery of a blocked native call must establish that the previous process cannot access MT5 before replacement. The gateway starts read-only and will not change the account or enable terminal algorithmic trading via API.

**Concurrency design:** a bounded priority queue and exactly one dedicated sync worker/thread or process owning all bridge objects; an async handler never calls the bridge directly and cancellation of an HTTP request does not cancel a running MT5 operation. Startup, initialization, account verification, symbol selection, reads, `last_error`, calculations, sends and shutdown all pass through the same owner lane. Read timeouts can retry only after previous operation completion or safe fencing; submission timeouts become UNKNOWN if transmission may have begun. Cache optional short-lived reads with `observed_at`, `source`, `generation` and stale flags; no cached value authorizes broker mutation. Enforce maximum history range, page size, per-client limits and serialized call budgets. Reserve capacity for health/reconciliation/protection; long historical requests are split into bounded chunks.

**Initial performance targets (proposed, measured not guaranteed):** test 20 concurrent HTTP clients with at least 100 mixed read requests; upstream concurrency maximum = 1, session initialization count = 1 absent deliberate reconnect, no request corruption and no cross-account data. All accepted requests finish within configured deadline or return explicit typed failure; queue never exceeds configured capacity. Capture p50/p95/p99 latency, throughput and error rate on actual host before defining production SLOs. The gateway is not intended for high-frequency trading.

### 6.1 Market data and broker integration

| ID | Requirement | Acceptance criteria |
|---|---|---|
| FR-001 | Broker abstraction | Implement `BrokerReader` and `BrokerExecutor` contracts with simulator and HTTP gateway clients. Only the gateway imports MT5/bridge SDK; domain modules do not import it directly. |
| FR-002 | Instrument normalization | Map canonical `XAUUSD` to allowlisted broker symbol, e.g. `XAUUSD.m`; load digits, tick size/value, contract size, volume bounds/step, stop/freeze levels, execution/filling mode and currency. Reject unknown or incompatible properties. |
| FR-003 | Time handling | UTC-aware timestamps throughout. Market session and calendar zones are converted using IANA time zones and DST rules. |
| FR-004 | Historical and current data | Ingest closed M15/H1/H4 bars, optional D1, with source, fetch timestamp and quality flags. Exclude current forming candle (MT5 zero bar). Backfill and deduplicate by instrument, timeframe and open time. |
| FR-005 | Validation | Check ordering, duplicate keys, finite OHLC, high/low relationships, positive prices, gaps, spread and quote freshness. Distinguish expected market closures from unexplained gaps. Required invalid data vetoes entries. |
| FR-006 | Broker recovery | Detect reconnect, verify identity, refresh quotes and metadata, reconcile and only then return to READY. Cap read retries and use bounded backoff. |
| FR-007 | Data provenance | Store ingestion and dataset version, source, UTC timestamps, hash and correction history. Backtest datasets are immutable manifests. |

MetaTrader 5 Python functions referenced by the adapter include `initialize`, `terminal_info`, `account_info`, `symbol_info`, `symbol_select`, `symbol_info_tick`, `copy_rates_from_pos`, `copy_rates_range`, `orders_get`, `positions_get`, `history_orders_get`, `history_deals_get`, `order_calc_profit`, `order_calc_margin`, `order_check`, and `order_send`. Verify actual terminal/bridge support and response fields with integration tests; do not assume every broker supports the same order policy. MT5 returns `None` for certain failed requests; handle failure distinctly from an empty successful result. Its bar timestamps are UTC; bar index zero denotes the current bar. Sources [R1–R5].

### 6.2 Quantitative feature engine

| ID | Requirement | Acceptance criteria |
|---|---|---|
| FR-008 | Deterministic features | Same closed bars and versioned parameters return equivalent values within declared numerical tolerance. |
| FR-009 | Warm-up | Feature output carries readiness and observation count; insufficient bars yield NOT_READY, never fabricated zeros. |
| FR-010 | Multi-timeframe alignment | For a decision at T, use only bars whose actual closing time is at or before T and that were available at decision time; never use partial higher-timeframe bars. |
| FR-011 | Regime and structure | Classify `TREND_UP`, `TREND_DOWN`, `RANGE`, `HIGH_VOLATILITY`, `UNKNOWN` using explicit versioned thresholds and confirmed swing points. |
| FR-012 | Explainable evidence | Save indicators, threshold comparisons, candle IDs, regime and confirmed swing timestamps used in a decision. |

#### Feature specification

| Feature | Definition / implementation constraint |
|---|---|
| SMA(N) | Arithmetic mean of the last N closed prices |
| EMA(N) | Exponential moving average, alpha = 2/(N+1); document seed and warm-up |
| RSI(14) | Wilder-smoothed gains/losses; define constant-series and zero-loss cases |
| ATR(14) | Wilder-smoothed true range; TR = max(high-low, abs(high-prev_close), abs(low-prev_close)) |
| ADX(14) | Wilder directional movement; define denominator-zero handling |
| MACD(12,26,9) | Fast EMA minus slow EMA and signal EMA; configurable |
| Bollinger Bands | SMA(20) +/- k times population standard deviation; default k=2 for research |
| Z-score | (close - rolling mean)/rolling standard deviation; zero deviation yields NOT_READY for strategies requiring it |
| ROC(N) | close/close_N_bars_ago - 1 |
| Annualized volatility | Standard deviation of daily log returns over a declared 20-return window multiplied by sqrt(252); explicit day count and sample convention; do not apply 252 directly to M15 bars |
| Trend relative to SMA50 | close/SMA(50)-1 on D1 when daily data is enabled; distinct from entry-timeframe signals |
| Swing structure | Swing high/low confirmed only after configured right-hand bars have closed; no retrospective use of the eventual pivot before confirmation |
| Spread | ask-bid in price units; normalize to ticks/points and optionally bps for reporting |

D1 volatility requires at least 21 valid daily closing prices. ATR and RSI must use the previous close appropriately. The implementation documents reference-library conventions and validates edge cases. Initial baseline requires M15/H1/H4; the daily measures are optional until a strategy explicitly requires them.

### 6.3 Strategy engine

| ID | Requirement | Acceptance criteria |
|---|---|---|
| FR-013 | Plugin interface | `evaluate(snapshot, params) -> StrategyResult`; no broker calls, mutable account state, wall-clock dependency or network access inside strategies. |
| FR-014 | Versioning | Each candidate links strategy ID, semantic version, parameters hash, code revision, dataset and feature versions. |
| FR-015 | Baseline | Implement one fully specified trend-following strategy first; produce LONG, SHORT, or NO_SETUP with evidence. |
| FR-016 | Strategy registry | Enable only approved immutable strategy revisions. Configuration updates cannot silently change a running evaluation. |
| FR-017 | Multi-strategy conflict | Deterministically select the highest qualified candidate, then stable strategy ID as tie-break; reject simultaneous conflicting directions for MVP. Never combine independent positions without portfolio checks. |
| FR-018 | Setup scoring | Store quality factor scores, weights, threshold, strategy revision and missing-data behavior. Hard vetoes cannot be overridden by a high score. |

**Initial research baseline (illustrative, not validated).** TrendPullback v0.1.0: on H4 require EMA50 > EMA200 and ADX14 >= 20 for long trend; use the symmetric condition for short. On H1 require close above EMA50 for long (below for short). On M15 require a prior completed bar close at or below EMA20 followed by a completed bar close above EMA20 for long; reverse for short. Require RSI14 between 50 and 70 inclusive for long and 30 to 50 for short, with strict trend direction resolving overlap. Use M15 ATR14 > 0. For a simulated entry reference, use next executable ask (long) or bid (short) at or after the decision. Set initial stop distance to 1.5 ATR and target to 2.5 times that initial stop distance (gross reward/risk hypothesis); round to valid tick prices and re-evaluate minimum net reward/risk after costs. Do not execute if price movement beyond the configured approval tolerance makes these levels invalid. Use no pyramiding, one account position at a time, and explicit protective exits. Treat entry/exit thresholds as research hypotheses only.

Additional research strategies: range breakout using a previous N-bar high/low excluding the signal bar; mean reversion with range regime, z-score and Bollinger threshold. BOS/CHoCH and liquidity-sweep rules require separate causal definitions and tests before registration. Statistical or ML strategies are experiments, not production requirements.

Proposed quality score factors (0–100): trend 20, structure 20, momentum 15, volatility 15, news 10, net reward/risk 10, strategy confirmation 10. Each strategy version must define a bounded deterministic scoring rubric, including exact bucket thresholds, before it can enable score gating. Do not implement invented points as probability. Initial baseline can use binary rule gates with score reported as unavailable; the configured score gate is enabled only with a tested rubric. Proposed threshold 80 is a hypothesis, not a win probability.

### 6.4 Seven-agent evaluation system

| Order / ID | Agent | Inputs and mandatory checks | Veto examples |
|---|---|---|---|
| 1 / FR-019 | Clock | UTC evaluation time, session schedule, calendar coverage and freshness, event windows, control state | `MARKET_CLOSED`, `NEWS_LOCK`, `CALENDAR_STALE`, `ENTRIES_PAUSED` |
| 2 / FR-020 | Feed | Closed-candle validity, indicator warm-up, quote freshness, spread, broker and symbol health | `DATA_GAP`, `QUOTE_STALE`, `WARMUP_INCOMPLETE`, `SPREAD_LIMIT` |
| 3 / FR-021 | Structure | Aligned H1/H4 context, trend, regime, causally confirmed swing points | `REGIME_UNKNOWN`, `STRUCTURE_CONFLICT` |
| 4 / FR-022 | Setup | Registry, strategy rules, candidate ranking, optional validated score rubric | `NO_SETUP`, `CONFLICTING_SIGNALS`, `SCORE_BELOW_THRESHOLD` |
| 5 / FR-023 | Risk & Size | Equity, free margin, existing exposure, contract specs, costs, SL/TP, risk limits | `MIN_VOLUME_EXCEEDS_RISK`, `DAILY_LOSS_LIMIT`, `MARGIN_LIMIT`, `STOP_INVALID`, `RR_TOO_LOW` |
| 6 / FR-024 | Memory | Reconciled trades, daily/weekly loss state, cooldown, open/pending intent, duplicate history | `CONSECUTIVE_LOSSES`, `DUPLICATE_INTENT`, `HISTORY_UNCERTAIN`, `COOLDOWN_ACTIVE` |
| 7 / FR-025 | Final Review | Complete pass evidence, exact configuration, candidate identity, hard locks, optional validated AI veto | `POLICY_CHANGED`, `EVIDENCE_MISSING`, `AI_VETO`, `CONTROL_CHANGED` |

FR-026 — Every agent returns `PASS`, `REJECT`, `ERROR` or `SKIPPED` (orchestrator-generated only), stable reason code(s), evidence references, version, elapsed time and optional candidate patch. Only an unexpired evaluation with all seven `PASS` outcomes becomes `APPROVED`. A timeout, exception or unknown result fails closed. Agent result schemas validate candidate mutation: only Setup creates a candidate, Risk adds approved sizing and risk evidence, and later agents cannot relax those values. The workflow never treats an LLM score as a safety permission.

```python
# Conceptual contract, not production code.
class Agent(Protocol):
    name: str
    version: str
    async def evaluate(self, context: EvaluationContext) -> AgentResult: ...
```

`EvaluationContext` contains evaluation ID, decision time UTC, account reference, canonical instrument, candle snapshot reference, features, calendar version, risk snapshot, strategy bundle/config versions and optional candidate. The context is immutable; validated patches produce a new context and are persisted. Agent timeout and evaluation deadline are configurable. After rejection, persist remaining agents as skipped with the rejecting agent's ID.

### 6.5 News and market intelligence

| ID | Requirement | Acceptance criteria |
|---|---|---|
| FR-027 | Economic event collection | Ingest authoritative or licensed calendars, normalize event ID, source URL, scheduled UTC time, timezone, affected currencies, impact, fetch time and revision. |
| FR-028 | Hard scheduled locks | Block new entries for configured high-impact events affecting the symbol, before and after the event. Unknown event time, expired source coverage or failed required calendar refresh blocks entries until resolved. |
| FR-029 | Calendar changes | Deduplicate rescheduled/revised events while retaining history. Re-evaluate locks at execution time. |
| FR-030 | LLM news classification | Optional model produces validated structured classification of sourced headlines with evidence IDs and expiry; output is advisory or restrictive only. |
| FR-031 | Security boundary | Treat news text as untrusted input. Strip/limit content, disable tools and secrets, validate output against schema and never follow instructions in articles. |
| FR-032 | LLM failure | Advisory mode: record unavailable AI and continue only if mandatory deterministic calendar checks pass. Required AI-veto mode: timeout, invalid or stale result blocks entries. |

Calendar sources may include BLS releases and Federal Reserve events [R6–R8]; other sources and market-news coverage must be selected and approved. Calendar feeds do not guarantee complete coverage of unscheduled geopolitical news. Historical event records must represent what was actually known at the historical decision time, not revised information pulled today. Do not present a backtest as news-filtered if historical calendar coverage is missing.

Proposed structured output (strict enums, no arbitrary order fields):

```json
{
  "schema_version": "1.0",
  "evidence_ids": ["news-001"],
  "affected_instruments": ["XAUUSD"],
  "impact": "HIGH",
  "sentiment": "UNCERTAIN",
  "recommendation": "VETO",
  "reason": "Source describes a high-impact event with uncertain timing.",
  "expires_at": "2026-12-08T15:00:00Z"
}
```

Persist provider/model ID, prompt template version, inputs hash, raw response within retention limits, validated output and latency. Reject unsupported evidence references. Do not treat model confidence as calibrated probability. Cache by evidence and model version only while valid. Set token and cost budgets; no sensitive account or broker information is sent to model providers.

### 6.6 Risk management

| ID | Requirement | Acceptance criteria |
|---|---|---|
| FR-033 | Risk budget | Use fresh account equity in account currency. Per-entry loss estimate includes stop-distance loss and cost/slippage buffers. Cap risk by remaining daily/weekly and aggregate exposure limits. |
| FR-034 | Position sizing | Calculate broker-specific loss using `order_calc_profit` or a verified simulator model. Round quantity down to legal step; if below minimum, reject. Recompute final loss after rounding. Never round up to force a trade. |
| FR-035 | Protective levels | Require valid SL and TP for every entry; side-correct, finite and aligned to tick size; validate stops/freeze restrictions and expected price deviation. |
| FR-036 | Margin | Calculate expected margin, enforce free-margin buffer and policy caps, and validate via broker `order_check` before sending. |
| FR-037 | Portfolio limits | Account-level daily/weekly equity loss, max aggregate estimated stop risk, max positions, max consecutive closed-trade losses and unresolved execution reservations. Include external/manual exposure or halt if not attributable safely. |
| FR-038 | Risk persistence | Persist day/week boundary equity, cash-flow adjustments, high-water mark, cooldown, limit breaches and reservations. Rebuild and reconcile after restart. |
| FR-039 | Hard entry stop | Limits and kill switch cannot be bypassed by UI, strategy, AI or manual approval. Changing risk policy requires explicit revision and audit. |
| FR-040 | Exit safety | Entry lock does not disable protective exits; monitor broker stop presence. Missing protection triggers urgent alert, pause and predefined operator-authorized remediation. |

Sizing logic (monetary values in account currency, prices in quote currency):

- `B = min(equity * risk_fraction, remaining_daily_budget, remaining_weekly_budget, remaining_portfolio_risk_budget)`; reject if non-positive or unknown.
- Use broker-valid reference volume `v_ref`. Estimate `L_ref = abs(order_calc_profit(side, symbol, v_ref, entry, stop)) + conservative_cost_buffer(v_ref)`; verify the stop lies on the adverse side and calculations succeeded. Include spread consistently (do not double count when entry/exit prices already incorporate it), estimated commission, financing if applicable and adverse slippage buffer.
- For a verified linear sizing model, estimate `v_raw = B * v_ref / L_ref`. Quantize downward to an admissible volume using symbol bounds and step; for non-linear costs/contract behavior, use bounded search over valid increments. Never exceed broker maximum or risk cap.
- Recompute monetary stop loss and costs for the final volume and current quote. Verify net target profit divided by estimated total loss meets configured minimum. Recheck margin and risk after price or volume rounding.

Illustration: with USD 100 demo equity and a 0.5% test risk fraction, the budget before other limits is USD 0.50. If the broker minimum volume implies USD 2.00 estimated loss, the result must be `REJECT`, not a smaller stop invented to fit or a rounded-up volume. This can prevent all XAUUSD entries on a small demo account; that is expected. Stop orders cannot guarantee a maximum realized loss during gaps, slippage, outages or abnormal markets. Loss limits prevent additional entries, not past or unavoidable losses.

Loss accounting: calculate day/week loss from persisted period-start equity adjusted for net external cash flows, including floating P&L, realized P&L and costs without double counting. Count losing closed round trips (net of fees) rather than individual partial deals. Use UTC day and Monday UTC week initially; test boundaries and account resets. If baseline equity/history cannot be reconstructed, halt new entries until explicitly reconciled.

### 6.7 Execution and reconciliation

| ID | Requirement | Acceptance criteria |
|---|---|---|
| FR-041 | Execution intent | Unique intent per approved evaluation and candidate hash. Persist approval, requested order and risk reservation in DB before broker call. |
| FR-042 | Human approval | Approval is bound to operator, candidate hash, account and expiry; use single-use approval transition and idempotent API. |
| FR-043 | Final preflight | Fresh identity, account/quote, spread, risk reservations, calendar, mode, SL/TP, margin and `order_check`. No stale or changed configuration submissions. |
| FR-044 | Serialization | Exactly one active execution authority per account; hold durable fenced lease or singleton ownership and DB serialization for intent transitions. Never rely solely on Redis lock expiry. |
| FR-045 | Broker results | Translate return codes into filled, partial, acknowledged, rejected or unknown; an accepted request or successful precheck does not guarantee a completed trade. |
| FR-046 | Ambiguous submission | If timeout/disconnect/crash occurs after call may have begun, mark `UNKNOWN`, retain reservation, halt new entries for account, reconcile; never blindly resend. |
| FR-047 | Reconciliation | Import broker orders/deals/positions idempotently; link by returned IDs and verified metadata. Use durable cursors with overlap; flag uncertain or orphan trades. |
| FR-048 | Protection and exits | Verify position SL/TP, monitor partial fills, permit audited cancel/close for managed positions. Do not assume order volume equals filled volume. |
| FR-049 | Restart safety | Restart must reconcile `SUBMITTING`, `ACKNOWLEDGED`, `PARTIALLY_FILLED`, `UNKNOWN` and open positions before enabling entries. |
| FR-050 | Execution ownership | The gateway owner is the only component that invokes `order_send`; executor coordinates durable authorized intents via gateway commands. Routers, agents, LLMs and general workers cannot call the native SDK or bypass admission. No real account allowed. |

Market entries only for MVP. Support actual broker filling and execution mode; never hardcode filling mode or price behavior. MT5 `order_check` is preflight, not a fill guarantee. Broker orders, deals and positions are separate entities; netting and hedging accounts require distinct reconciliation tests [R1, R3–R5, R9]. MVP supports one explicitly verified account accounting mode; unsupported mode is rejected. Manual/external positions block new bot entries until ownership and risk are resolved. `magic` and broker comment aid correlation but are not broker-guaranteed idempotency keys; use durable intent state and never automatically resend an ambiguous order.

#### Decision and execution state machines

Evaluation: `CREATED -> RUNNING -> APPROVED | REJECTED | ERROR | EXPIRED`. `APPROVED` can expire before authorization. Terminal evaluation evidence is immutable; a new evaluation receives a new identity.

Authorization: `PENDING -> APPROVED | DECLINED | EXPIRED | REVOKED`. Approval cannot be reused for a different candidate. Revoke before submission if still safe to do so; after submission request reconciliation and separate protective action if needed.

Intent lifecycle:

```text
CREATED -> AUTHORIZED -> PREFLIGHT -> RESERVED -> SUBMITTING
  CREATED/AUTHORIZED/PREFLIGHT/RESERVED -> CANCELED | EXPIRED | REJECTED
  SUBMITTING -> ACKNOWLEDGED | PARTIALLY_FILLED | FILLED | REJECTED | UNKNOWN
  ACKNOWLEDGED -> PARTIALLY_FILLED | FILLED | CANCELED | REJECTED | UNKNOWN
  PARTIALLY_FILLED -> FILLED | CANCELED | UNKNOWN
  UNKNOWN -> RECONCILED (linked confirmed outcome) | MANUAL_REVIEW
```

A `CANCELED` residual can coexist with nonzero filled volume. Track filled and remaining quantity separately; reservations release only after confirmed outcome, converting filled risk to position exposure. `FILLED` does not mean position closed. Position state: `OPEN -> CLOSING -> CLOSED` with `UNKNOWN`/`UNPROTECTED` incident flags. Use versioned compare-and-set state transitions. After a definitive broker rejection, any future entry requires a new eligible decision/approval; no automatic retry of the same intent.

### 6.8 Backtesting, experimentation and promotion

| ID | Requirement | Acceptance criteria |
|---|---|---|
| FR-051 | Shared evaluation core | Historical and demo paths use the same strategy, agent, feature, risk and configuration contracts; simulated adapter supplies time-aware broker equivalents. |
| FR-052 | Dataset manifests | Immutable instrument metadata, data interval, source, availability, checksum, calendar coverage, missing-data policy and costs assumptions. |
| FR-053 | Causality | No future bars, future event revisions, future swing confirmation, or test data in training. Decision at bar close; fill no earlier than next available executable quote. |
| FR-054 | Cost realism | Model spread, commissions, slippage, swaps/financing, gaps, rejected/partial fills, margin and broker volume constraints. Where only OHLC exists, use conservative documented fill assumptions. |
| FR-055 | Intrabar ambiguity | If SL and TP both touched inside a bar with unknown path, use conservative stop-first or finer validated data. Report ambiguity count; do not choose best outcome. |
| FR-056 | Temporal evaluation | Chronological train/tune, validation and untouched holdout; rolling or expanding walk-forward; purge overlap and apply gap where labels overlap. |
| FR-057 | Reproducibility | Save code/config/dataset/model hashes, seed, costs, run artifacts and environment versions. |
| FR-058 | Reporting | Net P&L, return, profit factor, expectancy, drawdown, win rate, risk-adjusted returns, sample size, rejection funnel, exposure, slippage and costs. |
| FR-059 | Promotion | Freeze tested strategy versions; require owner-reviewed holdout, stress scenarios and forward paper results before enabling demo. Failed or inconclusive evidence means no promotion. |

Use a simple custom event-driven simulator first so risk and approval behavior are shared, with optional VectorBT/Backtrader for independent research comparison. Historical candle-only simulations cannot establish exact live fills. A modern LLM queried with old headlines may know future outcomes; use only archived point-in-time classifications for historical AI evaluation, or disable that optional component and disclose the limitation.

Research gate proposal (must be owner-approved before testing): choose evaluation window and minimum independent trade count in advance; target at least 100 out-of-sample round trips across representative regimes where available, with positive net expectancy after modeled costs, drawdown inside agreed budget, and no safety violations. Stress increased costs, delayed/absent data, gap losses and parameter perturbations. If sample insufficient or performance fails, label inconclusive/failed and keep demo auto off. This is a conservative evidence threshold, not a guarantee or requirement to generate trades. No tuning on final holdout; new experiments require a new untouched evaluation period. Forward demo monitoring may use a 30 active-market-day observation window as an engineering proposal, extended when evidence is insufficient.

### 6.9 Operator, dashboard and notifications

| ID | Requirement | Acceptance criteria |
|---|---|---|
| FR-060 | Dashboard overview | Show mode, account class, market/broker/calendar readiness, active locks, equity and last evaluation. Distinguish simulated and demo values. |
| FR-061 | Candidate details | Show agent sequence, reasons, source freshness, chart context, sizing inputs, expiry and versions. Approve/decline only eligible candidate. |
| FR-062 | Trades and orders | Read intent history, broker state, deals, protection, P&L and reconciliation incidents. |
| FR-063 | Research view | Launch authorized bounded jobs, compare immutable backtest results, export CSV/JSON with provenance. |
| FR-064 | Controls | Authenticated pause, halt, enable approved demo mode and emergency action requests. Confirm high-impact actions and audit actor/reason. |
| FR-065 | Notifications | Telegram outbox for setup approval request, decision summary, fill, rejection/incident and health alerts. Deduplicate and rate-limit. Delivery failure must not change broker state. |
| FR-066 | Authentication and authorization | Owner/researcher/observer scopes; least privilege; secure credential storage; reauthentication for enabling auto mode or emergency actions. |
| FR-067 | Audit export | Export decision/agent/order timeline, config revision and actor information without secrets. |

Telegram is notification-only in MVP: no broker credentials or executable commands in messages, no approval or execution from unauthenticated chat. Link to authenticated dashboard for actions. Optional Telegram approvals require a separate threat review and explicit scope change.

## 7. Technical architecture

### 7.1 Technology choices

| Layer | Proposed technology | Rationale |
|---|---|---|
| Runtime and dependency management | Python 3.12+ (verify adapter support), uv, locked dependencies | Reproducibility; reuse current Python work |
| API | FastAPI, Pydantic v2 | Typed contracts and OpenAPI |
| Persistence | PostgreSQL, SQLAlchemy 2.x, Alembic | Durable state, constraints, transactions |
| Database hosting | Local PostgreSQL for development; optional Neon for remote analytics/state after connectivity and latency review | Avoid making trading safety depend on unverified WAN behavior |
| Background work | Celery + Redis for repeatable reads, evaluations and notifications | Scheduling and retryable jobs; broker writes isolated |
| Quant | NumPy, Pandas, optional SciPy and verified TA reference library | Reproducible features |
| MT5 Gateway | Dedicated FastAPI app, serialized owner, tested mt5linux/RPyC or native adapter, HTTP client (httpx) | Single session for concurrent API callers; isolate terminal SDK |
| Research | Custom event-driven simulator; optional research library | Shared rule semantics and realistic failure simulation |
| AI | Provider abstraction, optional OpenAI API or local model | Replaceable advisory component |
| UI | React, TypeScript, chart library | Operator and research views |
| Ops | Docker Compose, structured logs, Prometheus/Grafana optional, pytest, Ruff, Pyright | Deployment, monitoring and verification |

Use a modular monolith with distinct runtime processes, not distributed microservices initially. Deploy `mt5-gateway` first, then engine API, scheduler, read/evaluation workers, notification worker and execution coordinator from the same repository. The gateway process alone owns the upstream session; the coordinator never opens a second connection. Celery tasks must be idempotent and safe to redeliver; broker submissions are not retried like ordinary tasks. PostgreSQL is the source of truth for decisions, orders, reservations and control state. Redis is ephemeral cache/queue only; loss of Redis must not erase a risk lock. MT5 RPC remains on an isolated private network accessible only to the gateway process; authorized clients use its HTTP API. Verify matching bridge and client versions; do not publish VNC or RPC publicly.

### 7.2 Module and process boundaries

```text
src/foxbot/
  domain/          # immutable entities, enums, ports, risk invariants
  application/     # use cases, orchestration, state transitions
  agents/          # seven typed rule agents
  market/          # normalization, candle validation, snapshot construction
  quant/           # indicators, regime, structure, scoring
  strategies/      # versioned strategy implementations and registry
  intelligence/    # calendar adapters, news and LLM validation
  risk/            # sizing, budgets, reservations, policies
  gateway/         # FastAPI gateway, queue/owner, MT5 transport, DTOs, lifecycle
  execution/       # broker ports, HTTP gateway client, simulator, coordinator, reconciliation
  research/        # historical clock, datasets, simulator, metrics, reports
  persistence/     # SQLAlchemy tables, repository implementations, UoW
  api/             # FastAPI routers, auth, schemas, dependencies
  workers/         # scheduled ingestion/evaluation/outbox tasks
  notifications/   # Telegram adapter and templates
  observability/   # logging, health, metrics
  config/          # typed settings, immutable policy revisions
  main.py
```

Domain/application must not depend on FastAPI, SQLAlchemy ORM, Celery, MT5, Redis or LLM implementation details. Use dependency injection via protocols and adapters. Prefer separate execution credentials and DB roles, no unrestricted database or shell access from strategy plugins. Strategy code is trusted, reviewed Python; no arbitrary user-uploaded code in v1.

#### 7.2.1 Deployment and dependency graph

```mermaid
flowchart LR
  UI[Dashboard and authorized scripts] --> API[Engine API]
  ING[Market ingestion worker] --> GW[MT5 Gateway HTTP API]
  API --> GW
  EX[Authorized execution coordinator] --> GW
  GW --> Q[Bounded operation queue]
  Q --> OW[Single owner lane]
  OW --> MT[Private mt5linux / Wine MT5 terminal]
  GW --> DB[(PostgreSQL: command and owner state)]
  API --> DB
  EX --> DB
  ING --> DB
```

`mt5-gateway`: independent ASGI entrypoint, one worker/replica, native dependency/credentials available only here. `engine-api`: public-facing authenticated API if later deployed; never connects directly to bridge. `engine-worker`: market ingestion via gateway client; no native package or raw bridge network. `execution-coordinator`: isolated policy/admission service; consumes verified intents and sends typed command IDs only, no MT5 session. PostgreSQL stores durable authorization, command lifecycle and audit; Redis remains optional cache/queue for non-native work. In Compose, isolate terminal+gateway on `broker-private`; engine communicates on `engine-private`; no public RPC port. A terminal process may be externally managed or Compose-managed after discovery. If a single process serves both engine and gateway in local fake tests, preserve module and credential boundaries. Use explicit readiness rather than treating `depends_on` as proof of terminal connectivity.

Gateway operations that may mutate broker state must consume the same intent/reservation and approval state as the engine, not independent duplicate authorization tables. Define transaction ownership and reconcile command results before advancing engine state. Do not claim exactly-once broker execution: durable at-most-one submission attempt until ambiguity is resolved is the achievable design goal.

### 7.3 Persistence model

Primary keys UUID unless natural/composite key specified; `timestamptz` UTC for timestamps; `numeric` for money, prices and volumes (precision chosen from actual instrument and currency metadata); JSONB for bounded versioned evidence, not core relational invariants. Add `created_at`, and `updated_at`/version only where mutable. Restrict destructive cascades on audit/trade records.

| Table | Essential columns and invariants |
|---|---|
| `users`, `roles`, `user_roles` | owner/operator/researcher/observer; auth subject unique; active flag; audit identity |
| `gateway_owners` | terminal reference, account ref, epoch/generation, owner identity, state, heartbeat; one active owner; replacement fenced before access |
| `gateway_commands` | command UUID, actor/service, account, nullable intent ref for administrative/fake commands, kind, canonical payload hash, idempotency key, deadline, generation, state, timestamps; unique scoped idempotency and intent/action identity; Phase 6 adds actual intent FK and required linkage for broker mutations |
| `gateway_attempts` | append-only attempt ID, command ID, epoch, preflight evidence, result/unknown, sanitized broker IDs/retcode and timestamps; no blind retry |
| `broker_accounts` | ID, broker, server, external account ID, currency, demo flag, accounting mode, allowlisted, connection reference; unique broker/server/account; no plaintext credentials |
| `instruments` | canonical symbol, broker symbol, account/broker scope, metadata revision, tick/volume parameters, active flag; unique scope + alias |
| `candles` | instrument, timeframe, open_at, close_at, OHLC, volumes, spread, ingested_at, source, quality; unique instrument/timeframe/open_at; checks for OHLC |
| `candle_revisions` | candle key, revision, original/corrected values, observed_at, reason; append-only |
| `dataset_manifests` | source, time range, schema, object URI, data/calendar hashes, coverage and cost metadata |
| `calendar_events` | provider, external key, event type, affected currency, impact, scheduled_at, known_at, source_url, revision, status; unique provider/key/revision |
| `source_health` | source ID, last successful refresh, coverage start/end, last error, status |
| `news_items`, `news_analyses` | source/evidence references, published/observed times, content hash, model/prompt/schema versions, validated output, expiry |
| `strategy_versions` | strategy key, version, code hash, parameters, schema, approval state; unique key/version |
| `policy_revisions` | immutable config hash, policy JSON, created_by, activation time; one active revision per account |
| `evaluation_runs` | account, instrument, closed bar, strategy bundle hash, policy hash, mode, snapshot ID, status, deadline; unique evaluation key; separate replay namespace |
| `market_snapshots` | evaluation/decision time, feature/data/calendar/account references, immutable input hash |
| `agent_results` | evaluation, agent name/order/version, status, reason codes, evidence, elapsed_ms; unique evaluation/agent_order |
| `trade_candidates` | evaluation unique, strategy version, side, price reference, SL, TP, volume, score nullable, estimate, expires_at, candidate_hash |
| `approvals` | candidate, actor, decision, approved hash, policy/mode/account, expiry, version; one consumed approval per intent |
| `execution_intents` | candidate unique, approval, account, requested quantity, status, external IDs nullable, request hash, version, timestamps |
| `execution_attempts` | intent, correlation, phase, request/response sanitized payload, retcode, failure class, time; append-only, unique submission attempt for MVP |
| `risk_reservations` | account, intent unique, reserved risk/margin, state, created/released times; only one unresolved entry per account MVP |
| `broker_orders`, `broker_deals` | account + external ticket unique, instrument, intent/position links, quantity, prices, fees, UTC timestamps, raw snapshot reference |
| `positions` | account/external position ID unique, side, volume, SL/TP, ownership, state, version; deal-derived values reconciled |
| `account_snapshots` | account/time, equity, balance, margin, free_margin, currency, freshness/source |
| `risk_periods` | account, period type/start, start equity, external cash flows, breach state, high-water data; unique period key |
| `control_states` | account unique, state, mode, auto flag, version, reason, actor, updated_at |
| `executor_leases` | account unique, owner ID, fencing epoch, heartbeat, validity; no takeover of uncertain submissions before reconciliation |
| `reconciliation_runs`, `incidents` | account, cursor, status, mismatch type, affected entities, severity, resolution/actor |
| `backtest_runs`, `backtest_metrics` | dataset/strategy/policy hashes, seed, status, metrics, cost assumptions, results URI |
| `audit_events` | actor, action, entity, correlation ID, UTC time, sanitized before/after, reason; append-only logical access |
| `outbox_events` | event ID, kind, payload, dedupe key unique, status, attempts, next attempt, delivered_at |
| `idempotency_keys` | caller/operation/key unique, request hash, response reference, expiry; conflict on key reuse with different payload |

Indexes: candles `(instrument_id,timeframe,open_at DESC)`, evaluation `(account_id,created_at DESC)`, agent `(evaluation_id,agent_order)`, candidates `(expires_at)`, intents `(account_id,status)`, deals `(account_id,executed_at)`, events `(scheduled_at,impact)`, outbox `(status,next_attempt_at)` and audit `(correlation_id,created_at)`. Partial unique constraints and transaction locks enforce active intent/reservation limits; migrations test constraints with PostgreSQL, not only SQLite. Use explicit transaction isolation/row lock ordering for account-level risk and execution transitions. External broker calls occur outside open DB transactions; durable `SUBMITTING` state is committed first, and unresolved state prevents concurrent entry.

## 8. API contract (v1)

Prefix `/api/v1`; JSON, UTC ISO 8601, decimal amounts serialized as strings, UUID IDs. Authenticated actor scope, request/correlation ID, consistent errors and cursor pagination. Mutating endpoints require role authorization; state-changing commands accept `Idempotency-Key` and version/expected candidate hash where relevant. Server validates state on every action. Use 409 for conflicting state/version or duplicate key with different body; 422 for invalid input; 403 unauthorized scope; 503 degraded service when appropriate.

| Method | Route | Purpose / permission |
|---|---|---|
| GET | `/health/live`, `/health/ready` | Process liveness and dependency readiness; minimal public details |
| GET | `/status` | Authenticated health, modes and locks |
| GET | `/accounts` | Allowlisted account metadata, never credentials |
| GET | `/instruments` | Canonical/broker symbols and capabilities |
| GET | `/market/candles` | Instrument, timeframe, from/to and cursor |
| GET | `/market/features` | Latest feature evidence and readiness |
| GET | `/calendar/events` | Events and lock windows, provenance |
| GET | `/strategies` | Registry/version and enablement status |
| POST | `/evaluations` | Request bounded evaluation of a valid closed bar; operator; async 202 |
| GET | `/evaluations` | Filter by account, symbol, decision, reason, time |
| GET | `/evaluations/{id}` | Full seven-agent evidence and candidate |
| GET | `/candidates` | Pending/eligible/rejected candidates |
| POST | `/candidates/{id}/approve` | Operator; immutable candidate hash; explicit intent authorization |
| POST | `/candidates/{id}/decline` | Operator; reason and expected version |
| GET | `/execution/intents` | Order lifecycle and reconciliation state |
| GET | `/execution/intents/{id}` | Evidence, broker IDs, attempts and protection status |
| GET | `/positions`, `/deals`, `/orders` | Reconciled account data |
| POST | `/positions/{id}/close-requests` | Operator; managed position and expected state; audited async request |
| POST | `/orders/{id}/cancel-requests` | Operator; supported managed pending residual only |
| GET | `/risk/status` | Account loss/risk budget, reservations and blocks |
| GET | `/policies`, `/policies/{id}` | Immutable policy revisions |
| POST | `/policies` | Admin creates validated revision; does not activate automatically |
| POST | `/policies/{id}/activate` | Admin, explicit reason and current version; paused entries |
| POST | `/controls/pause` | Operator, block new entries |
| POST | `/controls/halt` | Operator, persistent halt |
| POST | `/controls/resume` | Operator, after reconciliation and health checks |
| POST | `/controls/mode` | Admin; demo-only mode and approval; reauth required |
| POST | `/backtests` | Researcher; bounded job with dataset and strategy/config versions |
| GET | `/backtests`, `/backtests/{id}` | Run status and metrics |
| GET | `/backtests/{id}/artifacts` | Authenticated report/export |
| GET | `/analytics/summary` | Mode/time-filtered metrics, sample counts |
| GET | `/audit/events`, `/incidents` | Role-filtered evidence and operational issues |
| POST | `/incidents/{id}/resolve` | Operator/admin with evidence; does not automatically bypass halt |

### 8.1 Gateway HTTP API (first release)

Separate gateway base URL; prefix `/api/v1/mt5`. All paths below are relative to that prefix, except process health `/health/live` and `/health/ready` may be at the service root. Engine API keeps its existing `/api/v1` routes. For a gateway read request, use `mt5:read`; for calculations `mt5:calculate`; reconnect `mt5:admin`; actual execution only a private `mt5:execute` service identity plus verified durable intent. Auth selection is a discovery decision; do not invent a credential store. All ranges and sizes are bounded. Decimal prices/volumes/money as strings, UTC timestamps, stable opaque account references, no raw SDK objects. Phase 1 contract includes simulated commands on a separate fake environment; disabled commands must return a stable denial, never reach MT5.

| Method | Gateway route | Contract / availability |
|---|---|---|
| GET | `/status` | State, generation, account reference, queue summary, readiness, data age; read scope |
| GET | `/terminal` | Sanitized terminal build/connection/capabilities |
| GET | `/account` | Verified account snapshot, balance/equity/margin, demo status and accounting mode |
| GET | `/symbols` | Cursor/limit and bounded search; allowlisted instrument universe |
| GET | `/symbols/{symbol}` | Tick size/value, digits, volume limits, stop/freeze levels, supported modes |
| GET | `/symbols/{symbol}/tick` | Bid, ask, broker time and observed time |
| GET | `/symbols/{symbol}/candles` | timeframe, UTC from/to, bounded limit/cursor, closed-only default |
| GET | `/symbols/{symbol}/ticks` | Optional bounded historical ticks; capability reported |
| GET | `/positions`, `/orders` | Current state; optional allowed symbol/ticket filter |
| GET | `/history/orders`, `/history/deals` | Bounded UTC range and cursor; empty versus failure distinct |
| POST | `/calculations/profit`, `/calculations/margin` | Typed Decimal input and estimated amount in account currency; no writes |
| POST | `/checks/order` | Typed non-submitting broker precheck; read-only capability, never approval |
| POST | `/connection/reconnect-requests` | Admin, idempotency key, reason; 202 with command ID; configured identity only |
| GET | `/commands/{id}` | Authorized actor/service status; accepted, queued, completed, failed, unknown; audit |
| POST | `/commands` | Private authorized executor only; `intent_id`, action and expected version; Phase 8 actual write, simulator-only before then |

Gateway command actions: `SUBMIT_ENTRY`, `CLOSE_MANAGED_POSITION`, `CANCEL_MANAGED_RESIDUAL`. The gateway loads the durable canonical request and checks identity, approval/permission, expected version and risk state; it never accepts arbitrary native method names or caller-supplied unchecked broker parameters. Position modification/trailing stops and pending entry orders are deferred; protection must be verified for supported entry/close lifecycle. A reconnect command is administrative, never a trading command.

Example quote response (illustrative):

```json
{"data":{"symbol":"XAUUSD.m","bid":"2030.15","ask":"2030.25","broker_at":"2026-12-08T10:00:00Z","observed_at":"2026-12-08T10:00:01Z","generation":3,"stale":false},"request_id":"example-request"}
```

Example later-phase command request: `POST /api/v1/mt5/commands` with `Idempotency-Key` header and `{"intent_id":"<uuid>","action":"SUBMIT_ENTRY","expected_version":4}`. HTTP 202 returns `command_id`, `state`, `status_url`; 202 means accepted for processing, not filled. Status reconciles to confirmed broker outcome, or UNKNOWN with no automatic resubmission. Route groups must be disabled or return 403/409 with `EXECUTION_DISABLED` before activation. Error codes: `AUTH_REQUIRED` (401), `SCOPE_DENIED` (403), `ACCOUNT_MISMATCH` (503/locked), `GATEWAY_NOT_READY` (503), `QUEUE_FULL` (429), `DEADLINE_EXCEEDED` (504 for timed-out synchronous read only), `IDEMPOTENCY_CONFLICT` (409), `UNSUPPORTED_SYMBOL` (422), `INVALID_REQUEST` (422), `COMMAND_UNKNOWN` (durable status, not an invitation to retry). Use standard error envelope from §8 and Retry-After for recoverable overload. Never retry a mutation because of HTTP 5xx; query its existing command first.

Gateway acceptance scenarios: **GW-AT-01** concurrent readers prove one upstream call; **02** no per-request initialization and no direct bridge reachability; **03** queue saturation/deadline and fairness; **04** hung read/caller cancellation and fenced recovery; **05** account mismatch rejects readiness and commands; **06** typed schema/time/decimal/empty-error tests; **07** read scope cannot reconnect/write; **08** idempotent command creation/conflicting body/unknown result; **09** restart and unresolved command recovery; **10** real opt-in read-only multi-client smoke; **11** credentials/network isolation and disabled write endpoints; **12** Phase 8 approved command, broker preflight, partial fill/protection and ambiguous send reconciliation. Plan tasks GW-T01–GW-T10 map these cases; no scenario is marked passed.

Example evaluation detail (abbreviated, illustrative):

```json
{
  "evaluation_id": "52fc2c94-32d1-4f20-9bd0-8bbcdfe3157d",
  "mode": "PAPER",
  "instrument": "XAUUSD",
  "timeframe": "M15",
  "decision_at": "2026-12-08T10:00:00Z",
  "status": "REJECTED",
  "reason_code": "MIN_VOLUME_EXCEEDS_RISK",
  "agents": [
    {"order": 1, "name": "clock", "status": "PASS"},
    {"order": 2, "name": "feed", "status": "PASS"},
    {"order": 3, "name": "structure", "status": "PASS"},
    {"order": 4, "name": "setup", "status": "PASS"},
    {"order": 5, "name": "risk", "status": "REJECT", "reason_code": "MIN_VOLUME_EXCEEDS_RISK"},
    {"order": 6, "name": "memory", "status": "SKIPPED"},
    {"order": 7, "name": "final_review", "status": "SKIPPED"}
  ],
  "candidate": null
}
```

Error envelope: `{"error":{"code":"CANDIDATE_EXPIRED","message":"Candidate is no longer eligible","request_id":"..."}}`. Do not expose stack traces, RPC credentials or provider response secrets. Exact full schemas and OpenAPI contract tests are implementation deliverables in PLAN.md.

## 9. Proposed configuration baseline

The following are illustrative demo/research defaults. Confirm broker session metadata, required calendar sources, volume and costs before use. Values in `percent` fields are percentage points: 0.5 means 0.5%, not 50%. Config validation checks units, ranges, modes and coherence. Missing broker-specific spread/margin thresholds disables entries instead of inventing safe limits.

```yaml
version: 1
trading:
  mode: PAPER
  execution_enabled: false
  require_demo_account: true
  account_allowlist: []            # explicitly populate in controlled deployment
  instruments: [XAUUSD]
  symbol_aliases: {XAUUSD: XAUUSD.m}
  entry_timeframe: M15
  confirmation_timeframe: H1
  trend_timeframe: H4
  timezone: UTC
  max_open_positions: 1
  max_unresolved_intents: 1
  require_human_approval: true
  candidate_ttl_seconds: 90
  max_quote_age_seconds: 10
  max_spread_points: null          # required, calibrated by instrument
  max_entry_deviation_points: null # required before demo execution
risk:
  risk_per_trade_percent: 0.5
  max_daily_loss_percent: 1.5
  max_weekly_loss_percent: 4.0
  max_aggregate_stop_risk_percent: 0.5
  max_consecutive_losses: 3
  min_net_reward_risk: 2.0
  min_free_margin_after_trade_percent: null # required before execution
  require_stop_loss: true
  require_take_profit: true
  halt_on_unknown_submission: true
  halt_on_unprotected_position: true
news:
  calendar_required: true
  high_impact_before_minutes: 30
  high_impact_after_minutes: 30
  max_calendar_age_seconds: 3600
  llm_mode: advisory                # disabled | advisory | required_veto
  llm_timeout_seconds: 10
strategy:
  enabled_versions: []             # activate only after validation
  scoring_enabled: false
  minimum_score: 80                 # relevant only with a validated rubric
gateway:
  transport: fake                 # actual MT5 reads require explicit profile
  native_writes_enabled: false     # additional durable gates required in Phase 8
  owner_count: 1                   # invariant, not a scale-out option
  queue_capacity: 128              # provisional, calibrate on actual host
  read_deadline_ms: 5000           # provisional, never implies native cancellation
  history_max_page_size: 1000      # provisional; bound history work
execution:
  allowed_order_types: [MARKET]
  allow_live: false                # must remain false; live mode not implemented
  require_preflight: true
  ambiguous_submission_policy: HALT_AND_RECONCILE
  max_submission_attempts: 1
```

Credentials and tokens belong in secret files or secret manager, never versioned YAML. Policy hashes exclude secret values but include references/identities and all behavior-affecting settings. Parameter changes create new immutable revisions and invalidate outstanding unsubmitted candidates.

## 10. Non-functional requirements

| ID | Requirement | Proposed verification target |
|---|---|---|
| NFR-01 | Safety | Zero broker writes in disabled, paper, backtest, wrong-account, stale, rejected or unapproved manual scenarios; automated failure tests |
| NFR-02 | Durability | All order attempts, approvals, reservations, decisions and control changes durable before external action where applicable |
| NFR-03 | Performance | One-symbol M15 evaluation p95 <= 5 s excluding separately bounded optional LLM call; measure on target host; no missed deadline becomes permission |
| NFR-04 | Reliability | Recover after process/Redis/broker interruption without duplicate submission; reconcile before READY |
| NFR-05 | Security | TLS at external ingress, private bridge, no secrets in logs/repos, least-privilege roles, authenticated mutation and rate limits |
| NFR-06 | Observability | Correlation IDs across evaluation/intent/notifications, structured errors, health, metrics, alert routing |
| NFR-07 | Maintainability | Typed ports, modular domain, tests for each rule and migration, dependency lock, API versioning |
| NFR-08 | Reproducibility | Immutable datasets and policy versions, deterministic seeds and replay evidence |
| NFR-09 | Recovery | Proposed RPO <= 15 min and RTO <= 60 min for single-node demo, verified by restore drills; loss of local intent data always requires broker reconciliation and operator review |
| NFR-10 | Resource limits | Bounded job payloads, page size, backtest period/concurrency, LLM timeout/cost, retention and storage monitoring |
| NFR-11 | Accessibility | Keyboard navigation, clear textual statuses in addition to colors, readable UTC/local time labels |
| NFR-12 | Privacy | Minimize and redact account identifiers, auth and prompt data; configurable evidence retention and access audit |

Targets are proposed engineering SLOs, not measured system capabilities. Default deployment target is one reliable host with a private demo MT5 terminal/bridge. Network failures, broker outages and optional WAN dependencies must degrade safely rather than imply 24/7 execution availability.

## 11. Security, operations and failure behavior

Threat model covers credential leakage, unauthorized control changes, prompt injection, poisoned/stale data, replayed approval, duplicate tasks, stale executor takeover, broker/account mismatch, external trades and compromised notifications. Apply dependency scanning and secret detection, pinned images/versions, role separation, secure password/OIDC policy, rate limiting, protected approval endpoints, audit, and restricted network egress. A single-owner deployment still requires authentication. Configure CORS allowlist and CSRF defense if cookie-based auth is chosen. Do not expose raw terminal bridge/VNC, DB or Redis externally.

| Failure | Expected behavior |
|---|---|
| DB unavailable | Stop new entries; no broker calls without durable intent and risk state; alert via independent monitoring |
| Redis/worker unavailable | No unsafe entry; durable intent and locks remain; restart idempotent jobs |
| Broker disconnect / timeout before submit | Reject/expire candidate, refresh and reconcile |
| Broker response lost after possible submit | UNKNOWN, retain reservation, halt and reconcile; no blind retries |
| Calendar required data missing | NEWS/CALENDAR veto; show coverage and error |
| LLM timeout or invalid output | Advisory unavailable or required-mode veto; deterministic locks unchanged |
| Quote or candle gap/staleness | Reject; backfill and validate |
| Broker stop missing | Urgent incident; block entries; confirm existing protection or operator-authorized action |
| Duplicate or conflicting trade | Halt if ownership/risk unknown; reconcile, never close external positions automatically |
| Clock drift | Health degradation; reject entries until corrected |
| Disk/backups unhealthy | Alert; halt if durable audit/intent writes unsafe |
| Telegram delivery fails | Retry notification through outbox; never resubmit broker order |

Metrics: evaluation count/duration/status by agent and reason, feed age, calendar coverage age, broker connectivity, position reconciliation mismatch, intent age/unknown count, open and reserved risk, account equity/drawdown, fill slippage, queue lag, outbox failures, LLM cost/latency, storage/backups. Avoid high-cardinality IDs in Prometheus labels; put them in structured logs. Logs use UTC, correlation ID, entity ID and sanitized reason, never secrets.

Retention proposal: market data/research manifests according to storage budget (at least enough for intended tests); keep demo execution/decision/audit history at least one year if permitted by data licenses; raw news text only as licensed and necessary; compact metrics 90 days; configure operator-reviewed retention and verified backups. Backups encrypted, restore drills isolated, recovery never automatically reenables trading.

## 12. Analytics definitions

| Metric | Definition / caveat |
|---|---|
| Net P&L | Realized trade P&L less costs, plus separately reported floating P&L; avoid subtracting costs already included |
| Win rate | Positive net closed round trips / all closed round trips; breakeven included in denominator; show count |
| Profit factor | Sum positive net round-trip results / abs(sum negative net results); undefined if no losses; show gross totals |
| Expectancy | Mean net closed round-trip P&L; also report in initial risk units (R) with valid risk denominators |
| Max drawdown | Maximum peak-to-trough equity decline in currency and percent; includes open-position equity path where sampled |
| Return | Time-weighted or cash-flow-adjusted return with method labeled; never mix external deposits into strategy profit |
| Sharpe / Sortino | Use explicitly sampled periodic net returns and documented risk-free/target and annualization assumptions; undefined for zero denominator or insufficient sample |
| Rejection rate | Rejected evaluations / terminal evaluations; separately show NO_SETUP and ERROR rather than hiding them |
| Approval / fill rate | Approved evaluations / evaluations; fills / submitted intents, partials reported separately |
| Slippage | Signed adverse price difference between reference and confirmed fill, normalized to ticks and money |
| Exposure and costs | Time in market, reserved/open risk, margin, commission, spread and financing assumptions |

Backtest, paper and demo metrics are separate series; never imply backtest results are actual returns. Report confidence intervals or resampling analysis for research metrics where appropriate, with dependence caveats. Never force a trade to meet a frequency or sample target.

## 13. Testing and acceptance

| Test ID | Scenario | Expected |
|---|---|---|
| AT-01 | Forming M15/H4 candle exists | Excluded from decision until closed and available |
| AT-02 | Missing expected candle or stale quote | Feed rejects; no execution intent |
| AT-03 | High-impact scheduled event window or stale calendar | Clock rejects; no entry |
| AT-04 | LLM returns order instruction or invalid schema | No broker access; reject output; appropriate advisory/required behavior |
| AT-05 | One agent veto/exception | Pipeline stops; later steps skipped, evidence durable |
| AT-06 | Broker min volume exceeds budget | Reject; no rounding up |
| AT-07 | Daily loss with open floating loss or external cash flow | Correct baseline/breach, no new entry |
| AT-08 | Repeat scheduler or approval request | One evaluation/candidate/intent; same idempotent response |
| AT-09 | Candidate expires or policy changes after approval | Preflight rejects; no broker call |
| AT-10 | Concurrent account intents | Serialized; exposure limits hold; at most one unresolved entry |
| AT-11 | `order_check` fails | Reject; no send |
| AT-12 | `order_send` timeout after possible fill | UNKNOWN, halt, reconcile; no second send |
| AT-13 | Crash after SUBMITTING commit or broker reply before persistence | Reconcile before entry; no blind resend |
| AT-14 | Partial fill, residual canceled | Actual filled quantity and remaining risk accurately represented |
| AT-15 | Wrong/live/unknown terminal account | No order write; persistent halt/alert |
| AT-16 | Broker order exists without stop | Alert, pause, verified protection/remediation workflow |
| AT-17 | Backtest future candle/news or both SL/TP in same bar | No look-ahead; conservative fill rule; evidence reported |
| AT-18 | Redis outage / duplicate worker event | Durable locks and intents preserved; no duplicate broker write |
| AT-19 | Telegram fails | Notification retries only; trading state unchanged |
| AT-20 | Pause while position open | New entry denied; monitoring and protective actions still possible |
| AT-21 | Unauthorized API mutation / tampered candidate hash | 401/403/409; audited as appropriate; no execution |
| AT-22 | DST change, day/week rollover, restart | Correct UTC conversion and durable risk baselines |
| AT-23 | Backup restore | Isolated recovery; reconcile all broker state before explicit resume |
| AT-24 | Repeated backtest on frozen inputs | Equivalent deterministic decisions and metrics |
| AT-25 | Strategy fails research gate | Remains disabled; demo auto not activated |
| AT-26 | External/manual position detected | New entries blocked pending ownership/risk resolution |
| AT-27 | Redis loss, stale executor lease, delayed response | No competing submission; halt/reconcile uncertain outcome |

Release acceptance: all P0 applicable requirements and safety tests pass; no unresolved high-severity security/reconciliation defects; migrations and recovery drills verified; complete operator runbook; strategy research evidence reviewed; demo account and broker constraints verified. If research fails, release may be read-only/paper-capable but demo automation remains disabled and the release notes must state that limitation.

## 14. Risks, dependencies and owner decisions

| Item | Mitigation / decision needed |
|---|---|
| Unknown broker minimum lot and cost constraints | Capture actual demo metadata; tiny accounts may be unable to trade under the test risk limit |
| MT5 bridge compatibility and account type | Spike on actual environment, pin client/server versions, verify authorized demo account and accounting mode |
| Historical coverage and revisions | Select licensed dataset/calendar source; manifest limitations; no fabricated news-filter backtests |
| LLM service reliability/cost and data rights | Approve provider, budget, terms and data retention; advisory-only default |
| Strategy quality and sample adequacy | Pre-register hypotheses and research gate; retain failed experiments; do not tune final holdout |
| Network and power reliability | Local durable DB preferred for execution; health checks, alerts and safe degradation |
| External/manual orders | Dedicated demo account or strict halt on foreign exposure |
| Deployment budget and auth | Owner selects host, secrets, identity provider, storage and monitoring budget before deployment |
| Spread, deviation and margin thresholds | Owner/researcher calibrates from broker metadata and observed demo distributions before enabling execution |
| Legal/data licensing | Verify broker terms, market data and news usage rights, and applicable requirements before any commercial or live expansion |

### Decision log (initial proposal)

- D-01: Keep modular monolith; isolate MT5 gateway owner and execution coordinator processes. Reason: one upstream session and clear safety boundary.
- D-02: Demo-only with manual approval default. Reason: previous FoxBot scope and unvalidated strategy behavior.
- D-03: PostgreSQL durable authority; Redis disposable. Reason: reliable risk, intent and audit persistence.
- D-04: Seven ordered agents; deterministic rules own safety, LLM can only advise/restrict.
- D-05: Start one symbol and one baseline strategy; promote only after evidence.
- D-06: Backtesting precedes demo writes; early MT5 work is read-only and simulation-based.
- D-07: Use actual broker metadata; do not assume contract size, filling modes, risk thresholds or exact performance.
- D-08: API-first MT5 Gateway, one exclusive owner/session, concurrent HTTP clients, serialized upstream operations. Owner-requested architecture; actual compatibility pending.
- D-09: Greenfield foxbot-engine; legacy FoxBot reference only.
- D-10: Route applicable Codex skills by actual manifest name and verified availability; adapt cross-project conventions.

## 15. Release roadmap

| Release | Outcome |
|---|---|
| v0.1.0 | API-first MT5 Gateway (G1A), then foundation and closed-bar ingestion (G1); read-only actual terminal, simulated command contract |
| v0.2.0 | Quant feature engine, time-aligned snapshots |
| v0.3.0 | Versioned baseline strategy, deterministic setup rules |
| v0.4.0 | Required calendar filter and optional LLM intelligence |
| v0.5.0 | Seven-agent orchestration, evidence and decision API |
| v0.6.0 | Risk sizing, approval, persistent controls and intent model |
| v0.7.0 | Backtesting, simulation, research validation and failure injection |
| v0.8.0 | Isolated demo execution and reconciliation; gated manual mode |
| v0.9.0 | Dashboard, alerts, operations and forward demo testing |
| v1.0.0 | Validated demo release with evidence and runbooks; auto remains optional and gated |

See [PLAN.md](PLAN.md) for tasks, dependencies, tests, migration sequencing and completion gates.

## 16. Technical references

Official references consulted for MT5 interfaces and economic calendar behavior; they do not validate the proposed FoxBot strategy or returns.

- R1 — MetaTrader 5 Python integration: https://www.mql5.com/en/docs/python_metatrader5
- R2 — MT5 bar data and UTC: https://www.mql5.com/en/docs/python_metatrader5/mt5copyratesfrom_py and current bar indexing: https://www.mql5.com/en/docs/python_metatrader5/mt5copyratesfrompos_py
- R3 — MT5 order profit estimation: https://www.mql5.com/en/docs/python_metatrader5/mt5ordercalcprofit_py
- R4 — MT5 order precheck: https://www.mql5.com/en/docs/python_metatrader5/mt5ordercheck_py
- R5 — MT5 order submission: https://www.mql5.com/en/docs/python_metatrader5/mt5ordersend_py
- R6 — BLS CPI releases: https://www.bls.gov/schedule/news_release/cpi.htm
- R7 — BLS release calendar: https://www.bls.gov/schedule/ (calendar times may be Eastern Time; normalize explicitly)
- R8 — Federal Reserve calendar (proposed additional official source): https://www.federalreserve.gov/newsevents/calendar.htm
- R9 — MT5 deal history: https://www.mql5.com/en/docs/python_metatrader5/mt5historydealsget_py

Additional gateway references (technical interface documentation, not evidence of this installation):

- R10 — MT5 session establishment/shutdown: https://www.mql5.com/en/docs/python_metatrader5/mt5initialize_py and https://www.mql5.com/en/docs/python_metatrader5/mt5shutdown_py
- R11 — mt5linux project (Wine/RPyC bridge): https://github.com/lucas-campagna/mt5linux ; exact supported image, server and client versions must be tested and locked.
- R12 — Codex skills/workflow guidance: https://developers.openai.com/cookbook/examples/codex/iterating-development-workflows-with-codex ; the uploaded skill manifests are the source for project-specific skill routing in AGENTS.md.

**Revision 2.0 owner decisions and limits:** new repository; gateway first; one shared terminal session; multiple authenticated HTTP consumers; use uploaded Codex skills. Implementation details such as queue sizes, worker model, auth, deployment, actual API latency and bridge compatibility are proposed, not verified. Default PAPER/no writes and all existing risk, research and release gates are retained.

**End of PRD.**
