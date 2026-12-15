# Changelog

## 1.2.0 — 2026-12-15

- Update the reviewed API contract and bundled snapshot to DokuKiste v13.95.6.
- Review 214 new operations since v13.80.0 against controller authorization: outgoing invoices, dunning, sales documents and templates, letter layouts, recurring invoices, ELSTER/EÜR, tax profiles, signatory, SKR special accounts, time tracking, calendar subscriptions and reminder-to-invoice suggestions (`GET /api/PdfFiles/{id}/linked-documents/reminder-suggestions`).
- Exclude public token-based signing links for external recipients; drop the removed issue-bot routes.
- The admin profile now covers 535 reviewed operations (1.1.0: 525). No configuration migration is required; snapshot mode uses the bundled 13.95.6 contract.

## 1.1.0 — 2026-12-15

- Reconcile the bundled request schemas of two already reviewed admin writes with DokuKiste v13.95.6: `PUT /api/feature-modules` (invoicing, orders, time tracking and JEV settings) and `PUT /api/accounting/journal/{id}/accounts` (optional `taxKey`). Policy, profiles and the set of exposed operations are unchanged; the remaining snapshot schemas stay at 13.80.0 unless listed below.
- Document that `PUT /api/feature-modules` replaces the whole settings object and must be sent complete after reading the current state.
- Keep the bundled snapshot and policy mirrored with the standard product: request schemas of eight standard operations follow v13.95.6 and the three `issue-bot` routes removed in v13.81.0 are dropped. This product exposes none of them; its 525 admin operations are unchanged.
- Security and dependency maintenance since 1.0.0: fast-uri 3.1.9 (URI parsing and normalization), cross-spawn 7.1.1 (Windows command injection and command detection) and MCP server and development client 2.4.0.
- No configuration migration is required. Unreviewed API operations stay excluded; the remaining contract drift is tracked in issue #5.

## 1.0.0 — 2026-10-13

- Launch as a standalone public Minicon DokuKiste product under MIT.
- Current MCP SDK 2.3.1, live OpenAPI schemas and reviewed profile catalog.
- Correct document-detail routes and X-API-Key authentication.
- Separate standard/admin operations, read-only defaults and confirmed writes.
- Bounded binary/multipart transfers, behavioral tests, Docker, CI and release assets.
- Replace legacy PDF Management MCP implementations.
