# Security Notes — Umami Analytics on Railway

Security posture of this template, what it hardens by default, and what remains the operator's responsibility.

## Hardened by default

| Control | Implementation |
|---|---|
| **Auth token secret** | `APP_SECRET=${{ secret(48) }}` — 48 random characters generated per deployment by Railway. Never committed, never shared between installs. (Umami v1's `HASH_SALT` is obsolete; v2/v3 use `APP_SECRET` — see [env var docs](https://docs.umami.is/docs/environment-variables).) |
| **Database isolation** | Postgres is reachable **only** over Railway's private network (IPv6 internal DNS, `Postgres.railway.internal`). No public domain, no TCP proxy. The credential is `${{ secret(32) }}`-generated. |
| **Transport** | Public traffic terminates TLS at Railway's edge. The postgres-ssl image serves SSL on the private link. |
| **Supply chain / pinning** | App image pinned to `ghcr.io/umami-software/umami:3.2.0` (immutable version tag, official GHCR registry, multi-arch amd64/arm64 — verified via registry manifest). DB pinned to `postgres-ssl:17`. No `latest` tags, so a compromised or breaking upstream push can't auto-roll into your project. |
| **Outbound calls minimized** | `DISABLE_TELEMETRY=1` and `DISABLE_UPDATES=1`. Remaining optional egress: favicon lookups to `icons.duckduckgo.com` (disable with `PRIVATE_MODE=1`). |
| **Stateless app tier** | The `umami` container holds no data; compromise recovery = redeploy image + rotate `APP_SECRET` + rotate DB password. |

## Operator responsibilities (do these)

### 1. Change the default admin password — immediately

Umami ships with **`admin` / `umami`** ([docs](https://docs.umami.is/docs/login)). The moment your deployment is healthy, its login page is on the public internet with credentials every scanner knows.

**Profile (avatar, top-right) → Change password.** Do it before adding your first website. Consider also creating a personal admin user and demoting/removing usage of the default one.

### 2. Back up Postgres

All state is in the database. Enable scheduled **volume backups** on the `Postgres` service (Backups tab) and take a manual backup before any image-tag upgrade (migrations are forward-only).

### 3. Keep the pinned version current

Pinning trades auto-updates for reproducibility — that makes **you** the update mechanism. Watch [Umami releases](https://github.com/umami-software/umami/releases) (v3.2.x line includes fixes for session invalidation after password change, log sanitization, and stricter API access controls) and bump the tag deliberately: backup → change tag → redeploy → verify `/api/heartbeat`.

### 4. Rotation procedures

- **Admin password:** in-app. Sessions are invalidated on password change in v3.2+.
- **`APP_SECRET`:** replace the variable value with a new random string and redeploy. All login sessions are invalidated (users just re-authenticate); tracked analytics data is unaffected.
- **DB password:** update `POSTGRES_PASSWORD` is *not* sufficient alone on an initialized volume — change the role password in Postgres (`ALTER USER postgres WITH PASSWORD '...'`), then update the variable so `DATABASE_URL` re-renders, then redeploy both services.

### 5. Exposure decisions that are yours

- **Share URLs:** Umami's "share" feature makes a dashboard public by unguessable URL. Treat share links as secrets; revoke when done.
- **Team accounts:** use per-person users with least-privilege roles (view-only where possible) rather than sharing the admin login.
- **Never** set `DISABLE_LOGIN=1` (lockout) or expose the Postgres service publicly "temporarily" and forget it — if you must `pg_dump` externally, enable the TCP proxy, dump, and disable it in the same sitting.

## Data protection notes

- Umami stores no cookies on visitors' browsers and does not persist visitor IP addresses as identifiers — a strong base for GDPR/PECR compliance, but your obligations (records of processing, retention policy, DPA with your host) remain your own.
- Data residency follows the Railway region you deploy to; choose an EU region if you need EU residency.
- Retention: Umami keeps data indefinitely by default. Implement your published retention policy via per-website data deletion or scheduled SQL jobs.

## Reporting vulnerabilities

- **Umami (application):** report via GitHub security advisories on [umami-software/umami](https://github.com/umami-software/umami/security).
- **Railway (platform):** <https://railway.com/legal/security>.
- **This template's packaging:** open an issue on the template's repository.
