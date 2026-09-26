# Local Development Setup

Verified against commit `82b5cdd`. Back to [Home](Home).

## Prerequisites

- Node.js 18 or newer (`server/package.json` `engines`; CI runs Node 20)
- npm
- A Google Gemini API key
- Optional: [gitleaks](https://github.com/gitleaks/gitleaks) for the local pre-commit secret scan
- Optional, mobile only: Android Studio / Xcode (the app uses `expo-dev-client`; scripts are `expo run:android` and `expo run:ios`)

There is no root `package.json`. Run every `npm` command from inside `server/`, `client/` or `mobile/`.

## 1. Server

```bash
cd server
npm install
cp .env.example .env        # PowerShell: Copy-Item .env.example .env
```

Edit `server/.env`. Two values are mandatory or the process exits at boot:

| Variable | Requirement |
| --- | --- |
| `GEMINI_API_KEY` | Non-empty. May be a comma-separated list of keys for failover |
| `JWT_SECRET` | At least 32 characters and not the placeholder `change-me-to-a-long-random-secret` |

`DATABASE_URL` defaults in the example to `"file:./dev.db"`, which Prisma resolves relative to `server/prisma/`. `CORS_ORIGINS` is ignored outside production. All other variables are optional; see [Configuration Reference](Configuration-Reference).

Create the database and start the API:

```bash
npx prisma generate
npx prisma migrate deploy   # applies the committed migrations
npm run seed                # optional demo data (see below)
npm run dev                 # node --watch src/index.js, listens on PORT (default 3000)
```

`npm start` is the production form: it runs `prisma migrate deploy` and then `node src/index.js`. `npm run migrate` runs `prisma migrate dev` and is for creating a new migration after a schema change.

Check it is up: `curl http://localhost:3000/api/health` returns `{"status":"ok","timestamp":"…"}`.

### Demo accounts

`npm run seed` (`server/src/seed.js`) upserts three schools and six users, all `active` with password `demo1234`. It refuses to run against a production database.

| Email | Role | School code |
| --- | --- | --- |
| `superadmin@example.com` | `super_admin` | `RAMPUR01` |
| `admin.rampur01@example.com` | `school_admin` | `RAMPUR01` |
| `rp.rampur01@example.com` | `resource_person` | `RAMPUR01` |
| `teacher@example.com` | `teacher` | `RAMPUR01` |
| `sunita@example.com` | `teacher` | `RAMPUR02` |
| `ravi@example.com` | `teacher` | `DELHI01` |

Login is by email; a school ID is only needed if the same email exists at several schools. Self-registration without a school code joins school `RAMPUR01`, so that school must exist (seeding creates it).

## 2. Web client

```bash
cd client
npm install
cp .env.example .env
npm run dev                 # Vite on http://localhost:5173
```

`VITE_API_BASE` defaults to `http://localhost:3000/api`. To see an optional feature in the UI you usually need **both** sides: the server `*_ENABLED` variable and the matching `VITE_*_ENABLED=true` in `client/.env`. See the pairing table in the [Configuration Reference](Configuration-Reference#feature-flag-pairs).

Google sign-in needs `VITE_GOOGLE_CLIENT_ID` on the client and `GOOGLE_CLIENT_ID` on the server (the server answers 503 without it).

## 3. Mobile app

```bash
cd mobile
npm install
cp .env.example .env
npm start                   # expo start
```

Set `EXPO_PUBLIC_API_BASE` to an address the device or emulator can reach — `localhost` on a phone is the phone itself. Read `mobile/AGENTS.md` first (it requires reading the versioned Expo 57 docs), and `mobile/DEVICE_TESTING.md` for device workflows **[unverified — not reviewed for this wiki]**.

## 4. Optional: secret-scan hook

```bash
git config core.hooksPath .githooks
```

`.githooks/pre-commit` runs `gitleaks protect --staged`; if gitleaks is not installed it prints a warning and lets the commit through (CI is the hard gate).

## 5. Verify your setup

Run the same checks as CI (details in [Testing Guide](Testing-Guide) and [CI/CD](CI-CD)):

| Workspace | Commands |
| --- | --- |
| `server/` | `npx prisma generate`, `npm run lint`, `npm test` |
| `client/` | `npm run lint`, `npm test`, `npm run build` |
| `mobile/` | `npm run lint`, `npm run typecheck`, `npm test` |

## Common first-run problems

| Symptom | Cause |
| --- | --- |
| `FATAL: GEMINI_API_KEY is not set` | Missing key in `server/.env` |
| `FATAL: JWT_SECRET is too short or is still the .env.example placeholder` | Use 32+ random characters |
| `FATAL: NODE_ENV=production but CORS_ORIGINS is empty` | Set an origin allow-list when running with `NODE_ENV=production` |
| Browser shows "Failed to fetch" | Server not running, wrong `VITE_API_BASE`, or (in production mode) origin not in `CORS_ORIGINS` |
| Prisma "table does not exist" | Migrations not applied: `npx prisma migrate deploy` |
| A feature button is missing | Both the server flag and the client/mobile flag must be on |
