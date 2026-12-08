# FoxBot Engine

**API-first MetaTrader 5 gateway and multi-agent quantitative trading engine.**

![Status](https://img.shields.io/badge/status-planning-orange)
![Python](https://img.shields.io/badge/Python-3.12%2B-blue)
![License](https://img.shields.io/badge/license-proprietary-lightgrey)
![Execution](https://img.shields.io/badge/execution-paper%20only-blue)

FoxBot Engine is a new, independent Python project designed to provide reliable, centralized access to MetaTrader 5 (MT5) from Linux and to develop into an auditable quantitative trading platform. It combines market data, deterministic strategies, risk controls, optional AI-assisted market intelligence and controlled execution.

The first deliverable is **an independently runnable MT5 Gateway API**, not an automated trading strategy. Multiple HTTP clients should be able to use the same terminal without establishing competing upstream MT5 sessions.

> **Development status:** Greenfield specification. The gateway, engine, tests, deployment and trading strategies are planned, not represented as implemented or verified. The default mode is `PAPER`; real broker writes are disabled. The target release is a validated demo release, not a live trading product.

## Table of contents

- [Architecture](#architecture)
- [Gateway API](#gateway-api)
- [Technology stack](#technology-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Development and testing](#development-and-testing)
- [Roadmap](#roadmap)
- [Documentation](#documentation)
- [Safety and security](#safety-and-security)
- [Contributing](#contributing)
- [License](#license)

## Architecture

### MT5 gateway (first milestone)

```mermaid
flowchart TD
    A[Trading engine] --> G[FastAPI MT5 gateway]
    B[Dashboard] --> G
    C[Telegram integration] --> G
    D[Authorized external clients] --> G
    G --> Q[Bounded request queue]
    Q --> O[Exclusive connection owner]
    O --> T[Transport adapter]
    T --> F[Fake MT5 transport]
    T --> R[Private MT5 bridge: mt5linux / RPyC]
    R --> M[MT5 terminal on Linux / Wine]
    G --> P[(PostgreSQL: command and audit state)]
```

The gateway accepts concurrent authenticated HTTP requests while serializing upstream SDK operations through a bounded queue. Exactly one owner may initialize and use a session for the configured terminal/account. No dashboard, worker, strategy or external service may connect directly to the bridge.

The gateway is designed to provide:

- Persistent connection lifecycle, state, generation, identity checks and fenced recovery.
- Terminal, account, instrument, quote, candle, tick, position, order and history queries.
- Typed profit and margin calculations and non-submitting order prechecks.
- Scoped authentication, request limits, deadlines, sanitized errors and structured audit logs.
- Durable command status and idempotency, with actual broker writes disabled in the initial milestone.
- Fake transport for local development and CI; explicitly authorized demo read-only integration later.

Never open a replacement connection merely because a caller timed out. A blocked native call must be fenced and the old owner proven unable to access MT5 before replacement. Ambiguous broker submissions must be reconciled, not automatically repeated.

### Quantitative trading engine (later milestones)

```text
Market data -> validated snapshots -> quantitative features -> strategy candidates
    -> Clock Agent -> Feed Agent -> Structure Agent -> Setup Agent
    -> Risk & Size Agent -> Memory Agent -> Final Review Agent
    -> durable risk admission and approval -> paper/demo execution -> reconciliation
```

The engine follows the principle **filtering, not predicting**. An opportunity is rejected if required conditions are not satisfied. Quantitative calculations and hard risk controls remain deterministic. Optional LLM intelligence may provide context or recommend additional restrictions; it cannot authorize trades or override safety rules.

## Gateway API

The following endpoints are the proposed contract in [PRD.md](PRD.md), not a claim of running services. The gateway has a separate base URL and the prefix `/api/v1/mt5`.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/v1/mt5/status` | Gateway state, generation and readiness |
| GET | `/api/v1/mt5/terminal` | Sanitized terminal information |
| GET | `/api/v1/mt5/account` | Account snapshot |
| GET | `/api/v1/mt5/symbols` | Available allowlisted instruments |
| GET | `/api/v1/mt5/symbols/{symbol}` | Instrument metadata |
| GET | `/api/v1/mt5/symbols/{symbol}/tick` | Latest quote |
| GET | `/api/v1/mt5/symbols/{symbol}/candles` | Bounded candle history |
| GET | `/api/v1/mt5/symbols/{symbol}/ticks` | Bounded historical ticks, if supported |
| GET | `/api/v1/mt5/positions` | Current positions |
| GET | `/api/v1/mt5/orders` | Current orders |
| GET | `/api/v1/mt5/history/orders` | Order history |
| GET | `/api/v1/mt5/history/deals` | Deal history |
| POST | `/api/v1/mt5/calculations/profit` | Estimate profit without submitting |
| POST | `/api/v1/mt5/calculations/margin` | Estimate margin without submitting |
| POST | `/api/v1/mt5/checks/order` | Non-submitting broker precheck |
| POST | `/api/v1/mt5/connection/reconnect-requests` | Audited reconnect of configured identity |
| GET | `/api/v1/mt5/commands/{id}` | Durable command status |
| POST | `/api/v1/mt5/commands` | Private execution interface; fake-only or disabled until execution gates pass |

Gateway permission scopes are `mt5:read`, `mt5:calculate`, `mt5:admin` and a restricted private `mt5:execute` identity. Final authentication mechanisms are selected during discovery. Health paths and error schemas must match the implemented OpenAPI contract.

### Example request (after gateway implementation)

```bash
# Use an authorized local read credential. Never commit its value.
# Assumes bearer authentication is selected during discovery.
curl --fail-with-body \
  -H "Authorization: Bearer ${MT5_GATEWAY_TOKEN:?set a read-scoped token}" \
  http://127.0.0.1:8001/api/v1/mt5/status
```

After the server is implemented and running, the development OpenAPI interface should be available at `http://127.0.0.1:8001/docs` if enabled. Do not expose development documentation or the native bridge publicly.

## Technology stack

| Area | Planned technology |
| --- | --- |
| Runtime | Python 3.12+; confirm bridge compatibility |
| Dependency management | uv and committed lockfile |
| HTTP API | FastAPI, Pydantic, Uvicorn |
| Persistence | PostgreSQL, SQLAlchemy 2.0, Alembic |
| Background jobs | Redis and Celery where justified |
| Broker | MT5, private mt5linux/RPyC adapter or validated alternative |
| Quantitative analysis | NumPy, Pandas, SciPy and validated indicator implementations |
| Intelligence | Optional LLM provider and licensed economic calendar sources |
| Quality | Ruff, Pyright, pytest |
| Deployment | Docker Compose, private networks, one gateway owner |
| Observability | Structured logs, metrics; Prometheus/Grafana later |
| Operator UI | React and TypeScript later |

Dependencies and precise versions are subject to Phase 0 compatibility and licensing checks. Do not install the entire future stack before it is required.

## Project structure

Planned layout; implementation must follow the contracts in [PLAN.md](PLAN.md).

```text
foxbot-engine/
├── AGENTS.md
├── PLAN.md
├── PRD.md
├── PROJECT_CONTEXT.md
├── README.md
├── LICENSE
├── CHANGELOG.md
├── pyproject.toml
├── uv.lock
├── .env.example
├── compose.yaml
├── Dockerfile
├── alembic.ini
├── configs/
├── docs/
├── migrations/
├── scripts/
├── src/
│   └── foxbot/
│       ├── main.py
│       ├── gateway/
│       │   ├── main.py
│       │   ├── settings.py
│       │   ├── schemas.py
│       │   ├── routers.py
│       │   ├── services.py
│       │   ├── transport.py
│       │   ├── owner.py
│       │   ├── lifecycle.py
│       │   ├── commands.py
│       │   ├── auth.py
│       │   └── metrics.py
│       ├── config/
│       ├── domain/
│       ├── application/
│       ├── market/
│       ├── quant/
│       ├── strategies/
│       ├── agents/
│       └── ...
└── tests/
```

## Getting started

### Prerequisites

- Git and uv.
- Python 3.12 or a compatible version established during discovery.
- Docker Engine and Docker Compose v2 for isolated services.
- PostgreSQL/Redis for applicable integration tests.
- MT5 terminal and a compatible bridge only for the explicitly authorized real-read profile. Fake transport must not require Wine, an account or broker credentials.

### 1. Start a greenfield repository

If you have already initialized the repository, skip initialization and inspect the existing files instead.

```bash
mkdir -p foxbot-engine
cd foxbot-engine
git init
```

Place the six supplied Markdown/license files at the repository root. The Python package is planned as `src/foxbot/`; let Phase 0 configure the package correctly rather than create a conflicting `foxbot_engine` import layout.

Start Codex and instruct it to read the four engineering documents, discover the installed skills, complete Phase 0, then implement G1A using a fake MT5 transport. Do not mark tasks complete without evidence.

### 2. Local development (after scaffolding)

These are intended commands from PLAN.md. They become runnable only once the corresponding files, services, settings and dependency groups are implemented.

```bash
uv sync --locked --group dev
cp .env.example .env
```

Review `.env` and confirm `PAPER`, fake transport and disabled execution before launching any process. Never overwrite an existing environment file containing private settings; skip the copy if it already exists.

Use the planned fake Compose profile:

```bash
docker compose --profile fake up --build
```

Alternatively, after implementing the host development workflow, start isolated dependencies and run the gateway locally:

```bash
docker compose up -d postgres redis
uv run alembic upgrade head
uv run uvicorn foxbot.gateway.main:app \
  --host 127.0.0.1 --port 8001 --workers 1
```

Use one gateway process/worker per configured terminal/account. Do not enable auto-reload or start the local process while a Compose gateway already owns the same terminal. Actual service names and setup must be verified during development.

## Configuration

Proposed configuration names (see PLAN.md for the complete contract):

| Setting | Purpose |
| --- | --- |
| `FOXBOT_ENV` | Validated environment identifier |
| `FOXBOT_POLICY_PATH` | Versioned operating policy |
| `DATABASE_URL` | PostgreSQL connection |
| `REDIS_URL` | Private cache/queue connection |
| `MT5_GATEWAY_URL` | Engine-to-gateway HTTP URL |
| `MT5_GATEWAY_TOKEN` | Scoped client secret or selected equivalent |
| `MT5_GATEWAY_TRANSPORT` | Fake by default; verified MT5 transport by opt-in |
| `MT5_GATEWAY_QUEUE_CAPACITY` | Bounded request capacity |
| `MT5_GATEWAY_DEADLINE_MS` | Validated operation deadline |
| `MT5_HOST`, `MT5_PORT` | Gateway-only private bridge address |
| `MT5_ACCOUNT`, `MT5_SERVER`, `MT5_PASSWORD` | Gateway-only account configuration and secret |
| `LOG_LEVEL` | Sanitized structured logging verbosity |

Keep credentials outside source control. `.env.example` contains placeholders only. No flag, environment label or README instruction grants permission to submit a real order. Account identity, allowlist, risk policy, approval and execution gates must be checked at runtime.

## Development and testing

When the tooling is configured, run from the repository root:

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

Default tests and CI use fake transport, mocks and isolated test services. Real demo smoke tests are opt-in and separate. Initial gateway acceptance requires concurrency tests proving at most one active upstream operation, overload handling, permission checks, safe timeout/cancellation behavior, recovery fencing, durable command state, and disabled actual writes.

### Coding agents and skills

Follow [AGENTS.md](AGENTS.md) for engineering rules and exact skill routing. The owner-supplied Codex skills include `$code-search`, `$prowl-change-safety`, `$schema-implementation`, `$service-implementation`, `$api-implementation`, `$alembic-migration`, `$test-implementation`, `$git-commit`, `$issue-resolution`, `$prowl-pr-review` and `$prowl-durable-knowledge`.

Discover actual installed manifests and use only the relevant skills. Adapt reusable patterns to FoxBot instead of importing another project's paths, domain models or transaction rules. Missing skills/tools are recorded as limitations, not treated as completed checks.

## Roadmap

| Milestone | Planned deliverable |
| --- | --- |
| Phase 0 | Discovery, package structure, compatibility and tooling |
| Phase 1A / G1A | Independently runnable MT5 Gateway API, fake-first |
| v0.1.0 | Market data ingestion and foundation |
| v0.2.0 | Quantitative analysis |
| v0.3.0 | Versioned strategies |
| v0.4.0 | News intelligence and optional AI |
| v0.5.0 | Seven-agent validation pipeline |
| v0.6.0 | Risk and approvals |
| v0.7.0 | Cost-aware backtesting and paper validation |
| v0.8.0 | Explicitly authorized MT5 demo execution |
| v0.9.0 | Operator dashboard and monitoring |
| v1.0.0 | Validated demo release |

Version tags are not execution permissions. See the dependency gates and acceptance criteria in PLAN.md. No milestone is marked complete by this README.

## Documentation

| Document | Purpose |
| --- | --- |
| [PRD.md](PRD.md) | Authoritative product requirements and acceptance criteria |
| [PLAN.md](PLAN.md) | Implementation phases, tasks and release gates |
| [AGENTS.md](AGENTS.md) | Coding-agent rules, conventions and skill routing |
| [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) | Project history, decisions, assumptions and verified status |
| [LICENSE](LICENSE) | Repository copyright and usage terms |

## Safety and security

- Keep execution disabled by default and use simulation before any authorized demo activity.
- Use a private bridge network; expose only authenticated, appropriately protected API interfaces.
- Enforce hard risk limits, deterministic validation, durable approvals and broker-aware checks.
- Never blindly retry a broker mutation; reconcile uncertain outcomes first.
- Keep API keys, account identifiers, broker credentials and raw sensitive responses out of logs and Git.
- Verify broker terms, data licenses, third-party software rights and applicable obligations before any distribution or expansion.
- Record outages, rejected opportunities, connection generation, decisions and command outcomes in controlled audit records.

FoxBot is a research and engineering project, not financial advice. Backtested results do not guarantee future results. Real-money execution is outside the initial release scope.

## Contributing

This repository is intended for private, authorized development. Read the four engineering documents before changing code. Use focused branches, conventional commits, applicable tests and reviewed pull requests. Update PLAN.md only with verified progress and PROJECT_CONTEXT.md with durable decisions or unresolved blockers. Preserve legacy FoxBot unchanged; review ownership and compatibility before reusing any code.

Do not submit live broker credentials or private account data in issues, pull requests or test fixtures. Report security issues privately to the project owner.

## License

Copyright (c) 2026 Ali Abdullah Nasiri. All rights reserved.

FoxBot Engine is proprietary by default. See [LICENSE](LICENSE). Third-party components remain subject to their own licenses. Confirm ownership and licensing before incorporating or distributing code from other repositories or providers.
