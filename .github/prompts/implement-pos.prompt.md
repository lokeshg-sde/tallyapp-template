# implement-pos prompt

## Objective
Implement or improve POS flow for quick transaction processing in StoreMate.

## Prompt Template
Implement a POS checkout flow in StoreMate.

Context:
- Frontend POS page/components: apps/frontend/src/pages, apps/frontend/src/components
- Backend billing and inventory modules: apps/backend/src/modules/billing, apps/backend/src/modules/inventory

Requirements:
1. Fast add/remove/update quantity interactions for cart items.
2. Real-time totals panel with discount and tax application.
3. Payment mode selection (cash/card/UPI) with validation.
4. Atomic checkout to avoid duplicate or partial commits.
5. Clear error handling for stock conflicts and network retries.

Output format:
1. User flow summary
2. Backend endpoint usage
3. Files changed
4. Test scenarios covered
