# Railway Publish Guide — Umami Analytics Template

Click-by-click instructions for composing and publishing this template in Railway's template composer. Author's checklist: build → verify → publish → smoke-test.

---

## 1. Open the composer

1. Log in at <https://railway.com>.
2. Navigate to **<https://railway.com/compose>** (or **Dashboard → Templates → Create Template**).
3. You'll build **two services**: `Postgres` first (so variable references resolve), then `umami`.

---

## 2. Service 1: `Postgres`

1. Click **Add New Service → Docker Image**.
2. Image:

   ```
   ghcr.io/railwayapp-templates/postgres-ssl:17
   ```

3. Rename the service to exactly **`Postgres`** (the `umami` service references `${{ Postgres.DATABASE_URL }}` — the name must match, case-sensitive).
4. **Volume:** right-click the service (or Settings → Volumes) → **Attach Volume**, mount path:

   ```
   /var/lib/postgresql/data
   ```

5. **Variables** tab → **Raw Editor** → paste:

   ```env
   PGDATA=/var/lib/postgresql/data/pgdata
   POSTGRES_DB=umami
   POSTGRES_USER=postgres
   POSTGRES_PASSWORD=${{ secret(32) }}
   SSL_CERT_DAYS=820
   DATABASE_URL=postgresql://${{ POSTGRES_USER }}:${{ POSTGRES_PASSWORD }}@${{ RAILWAY_PRIVATE_DOMAIN }}:5432/${{ POSTGRES_DB }}
   PGHOST=${{ RAILWAY_PRIVATE_DOMAIN }}
   PGPORT=5432
   PGUSER=${{ POSTGRES_USER }}
   PGPASSWORD=${{ POSTGRES_PASSWORD }}
   PGDATABASE=${{ POSTGRES_DB }}
   ```

6. **Networking:** do **not** enable a public domain or TCP proxy. Private only.

---

## 3. Service 2: `umami`

1. **Add New Service → Docker Image**. Image (pinned — do not use `latest`):

   ```
   ghcr.io/umami-software/umami:3.2.0
   ```

2. Rename the service to **`umami`**.
3. **Variables** tab → **Raw Editor** → paste:

   ```env
   DATABASE_URL=${{ Postgres.DATABASE_URL }}
   APP_SECRET=${{ secret(48) }}
   DISABLE_TELEMETRY=1
   DISABLE_UPDATES=1
   ```

4. **Networking:** **Settings → Networking → Generate Domain** (enable "public domain on deploy" in the composer). Target port: **3000** (the image exposes 3000; select/enter it explicitly).
5. **Healthcheck:** **Settings → Deploy →**
   - **Healthcheck Path:** `/api/heartbeat`  (returns `{"ok":true}` — verified in Umami v3.2.0 source, `src/app/api/heartbeat/route.ts`)
   - **Healthcheck Timeout:** `300` seconds (first boot runs Prisma migrations on the fresh DB)
6. **Restart policy:** On failure (default is fine).
7. Optional but recommended: **Deploy → Serverless/App Sleep OFF** (analytics must receive events 24/7).

> No volume on `umami` — the app is stateless; all state is in Postgres.

---

## 4. Publish metadata

Click **Publish Template** (or Save → Publish from the template page) and fill in:

| Field | Value |
|---|---|
| **Name** | `Umami Analytics (v3, hardened)` |
| **Category** | **Analytics** |
| **Description (short)** | Privacy-first, cookieless Google Analytics alternative. Pinned Umami v3.2.0 + Postgres 17, private-network DB, generated secrets, telemetry off, healthchecked. |
| **Tags** | `analytics`, `umami`, `privacy`, `google-analytics-alternative`, `postgres`, `web-analytics`, `gdpr` |
| **Overview / README** | Paste the contents of [`README.md`](./README.md) |
| **Demo URL** (optional) | Your smoke-test deployment's public URL |
| **Icon** | Umami logo (from <https://github.com/umami-software/umami> brand assets) |

Guides: [Railway — Create a template](https://docs.railway.com/templates/create) · [Publish and share](https://docs.railway.com/templates/publish-and-share)

---

## 5. Kickback checklist (template marketplace revenue share)

Railway's [template kickback program](https://docs.railway.com/templates/kickbacks) pays template authors 15% of usage revenue from deployments (25% total when you actively answer Template Queue questions). Before submitting:

- [ ] Template published to the public marketplace (not just a shared link)
- [ ] Account has a verified email + payout details configured (**Account → Kickbacks**)
- [ ] README in the template overview is complete (deploy → login → change password path is prominent)
- [ ] Image tags pinned (`3.2.0`, `postgres-ssl:17`) — no `latest`
- [ ] All secrets use `${{ secret(N) }}` — nothing hardcoded
- [ ] Postgres has **no public networking** enabled
- [ ] Healthcheck configured (`/api/heartbeat`, 300 s)
- [ ] Volume attached to Postgres at `/var/lib/postgresql/data`
- [ ] Category set to **Analytics**; tags filled for marketplace search
- [ ] Smoke test (below) passed on a fresh deploy from the *published* template

---

## 6. Smoke test (run after every template edit)

1. Deploy the published template into a **fresh project**.
2. Watch `umami` deploy logs: Prisma migration output, then server listening on `:3000`; deployment turns green only after `/api/heartbeat` passes.
3. `curl https://<public-domain>/api/heartbeat` → expect HTTP 200 `{"ok":true}`.
4. Open the public URL → login page renders → sign in `admin` / `umami`.
5. Change the admin password; log out; confirm old password fails, new one works.
6. Add a website; copy the tracking snippet; open a throwaway HTML page with the snippet; confirm the pageview appears in **Realtime** within ~10 s.
7. **Restart the `umami` service** — confirm data and login survive (statelessness check).
8. **Redeploy `Postgres`** — confirm the volume persists data (websites/users still present).
9. Confirm the Postgres service has no public domain/TCP proxy in Settings → Networking.
10. Check `umami` logs are clean of connection errors for 10 minutes under a few test pageviews.

---

## 7. Maintenance runbook

- **Umami releases:** watch <https://github.com/umami-software/umami/releases>. To bump: edit template → change image tag → smoke test → republish. Remind users (README) to back up before upgrading.
- **Postgres:** stay on `postgres-ssl:17` for the template's life; a major bump (18) requires a dump/restore migration path and a README note — never silently change the major on a template with existing volumes.
- **Docs drift:** re-verify env vars against <https://docs.umami.is/docs/environment-variables> at each bump.
