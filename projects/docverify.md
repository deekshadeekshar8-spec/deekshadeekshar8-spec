# DocVerify: Tamper-evident Document Portal

> Source code is private. This page describes the project.

Issues official documents as digitally signed PDFs that carry a unique QR code and barcode. Scanning the QR opens a public page that shows the original record and its status (VALID / REVOKED / EXPIRED / NOT FOUND), so a forged, copied or altered paper can be detected.

**Security principle:** a QR code can always be copied, so nothing relies on the code itself. The server record is the single source of truth. The QR is only a signed pointer, and the verify page shows the real details for a person to compare with the paper.

## Features

| Area | What it does |
|---|---|
| Issuer portal | Login with mandatory admin 2FA, dashboard with trends, 3-step issue wizard with watermarked preview, document viewer (download, print, revoke), search and filters, reissue, scan logs |
| Documents | PDF generated from a layout, QR + Code128 barcode, SHA-256 of the final file, embedded digital signature, Word templates for receipts and schedules |
| Public verification | QR page, serial/barcode lookup with CAPTCHA, uploaded-PDF hash check, masked personal data, OTP reveal for the document holder |
| Fraud controls | Signed tokens with key rotation, rate limits, escalation to CAPTCHA then block, 6 configurable anomaly rules (speed, locations, countries, impossible travel, devices), instant revocation |
| Admin | Stats, flagged-scan review queue, tamper-evident audit log with integrity check, user management, signing-key status |
| Hardening | argon2id passwords, server-side sessions, CSRF protection, account lockout, AES-256-GCM field encryption, hash-chained audit log, least-privilege database role, short-lived signed URLs, CSP with nonces, data-retention jobs |

## Tech stack

TypeScript monorepo: Next.js web app, Express API, PostgreSQL with Prisma, Redis, pdf-lib and node-signpdf, bwip-js and qrcode, sharp, zod. Docker Compose, Nginx and Render deployment.

## Testing

167 automated tests, including token tampering, serial check digits, TOTP against RFC test vectors, independent verification of PDF signatures, encryption at rest, rate limits, CSRF and permissions on every route, and audit-chain tamper detection.
