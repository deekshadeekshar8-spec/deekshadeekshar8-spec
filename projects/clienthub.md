# ClientHub: Client Information & Document Management

> Source code is private. This page describes the project.

Search for a client, open one unified profile, and see all their information, documents, notes and activity. Every document belongs to exactly one client, and every request is permission-checked on the server and audited.

## Features

- **Screens:** dashboard, all clients (server-side pagination, filters, sorting, column chooser), add/edit client with drafts and duplicate warnings, typo-tolerant client search, **Client 360 profile** (overview, documents, notes, timeline, ownership transfer, sharing, merge, archive/restore), document centre, pending documents, recent activity, 7 reports with CSV export, user management, roles and permissions, audit logs, settings, bulk CSV import, password and MFA (TOTP).
- **Payments and tasks:** booking and payment tracking, payment reports, tasks and notifications.

## Security model (enforced on the server)

- Role-based access (18 editable permissions) plus record-level rules: team, assignment, shares with expiry, document sensitivity. Default deny.
- Records you can't access look exactly like records that don't exist (404), so nothing leaks. Denials are audited.
- Uploads go through quarantine, an extension allowlist, a file-signature check, a scan and a SHA-256 hash before reaching private storage. Executables and disguised files are rejected.
- Files are never served directly. Preview and download links are HMAC-signed, expire in 60 seconds, are tied to the user, and re-check access when used.
- Document versioning and a verification workflow.
- Append-only audit log (database triggers block edits and deletes).
- scrypt passwords, lockout, rate limits, strict session cookies, CSRF protection, security headers, and CSV formula-injection protection.

## Tech stack

Node.js 22+, Express, SQLite (`node:sqlite`) with a PostgreSQL-shaped schema, vanilla JavaScript single-page app (no build step), ExcelJS. 41 API and security tests.
