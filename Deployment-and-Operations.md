# Deployment and Operations

Verified against `client/vercel.json`, `mobile/eas.json`, `mobile/app.json`, `server/package.json` and the server code at commit `82b5cdd`. Back to [Home](Home).

> **Important limitation.** The repository contains **no server deployment configuration** — no Dockerfile, `railway.json`, `Procfile`, `render.yaml`, `fly.toml`, or deploy workflow. What follows is what the code and the two client-side config files establish. Anything about the live hosting environment is marked **[unverified]**.

## What the repository tells us about hosting

| Component | Evidence | Conclusion |
| --- | --- | --- |
| Web client | `client/vercel.json` contains SPA rewrites to `/index.html` | Built to be served by Vercel (or any static host with equivalent rewrites) |
| Mobile app | `mobile/eas.json` has `development`, `preview`, `production` EAS build profiles | Built with Expo Application Services |
| API server | The `preview` EAS profile sets `EXPO_PUBLIC_API_BASE=https://teacher-assistant-production-d3a4.up.railway.app/api`; `index.js` sets `trust proxy` to 1 for a PaaS proxy | The preview mobile build talks to a Railway-hosted server. Whether that is the current production server, and how it is configured, is **[unverified]** |

## Server

### Start command

```bash
cd server
npm ci
npx prisma generate        # if your platform does not run it on install
npm start                  # prisma migrate deploy && node src/index.js
```

`npm start` applies pending migrations on every boot, then starts one process that serves REST and Socket.IO on `PORT`. Health check: `GET /api/health` → `{"status":"ok","timestamp":…}` (public, no dependency on the database).

### Production environment checklist

Set these before starting with `NODE_ENV=production`. Full variable list: [Configuration Reference](Configuration-Reference).

| Variable | Why |
| --- | --- |
| `NODE_ENV=production` | Enables the CORS allow-list and the stricter rate-limit defaults; also makes `npm run seed` refuse to run |
| `CORS_ORIGINS` | **Required** — the server exits at boot if empty. List the exact web origin(s) |
| `JWT_SECRET` | ≥ 32 random characters, not the placeholder |
| `GEMINI_API_KEY` | One key or a comma-separated list |
| `DATABASE_URL` | Path to the SQLite file. **It must be on persistent storage** — see below |
| `APP_URL` | Frontend URL used in password-reset emails |
| `BREVO_API_KEY`, `EMAIL_FROM` | Needed for password-reset email; otherwise sending is skipped |
| `GOOGLE_CLIENT_ID` | Needed for Google sign-in |
| Feature flags | Everything optional is **off** until set; roll out with `*_ALLOWED_SCHOOL_CODES` |

### Single-instance constraint

Run **one** server instance. SQLite is a single-writer file, and rate limits, AI budgets, the router circuit breaker, Gemini key cooldowns and the Learning Representation cache live in process memory (see [System Architecture](System-Architecture#process-local-state-single-instance-assumption)). With several instances each keeps its own counters, so effective limits multiply, and they would not share a database file. A PostgreSQL migration is planned in `docs/postgres-migration-plan.md` but is **not done and not sanctioned** — do not start it unasked.

### Database persistence, backup and restore

- The SQLite file lives wherever `DATABASE_URL` points. A container platform with an ephemeral filesystem would lose data on redeploy unless that path is a mounted volume. Whether the current host does this is **[unverified]**.
- No backup or restore procedure exists in the repository **[gap]**. The database contains emails and password hashes; treat any copy as sensitive (backup file patterns are git-ignored).
- Migrations are forward-only files in `server/prisma/migrations/`. Test them on a copy first.

### Logging and monitoring

The server writes to stdout/stderr. Useful lines:

- `[ai] <event>` — AI events with a `requestId` (`coach_completed`, `coach_request_failed`, `possible_injection_flagged`, …).
- `[config]` — startup warnings for invalid or clamped env values.
- `CORS blocked origin: …`, `Unhandled request error: …` (method, path, code only — never the body or stack to clients).

There is no metrics endpoint, tracing or alerting configured in the repository **[gap]**. Incident evidence is in the `Event` table (safety flags, `ai_*` reliability events) and in `Session`/`Notification` rows.

### Operational scripts (run in `server/`)

| Command | Purpose |
| --- | --- |
| `npm run assistant:metrics -- [--days N] [--school CODE]` | Router launch metrics from `Event` rows |
| `npm run assistant:prune-events` | Delete router telemetry older than the retention window; schedule it yourself (nothing schedules it) |
| `npm run attendance:clear-test-data -- [--dry-run] [--date D] [--all] [--email E]` | **Dev/test only:** deletes teacher check-in rows. Use `--dry-run` first; never run against production data |
| `npm run seed` | Demo data; blocked in production |

### Runtime feature control

- **Kill a feature immediately:** set its `*_ENABLED` variable to `false` and restart. Gated routes then return 503 with a `code`.
- **No redeploy needed for two settings:** a `super_admin` can override Learning Representation and the Assistant's allowed roles in the admin Settings page (`/api/admin/feature-flags`).
- The client and mobile flags must be changed at build time (they are inlined), so hiding UI on already-installed apps needs a new build; the server flag still blocks the API.
- AI Action Router rollout procedure: `docs/ai-action-router-rollout-runbook.md` (design-time document; verify against the code).

## Web client

```bash
cd client
npm ci
VITE_API_BASE=https://<api-host>/api npm run build     # outputs client/dist/
```

`npm run build` = `tsc -b && vite build && node scripts/prerender.mjs`. Serve `client/dist/` as static files. Requirements:

- Rewrites so client-side routes load `index.html`. `client/vercel.json` lists `/login`, `/forgot-password`, `/reset-password/:token`, `/library/:path*`, `/classroom`, `/attendance`, `/generator`, `/settings` and `/admin/:path*`. A new client route that is not listed there will 404 on hard reload under Vercel unless it is added **[verify when adding routes]**.
- The prerender step also writes `sitemap.xml` and `404.html` (served with a real 404 for unknown URLs per the script header).
- Set every `VITE_*` value at build time (`VITE_API_BASE`, feature flags, Google and analytics IDs). `VITE_API_BASE` may omit the trailing `/api`.
- Add the site's origin to the server's `CORS_ORIGINS`.
- The PWA service worker uses `NetworkOnly` for `/api/*`, so API responses are never cached offline.

## Mobile app

| Item | Value (from `app.json` / `eas.json`) |
| --- | --- |
| App name / slug | SarasTech / `rajeev-kumar` |
| Android package, versionCode | `com.teachmitra.assistant`, 2 |
| URL scheme | `teacherassistant` |
| Build profiles | `development` (dev client, internal APK), `preview` (internal APK, with baked-in `EXPO_PUBLIC_*` values), `production` (`autoIncrement: true`) |
| Version source | `local` |
| Store submission | `submit.production` is empty **[store status unverified]** |

Builds use `eas build --profile <name>` **[command inferred from the EAS profile structure; not present in any script]**. `EXPO_PUBLIC_*` values are inlined at build time, so a server URL change needs a new build. Expo Go cannot open this app's OAuth redirect; use a development build.

## Release checklist (suggested from the code, not an existing process)

1. CI green on the PR ([CI/CD](CI-CD)).
2. If the schema changed: a new committed migration; back up the database first.
3. Deploy the server; confirm `GET /api/health` and check boot logs for `[config]` warnings.
4. Build and deploy the client with the correct `VITE_API_BASE`; confirm its origin is in `CORS_ORIGINS`.
5. Enable features gradually with `*_ALLOWED_SCHOOL_CODES`.

The README also claims a Railway subscription lapse blocked verification of mobile push. That is a historical statement this wiki could not verify.
