<!-- agent-context-pack:v1 -->
# AGENTS.md

Entry point for AI agents and contributors. Read this first; open other files only when a branch below applies.

## Identity

- **Project:** streaming-copilot-ui
- Next.js and FastAPI copilot with durable conversation history and typed NDJSON streaming over PostgreSQL.
- Source roots: `apps/`, `services/`, `scripts/`, `contracts/`.
- Tests and committed evidence are the behavioral contract; planned paths are not treated as implemented.

## Working Rule

Treat `docs/architecture.md` as the current map. Open source only for the specific change; use the module map before broader discovery.

## Read by Branch

| Branch | Read |
|---|---|
| Any implementation or status change | `docs/agent-rules.md` first |
| Changing a flow, state model, or invariant | `docs/architecture.md` |
| New capability or changed requirement | `docs/requirements.md` and its change protocol |
| Why a constraint exists | `docs/decisions.md` |

## Module Map

| Path | Owns |
|---|---|
| `apps/web/app/layout.tsx`, `apps/web/app/page.tsx`, `apps/web/next-env.d.ts`, `apps/web/next.config.ts` | related source areas responsibilities: layout, page, next-env.d |
| `apps/web/tests/contracts.test.ts`, `apps/web/tests/shell.test.tsx`, `apps/web/vitest.config.ts`, `contracts/tests/test_fixtures.py` | related source areas responsibilities: contracts.test, shell.test, vitest.config |
| `scripts/smoke.py`, `services/api/alembic/env.py`, `services/api/alembic/versions/0001_conversations.py`, `services/api/alembic/versions/0002_messages_pagination_index.py` | related source areas responsibilities: smoke, env, 0001-conversations |
| `services/api/app/api/auth.py`, `services/api/app/api/conversations.py`, `services/api/app/api/errors.py`, `services/api/app/api/health.py` | services/api/app/api responsibilities: auth, conversations, errors |
| `services/api/app/chat/conversations.py`, `services/api/app/main.py`, `services/api/app/persistence/conversations.py`, `services/api/app/persistence/models.py` | related source areas responsibilities: conversations, main, conversations |
| `services/api/app/persistence/session.py`, `services/api/app/settings.py`, `services/api/tests/test_conversations.py`, `services/api/tests/test_health.py` | related source areas responsibilities: session, settings, test-conversations |
| `services/api/tests/test_settings.py` | services/api/tests responsibilities: test-settings |
| `scripts/check_docs.py` | Context-pack drift check used by `make docs-check` and CI |

## Conventions (Non-Obvious Only)

- Write the failing behavior check before non-trivial implementation.
- Preserve project status gates and evidence rules in `docs/agent-rules.md`.
- Keep dependencies minimal; record hard-to-reverse additions in `docs/decisions.md`.
- Update code and its affected context docs together.

## Verify Ladder

```bash
python scripts/check_docs.py
make docs-check
```
