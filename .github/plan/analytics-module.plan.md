# analytics-module plan

## Goal
Deliver a merchant dashboard for sales, revenue, payment mode split, debt, and product performance trends.

## Phase 1: Metric Definition
1. Define KPI list and exact formulas.
2. Define time windows (day/week/month/custom).
3. Align aggregation logic with source-of-truth invoice tables.

## Phase 2: Data and APIs
1. Build summarized endpoints for dashboard cards.
2. Build chart endpoints for trend lines and category bars.
3. Add filters: date range, payment mode, product category.

## Phase 3: UI and Reports
1. Build dashboard sections and chart components.
2. Add loading/empty/error states for every widget.
3. Add export flows for PDF/Excel report generation.

## Phase 4: Validation
1. Cross-check totals against billing records.
2. Add tests for edge dates and no-data ranges.
3. Verify stable response times on large datasets.

## Done Criteria
1. KPI values match billing data.
2. Charts render correctly for all date filters.
3. Export payloads are complete and audit-friendly.
