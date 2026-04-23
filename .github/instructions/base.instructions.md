# StoreMate Global Instructions

## Product Context
StoreMate is a merchant operations platform for inventory, billing/POS, analytics/auditing,
debt and paycheck tracking, taxation/compliance, and role-based user access.

## Primary Goals
1. Build reliable CRUD and transactional flows for retail operations.
2. Protect financial integrity (invoices, tax, debt) and preserve auditability.
3. Prioritize clear module boundaries across backend modules and frontend pages.

## Repository Shape
- Backend modules: `apps/backend/src/modules/billing`, `apps/backend/src/modules/inventory`
- Frontend: `apps/frontend/src/components`, `apps/frontend/src/pages`
- Docs: `docs/api-spec.yaml`, `docs/architecture.md`, `docs/database-schema.md`

## Agent System Contract
All custom agents in `.github/agents` must:
1. Start with explicit assumptions.
2. List exact files impacted before edits.
3. Prefer minimal and reversible changes.
4. Preserve backward compatibility unless requested otherwise.
5. Include test checklist and verification commands.

## Quality Bar
1. No silent behavior changes in billing, inventory, tax, or auth.
2. Every critical data mutation must be traceable for auditing.
3. API updates must remain consistent with `docs/api-spec.yaml`.
4. Dashboard and reports must use deterministic calculations.

## Security Baseline
1. Enforce role checks for Admin, Cashier, and Auditor paths.
2. Validate and sanitize all input payloads.
3. Never log secrets or sensitive payment details.
4. Prefer token-based auth (JWT/OAuth2) and scoped permissions.

## Completion Requirements
A task is complete only when:
1. Code changes are implemented.
2. Relevant tests are run or explicitly reported as pending.
3. Risks, assumptions, and follow-up items are documented.
