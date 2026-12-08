# Phase 0 discovery · 2026-12-08

## Workspace and tools

The initial Prowl overview indexed four Markdown files and found zero application entry points. The directory had project specifications and agent tooling. Python package metadata, source, tests, migrations, deployment configuration and a dependency lock were absent. The bootstrap adds a dependency-free uv workspace for Python 3.12. The host is Linux and uv lists CPython 3.12.16. The project has no release evidence.

Git status exited 128 and Prowl WIP exited 1. The managed workspace exposes an empty read-only .git directory. Git init -b main failed while creating hooks. Branch, history, remote, history secret review and merge state are unverified.

Selected skill manifests were ~/.agents/skills/prowl/skills/code-search/SKILL.md and ~/.agents/skills/prowl-change-safety/SKILL.md. The catalog also lists duplicate Prowl search, change-safety, issue-resolution, durable-knowledge and PR-review names. We used one manifest per selected skill. Installed tools reported Prowl v0.17.2, rtk 0.44.2, gh 2.105.0 and uv 0.13.6.

## Legacy compatibility

The adjacent foxbot-bkup contains the bot 0.1.0 project. Its README documents Telegram monitoring, an HTTP API and manual MT5 orders. Its lockfile pins mt5linux 1.1.1 and RPyC 6.0.2. These are historical dependency references. The running bridge and terminal versions remain unknown.

The legacy src/bot/services/mt5.py combines connect/disconnect, account and market reads, calculations and close_position. Its _eval helper and dictionary results need review before reuse. The new gateway requires typed operations and exclusive serialized ownership. The legacy tests/test_mt5_service.py and tests/test_telegram_worker.py are potential contract references. No legacy code was copied or executed. Preserve the Telegram workflow in its own project. Any future intake needs an untrusted observation adapter. Ownership, licensing, data rights, alias resolution, bridge authentication and order lifecycle evidence remain open.

## Gateway environment and test limits

The owner reported unreliable simultaneous Linux MT5 connections. We have no captured error, timing trace or verified cause. This workspace defines no terminal/account binding, deployed owner, private endpoint or network isolation evidence. Account class, identity, server, accounting mode and XAUUSD alias are unverified. No broker connection was attempted.

Use fake transport for initial gateway work. A real read-only spike needs explicit owner authorization, an isolated demo terminal, verified private bridge access, a fenced single owner, scoped credentials and a read-only test plan. Record sanitized account classification, symbol metadata, timestamps, versions and failures. Broker submission remains disabled.

## Local backlog

| Tasks | Outstanding evidence |
| --- | --- |
| DISC-001–004 | Initialize Git in a writable checkout, review history and source/data rights, finish the legacy adapter and fixture audit. |
| DISC-005–009 | Specify fake read contracts and collect authorized read-only compatibility evidence when available. |
| DISC-010–012 | Record the gateway and foundation ADRs, owner policy decisions and research protocol. |
| DISC-013–014 | Carry this tool and gateway inventory forward for review. |
| G0 → G1A | Verify G0, then implement and test the fake gateway under concurrent HTTP load. |

G0 remains open. The workspace bootstrap exercises Python environment setup only.
