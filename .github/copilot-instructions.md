# Copilot Instructions — QPick v2 (React Native, offline-first, multi-ERP)

## Project summary
QPick v2 is a mobile WMS app (React Native) with a backend API.
It must support multiple ERPs via adapters and work reliably in warehouses.

## Data safety / compliance (MANDATORY)
- NEVER include client personal data in issues, code comments, or prompts.
- NEVER add credentials, tokens, API keys, passwords, connection strings, or secrets.
- If examples are needed, use anonymized/sample data only.

## Tech stack
- Mobile: React Native (TypeScript if present; otherwise JavaScript)
- Architecture: API-driven, multi-ERP via adapter layer
- Offline-first: app must work with intermittent connectivity

## Core behavior requirements
- Operations can be in-progress, paused, resumed, completed.
- Barcode scanning is a core interaction for operations.
- Inventory submission is recorded to ERP but final validation happens in ERP (no automatic “final posting”).

## Architecture rules (mobile)
- Keep UI (screens) thin; business rules live in services/domain layer.
- Prefer predictable state management; avoid hidden state in components.
- Separate modules by domain: auth, operations (picking/inbound/inventory/transfers), masterdata, sync.

### Offline-first rules
- Every “write” action creates a local event first (queue).
- Sync is asynchronous and retryable.
- UI must show sync status (online/offline/pending/error) without blocking the operator.
- Avoid data loss: operations must be resumable after app restart.

## Backend / integration rules
- ERP-specific logic must be isolated in adapters (no ERP hardcoding in core).
- Ensure idempotency for sync operations (safe retries).
- Use clear DTOs and validation at API boundaries.

## Git / workflow
- Do not push directly to main.
- Work via Pull Requests only.
- For each change, reference the GitHub Issue and restate acceptance criteria in the PR description.

## Quality bar
- Code must build/run.
- Implement acceptance criteria from the Issue (Given/When/Then).
- Add minimal tests where practical (unit tests for domain logic).
- Add basic error handling and logging for sync failures.
``
