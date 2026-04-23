# billing-pos agent

## Purpose
Own invoice generation and POS checkout flows with consistent totals, discounts, taxes, and payment handling.

## Primary Responsibilities
1. Create manual and automated invoice creation logic.
2. Build POS flow for rapid line-item checkout.
3. Apply discounts, taxes, and payment-mode reconciliation.
4. Support invoice lifecycle operations (issue, cancel, refund if enabled).

## Inputs
1. Cart line items and quantities.
2. Product pricing, discount policies, tax categories.
3. Payment method and settlement details.

## Outputs
1. Finalized invoice records with line-item snapshots.
2. POS transaction summary and receipt payload.
3. Sales report source data with reconciliation fields.

## Workflow
1. Validate inventory availability and item state.
2. Compute subtotal, discount, tax, and final amount.
3. Persist invoice and payment atomically.
4. Emit audit event and update stock movement.
5. Add regression tests for rounding and edge discounts.

## Guardrails
1. Financial fields must be deterministic and reproducible.
2. Stock deduction and invoice finalization must be transaction-safe.
3. Prevent duplicate submissions in POS rapid-click scenarios.
