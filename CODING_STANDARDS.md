# Coding standards

Read this file in full during code review. Mechanical invariants (generated
OpenAPI/sqlc parity, `clock.Clock` / `web/src/clock.ts`, `web/src/tokens.css`
typography, and `db.Lock*Tx` advisory lock ordering) are enforced by CI and
listed in `AGENTS.md`—do not duplicate them here.

## Contract-derived boundaries and security

- Read protocol limits, session cookie names, and public vs authenticated
  operation markers from the embedded `api/openapi.yaml` rather than duplicating
  constants in handlers.
- Enforce active-User checks on every authenticated path, resolve client IP from
  `X-Forwarded-For` only for connections arriving via `TRUSTED_PROXIES`, and
  escape spreadsheet formula prefixes on CSV exports.
- Keep `ftp_master_app` database privileges least-privilege (append-only
  `audit_events` without direct partition access; column-scoped grants on
  sensitive tables) and preserve PostgreSQL advisory locks around startup
  migrations.
- Keep Office Edit Permits server-held and bound to atomic open-for-edit audit;
  never assume Office/WPS sends browser session cookies on document reads
  (`ADR 0005`).

## Storage quotas, transfers and atomic audit

- Keep pure quota rollup and admission math isolated from I/O
  (`backend/internal/quota`), and verify write admission, mid-transfer quota
  downgrade honoring, and explicit upload/batch cancellation rollback
  consistently across uploads, text edits, and Office saves.
- Preserve existing quotas when `PATCH` omits quota fields, and verify failed
  mutations either roll back cleanly or record an accurate failure `Audit Event`
  without leaving orphan MinIO parts or stale reservations.
- Stream proxied transfers (`ADR 0008`) without buffering whole files in memory,
  and verify interrupted or failed transfers still emit accurate
  `Transfer Profile` audit records (`ADR 0009`).

## Desktop UI, cohesion and doc sync

- Keep UI design and verification strictly desktop-focused (no speculative
  mobile layouts). Consolidate shared state, formatters, and request hooks, and
  delete pass-through middle-man wrappers.
- Update `docs/shared-tree.md`, `docs/office-integration.md`, and `GLOSSARY.md`
  whenever transfer, quota, or Office save semantics change.
