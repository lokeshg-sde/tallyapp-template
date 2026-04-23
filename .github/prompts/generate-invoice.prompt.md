# generate-invoice prompt

## Objective
Generate or update invoice creation logic for StoreMate billing with correct totals and tax breakdown.

## Prompt Template
Implement invoice generation for StoreMate billing.

Invoice input:
- Customer: {{customer}}
- Items: {{items}}
- Discount rules: {{discount_rules}}
- Tax policy: {{tax_policy}}
- Payment mode: {{payment_mode}}

Requirements:
1. Validate item existence and stock availability.
2. Compute subtotal, discount, taxable value, tax, and grand total.
3. Persist line-item snapshot to ensure reproducibility.
4. Return invoice payload with clear line and summary fields.
5. Add tests for rounding and discount edge cases.

Output format:
1. Calculation sequence
2. API contract summary
3. Files changed
4. Tests added
