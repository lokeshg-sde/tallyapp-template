# Coding Conventions

## Naming and Structure
1. Use feature-first module boundaries under `apps/backend/src/modules`.
2. Use clear domain names: `inventory`, `billing`, `tax`, `auth`, `analytics`.
3. Keep controller/service/repository responsibilities separated.
4. Keep frontend pages thin; move reusable UI into `components`.

## API Conventions
1. Use RESTful nouns and predictable paths.
2. Return consistent response envelopes for success and errors.
3. Validate all request payloads before business logic executes.
4. Include pagination and filtering conventions for list endpoints.

## Domain Rules
1. Avoid floating-point drift in money values; use fixed precision strategy.
2. Keep invoice line-item snapshots immutable after finalization.
3. Never allow negative stock unless explicitly supported by a business rule.
4. Keep tax logic isolated from UI formatting concerns.

## Frontend Conventions
1. Use shared table and chart components where possible.
2. Handle loading, empty, and error states on every data page.
3. Keep forms declarative with centralized validation rules.
4. Separate presentation state from server-state fetching.

## Logging and Errors
1. Use structured logs with event names and key IDs.
2. Do not log plaintext secrets, full tokens, or raw payment credentials.
3. Prefer typed domain errors over generic exceptions.
4. Map internal errors to user-safe API responses.

## Testing and Quality
1. Add tests for calculations (discount, tax, totals, debt aging).
2. Add integration coverage for checkout and stock deduction race conditions.
3. Add regression tests for every RCA issue.
4. Update docs when endpoint contracts or module behavior change.
