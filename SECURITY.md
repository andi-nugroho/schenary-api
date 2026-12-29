# Security Policy

## Supported Versions

Schenary is actively developed on the `main` branch. Security fixes are applied directly to the latest commit on `main`.

| Version / Branch | Supported |
| ---------------- | :-------: |
| `main` (latest)  |    Yes    |
| Older commits    |    No     |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues or pull requests.**

Instead, please report them privately using one of the following channels:

1. **GitHub Private Vulnerability Reporting** (preferred): Open a private security advisory on the repository at `https://github.com/andi-nugroho/schenary-api/security/advisories/new`.
2. **Direct contact:** Reach out privately to the maintainer via [andidelouise.id](https://andidelouise.id).

When reporting, please include:

- A clear description of the vulnerability and its potential impact.
- Affected component(s) (`api/`, `web/`, `desktop/`, `supabase/migrations/`, or deployment config).
- Minimal steps to reproduce or a proof of concept (without accessing real user data).
- Any suggested fix or mitigation, if you have one.

### Response Expectations

- **Initial acknowledgment:** Within 3 business days.
- **Triage and assessment:** Within 7 business days, including severity confirmation and a target fix plan.
- **Disclosure:** Once a fix is ready, we will coordinate disclosure timing with you and credit you in the advisory if desired.

## Security Architecture Summary

Schenary enforces multiple layers of protection across its backend, frontend, container, and desktop surfaces:

- **Authentication & authorization:** All API routes pass through `require_owner` (`api/src/auth.rs`), verifying ES256 Supabase JWTs against cached JWKS keys (`exp`, `aud`, `iss`, `sub`) and strictly restricting access to `OWNER_USER_ID`.
- **Database isolation:** Row Level Security (`owner_all` policy) is enabled on all tables in `supabase/migrations/`, and every backend SQLx query explicitly filters by `user_id`.
- **Transport & browser hardening:** CORS restricts access to the single configured `ALLOWED_ORIGIN`. `web/next.config.ts` disables `X-Powered-By` and enforces `Content-Security-Policy` (`frame-ancestors 'none'`, `base-uri 'self'`, `object-src 'none'`), `X-Content-Type-Options: nosniff`, and `Referrer-Policy: no-referrer`.
- **Request limits & resilient errors:** Body sizes are capped at 16 KB (3 MB for voice uploads). Upstream AI and speech errors return `503` without leaking internal credentials or raw traces.
- **Encrypted push delivery:** Web Push notifications are encrypted end-to-end according to RFC 8291 (`api/src/push.rs`) using P-256 ECDH, HKDF, and AES-GCM.
- **Container hardening:** The API container runs as a non-root system user (`schenary`) with `read_only: true`, `tmpfs` `/tmp`, `cap_drop: [ALL]`, `no-new-privileges:true`, and strict CPU/memory limits in `docker-compose.yml`.
- **Desktop IPC scoping:** The Tauri v2 island exposes only two explicit commands (`shape` and `remind`) restricted to the island window.
- **Secrets management:** API keys, database URLs, and VAPID private keys live strictly in ignored environment files (`api/.env`) and runtime secret stores — never committed to Git or printed in logs.

## Security Best Practices for Self-Hosters

- Always serve both the API and web frontend over HTTPS (required for Service Workers, Web Push, and token confidentiality).
- Rotate `DEEPSEEK_API_KEY`, `AZURE_SPEECH_KEY`, `VAPID_PRIVATE_KEY`, and database credentials immediately if exposed.
- Keep `ALLOWED_ORIGIN` set to the exact production web origin with no trailing slash or wildcard.
- Never run the API with elevated Linux capabilities or a writable root filesystem in production.
- Note that the Windows NSIS installer generated locally by Tauri is unsigned by default; verify installer integrity before distributing it.
