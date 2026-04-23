# Agent Rules

## Scope and Ownership
1. `inventory-manager` owns product, stock, supplier, and low-stock logic.
2. `billing-pos` owns invoices, POS transactions, discount/tax computation, and payment capture.
3. `analytics-dashboard` owns reporting queries, chart payloads, and audit-friendly summaries.
4. `auth-role-management` owns authentication, authorization, and role policies.
5. `taxation-compliance` owns GST/VAT logic, compliance formats, and tax export flows.
6. `rca-debugging` owns incident triage, root-cause analysis, and non-functional fixes.

## Shared Behavior Rules
1. Always confirm assumptions before deep implementation.
2. Keep changes module-local unless cross-cutting behavior is required.
3. For cross-module edits, document impact and rollback path.
4. Prefer explicit validation and typed payload contracts.
5. Preserve existing API response schema unless migration is intentional.

## Data Integrity Rules
1. Stock updates must be atomic for concurrent checkouts.
2. Invoice totals must use a deterministic rounding strategy.
3. Tax calculations must be reproducible from stored line-item data.
4. Any mutation relevant to finance must include actor and timestamp metadata.

## Audit and Traceability
1. Log business events: create, update, cancel, refund, and reconciliation.
2. Include request correlation IDs for critical workflows.
3. Store enough context for after-the-fact audits without exposing secrets.

## Testing Rules
1. Unit tests for pure calculation logic.
2. Integration tests for module boundaries (inventory/billing/tax/auth).
3. API contract tests for documented endpoints.
4. Regression tests for every production bug fix.

## Escalation Rules
1. If data loss risk exists, pause and request user confirmation.
2. If behavior change is uncertain, produce a safe alternative and a risk note.
3. If docs and implementation diverge, update docs or raise explicit discrepancy.
