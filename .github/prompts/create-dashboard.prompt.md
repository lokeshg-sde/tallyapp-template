# create-dashboard prompt

## Objective
Create or improve the StoreMate analytics dashboard for merchant operations.

## Prompt Template
You are implementing the analytics dashboard for StoreMate.

Context:
- Frontend path: apps/frontend/src/pages and apps/frontend/src/components
- Backend analytics sources: billing, inventory, debt, payment logs
- Required KPIs: daily sales, revenue trend, top products, payment breakdown, outstanding debt

Requirements:
1. Build responsive dashboard sections with reusable components.
2. Support date-range filtering and empty/error/loading states.
3. Use deterministic metric calculations from backend payloads.
4. Add chart payload contracts and brief inline docs.
5. Add tests for at least one card and one chart data transform.

Output format:
1. Files changed
2. Summary of KPI formulas used
3. Test coverage added
4. Known limitations
