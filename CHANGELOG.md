# Changelog

## Unreleased

- Reconcile the bundled request schemas of two already reviewed admin writes with DokuKiste v13.95.6: `PUT /api/feature-modules` (invoicing, orders, time tracking and JEV settings) and `PUT /api/accounting/journal/{id}/accounts` (optional `taxKey`). Policy, profiles and the set of exposed operations are unchanged; every other snapshot schema remains at 13.80.0.
- Document that `PUT /api/feature-modules` replaces the whole settings object and must be sent complete after reading the current state.

## 1.0.0 — 2026-10-13

- Launch as a standalone public Minicon DokuKiste product under MIT.
- Current MCP SDK 2.3.1, live OpenAPI schemas and reviewed profile catalog.
- Correct document-detail routes and X-API-Key authentication.
- Separate standard/admin operations, read-only defaults and confirmed writes.
- Bounded binary/multipart transfers, behavioral tests, Docker, CI and release assets.
- Replace legacy PDF Management MCP implementations.
