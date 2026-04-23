# pos-billing skill

## Domain
POS and billing execution, invoice generation, payment handling, and checkout consistency.

## Use When
1. Implementing checkout/cart interactions.
2. Building invoice and receipt generation logic.
3. Applying discount and tax calculations.

## Core Practices
1. Use deterministic calculation order and fixed precision.
2. Keep invoice snapshots immutable after finalization.
3. Use idempotency safeguards for repeated submissions.
4. Couple successful checkout with stock update and audit event.

## Deliverables
1. Stable and fast POS user flow.
2. Accurate invoice totals and payment reconciliation fields.
3. Regression tests for financial edge cases.
