# authentication skill

## Domain
Authentication and role-based authorization for StoreMate users (Admin, Cashier, Auditor).

## Use When
1. Implementing login/session/token lifecycle.
2. Guarding APIs and frontend routes by role.
3. Auditing sensitive user actions.

## Core Practices
1. Enforce least privilege by endpoint/action.
2. Keep token validation centralized.
3. Avoid leaking auth internals in errors.
4. Add deny-path tests for unauthorized requests.

## Deliverables
1. Stable auth middleware and role matrix.
2. Activity logs for privileged operations.
3. Regression coverage for bypass attempts.
