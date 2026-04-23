# inventory-module plan

## Goal
Provide complete product and stock management with low-stock alerts and batch import support.

## Phase 1: Catalog Design
1. Define product schema: SKU, category, barcode, supplier, pricing metadata.
2. Define stock fields and reorder threshold behavior.
3. Define product status lifecycle (active/inactive/archived).

## Phase 2: Backend APIs
1. Build product CRUD and search endpoints.
2. Build stock movement endpoints (add/remove/adjust).
3. Build low-stock query and alert trigger endpoint.

## Phase 3: Import and UX
1. Build CSV/Excel import parser with row-level validation.
2. Build inventory listing with filters and pagination.
3. Build low-stock dashboard view and reorder cues.

## Phase 4: Validation
1. Add tests for concurrent stock updates.
2. Add tests for invalid import rows and partial failures.
3. Verify billing checkout updates stock correctly.

## Done Criteria
1. Product and stock flows are stable and validated.
2. Import pipeline reports clear errors and success counts.
3. Low-stock alerts are timely and accurate.
