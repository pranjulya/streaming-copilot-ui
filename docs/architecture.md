# Architecture

> Verified against `8a9cfaf` (2026-10-14). Update in the same commit as any flow, state, or invariant change.

## 1. Shape

Next.js and FastAPI copilot with durable conversation history and typed NDJSON streaming over PostgreSQL.

## 2. Component Map

| Component | Responsibility |
|---|---|
| `apps/` | Source area; see `AGENTS.md` for literal files |
| `services/` | Source area; see `AGENTS.md` for literal files |
| `scripts/` | Source area; see `AGENTS.md` for literal files |
| `contracts/` | Source area; see `AGENTS.md` for literal files |

Detailed project design remains in the existing HLD, LLD, ADR, operations, and evaluation documents. This file is the short routing map, not a duplicate specification.

## 3. Invariants

| ID | Invariant | Enforced in |
|---|---|---|
| I1 | Every conversation operation is scoped to the authenticated user; missing or foreign resources return 404. | Source and tests mapped in `AGENTS.md` |
| I2 | Only one generation run is active per conversation and ownership is lease-based. | Source and tests mapped in `AGENTS.md` |
| I3 | Model output is sanitized data; prompts and responses never enter logs. | Source and tests mapped in `AGENTS.md` |

## 4. State & Persistence Models

See the mapped source modules and existing detailed design documents for schemas, stores, and lifecycle state.

## 5. Error Map

| Failure Case | Internal Handling | Client/Operator Result |
|---|---|---|
| Invalid or untrusted input | Validate at the boundary before state mutation | Typed rejection without internal detail |
| Required dependency unavailable | Preserve durable state and fail explicitly | Retryable/unavailable outcome; never fabricated success |
| Invariant violation | Stop the transition and retain evidence | Deterministic failure visible to tests and operators |
