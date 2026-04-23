# inventory-management skill

## Domain
Product catalog and stock lifecycle management with alerting and bulk import support.

## Use When
1. Building product CRUD or stock movement flows.
2. Implementing low-stock notification logic.
3. Designing CSV/Excel inventory import validation.

## Core Practices
1. Preserve immutable movement history for audits.
2. Ensure concurrent stock updates are transaction-safe.
3. Validate SKU/barcode uniqueness and import constraints.
4. Keep inventory and billing availability checks synchronized.

## Deliverables
1. Reliable stock levels and movement logs.
2. Clear reorder and low-stock signaling.
3. Tests for race conditions and import failures.
