# Requirements

This register tracks behavior obligations and the formal change protocol.

## Requirement Register

| ID | Requirement | Source of Truth | Tests | Status |
|---|---|---|---|---|
| R1 | Every conversation operation is scoped to the authenticated user; missing or foreign resources return 404. | `apps/web/app/layout.tsx` and `docs/architecture.md` | Phase verification evidence | done |
| R2 | Only one generation run is active per conversation and ownership is lease-based. | `apps/web/app/layout.tsx` and `docs/architecture.md` | Phase verification evidence | done |
| R3 | Model output is sanitized data; prompts and responses never enter logs. | `apps/web/app/layout.tsx` and `docs/architecture.md` | Phase verification evidence | done |

## Out of Scope

- Capabilities not present in source or approved project plans.
- Provider, infrastructure, publication, or spending changes without explicit authorization.
- Claims of measured behavior without committed evidence.

## Change Protocol

1. Update or append the requirement row; never reuse retired IDs.
2. Update `docs/architecture.md` when flows, state, or invariants change.
3. Update public contracts and tests together.
4. Record hard-to-reverse trade-offs in `docs/decisions.md`.
5. Run `make docs-check` and the project verify command.
6. Commit code and affected documentation together.
