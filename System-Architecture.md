# System Architecture

Verified against commit `82b5cdd`. Back to [Home](Home).

## Component overview

```mermaid
flowchart LR
  Web["client/ — React SPA + PWA"] -->|HTTPS JSON, Bearer JWT| API
  Mobile["mobile/ — Expo app"] -->|HTTPS JSON, Bearer JWT| API
  Web <-.->|Socket.IO| API
  Mobile <-.->|Socket.IO| API
  subgraph Server["server/ — one Node process"]
    API["Express app (src/index.js)"] --> Routes["routes/*"]
    Routes --> Lib["lib/, assistant/, actions/, learningRepresentation/"]
    Lib --> Prisma["Prisma client (lib/db.js)"]
    API --- IO["Socket.IO (lib/socketServer.js)"]
  end
  Prisma --> DB[("SQLite file")]
  Lib -->|x-goog-api-key| Gemini["Google Gemini API"]
  Lib -->|Brevo HTTP API| Email["Password-reset email"]
  Lib -->|expo-server-sdk| Push["Expo push service"]
  Web -->|ID token| Google["Google Sign-In"]
  API -->|verifyIdToken| Google
```

The server is a **single Node process** that serves REST and Socket.IO on the same port (`http.createServer(app)` in `src/index.js`). There is no separate worker: the only background job is a `setInterval` in `index.js` that runs the teacher-attendance checkout-reminder sweep, and it starts only when the file is run directly (not under tests).

## Server request lifecycle

Order of middleware in `server/src/index.js`:

1. `app.set('trust proxy', 1)` — one proxy hop is trusted so `req.ip` (used by rate limiters) is correct behind a PaaS proxy.
2. `helmet()`.
3. `cors()` — registered **before** the body parser on purpose, so even a malformed-JSON 400 carries CORS headers. In production only origins in `CORS_ORIGINS` are allowed; outside production any origin is reflected. Requests with no `Origin` header are allowed.
4. JSON body parser: 16 kb by default; 64 kb for `/api/resources*` and `/api/queries/:id/classroom-artifacts`.
5. `GET /api/health`.
6. Routers, each mounted with its own rate limiter (see [Backend and API Reference](Backend-and-API-Reference#rate-limits)).
7. Global error handler: malformed JSON → 400 (logs the shape, never the body); anything else → generic 500 with no message or stack.

Route handlers are wrapped in `lib/asyncHandler.js` so rejected promises reach the error handler instead of crashing the process.

Typical authenticated call: `authRequired` (verify JWT, no DB read) → optional `requireRole(...)` → optional feature gate (`require…Enabled()`) → Zod parse of the body → Prisma → JSON response.

## Client and mobile

| Aspect | Web (`client/`) | Mobile (`mobile/`) |
| --- | --- | --- |
| Routing | React Router 6; signed-out and signed-in route trees in `src/App.tsx` | React Navigation (`src/navigation/`) |
| Session storage | `localStorage`, synced across tabs (`src/auth.tsx`, `src/lib/authStorageSync.ts`) | `expo-secure-store` (`src/api/session.ts`) |
| API base | `VITE_API_BASE` (a bare origin gets `/api` appended by `normalizeApiBase`), default `http://localhost:3000/api` | `EXPO_PUBLIC_API_BASE`, default `http://localhost:3000/api` |
| Feature visibility | Build-time `VITE_*_ENABLED` flags **plus** live `featureFlags` returned by login/`/auth/me` | Build-time `EXPO_PUBLIC_*` flags |
| Extras | PWA (`vite-plugin-pwa`; `/api/*` is `NetworkOnly`), Google Analytics (`VITE_GA_MEASUREMENT_ID`), prerendered public pages | Expo push, Google auth via `expo-auth-session`, PDF export |

The client build (`npm run build`) runs `tsc -b && vite build && node scripts/prerender.mjs`. The prerender step renders the public routes (`/`, `/terms`, `/privacy`, and the pages in `src/seo/pages.ts`) to static HTML and writes `sitemap.xml` and `404.html`.

The client's `assistant/` folder is the browser half of the [AI Action Router](AI-Action-Router).

## Feature-flag layers

A feature can be controlled at up to four levels. The server is authoritative; the client and mobile flags only decide whether UI is shown.

1. **Server env kill switch** — `<FEATURE>_ENABLED`, default `false` for every feature (see `server/src/lib/flags.js`).
2. **Server school allow-list** — `<FEATURE>_ALLOWED_SCHOOL_CODES`. Empty means *all schools*; it is a filter, `ENABLED` is the gate.
3. **Runtime override** — `SystemSetting` rows editable by a `super_admin` at `/api/admin/feature-flags`, no redeploy. Only two settings are in the registry (`server/src/lib/systemSettings.js`): `learning-representation` (boolean) and `assistant-allowed-roles` (role list). The env value is the fallback if no row exists or the row is unreadable. Every read is a fresh query, with no cache.
4. **Client/mobile build flag** — `VITE_*_ENABLED` / `EXPO_PUBLIC_*_ENABLED`.

Gated routes answer **503** with a `code` such as `CLASSROOM_MANAGEMENT_DISABLED` when off. The assistant and Learning Representation are the exceptions: they degrade to a normal "not for you" response instead of an error (see their pages).

## Process-local state (single-instance assumption)

These live in memory and reset on restart. With more than one server instance each instance keeps its own copy:

- `express-rate-limit` counters (default memory store)
- AI Action Router per-user daily budget, event budget and circuit breaker (`server/src/assistant/budget.js`, `breaker.js`)
- Attachment and Learning Representation daily budgets, and the Learning Representation render cache
- Gemini API-key cooldown state (`GeminiKeyPool`)

SQLite itself is a single-writer file database, which is the other reason the deployment is single-instance. A PostgreSQL migration is documented as a plan in `docs/postgres-migration-plan.md` and has **not** been done.

## Realtime

`lib/socketServer.js` attaches Socket.IO at path `/socket.io`. A client must pass a valid access token in `socket.handshake.auth.token`; the socket joins room `user:<id>` and the server emits to that room. The handshake is rejected when `NOTIFICATIONS_ENABLED` is false, and allowed origins follow the same rule as REST CORS.

## Directory map (server)

| Path | Contents |
| --- | --- |
| `src/index.js` | App wiring, Gemini service instances, limiters, `POST /api/coach`, health |
| `src/gemini.js`, `src/prompts.js` | Gemini client and prompt templates |
| `src/routes/` | One router per feature area |
| `src/middleware/auth.js` | JWT and refresh-token helpers, `authRequired`, `requireRole` |
| `src/lib/` | Flags, config parsing, key pool, limiters, email, push, socket, attendance/fee helpers, exports |
| `src/safety/` | `inputGuard.js`, `outputGuard.js` |
| `src/assistant/`, `src/actions/` | AI Action Router |
| `src/learningRepresentation/` | Visual-representation classifier and renderer |
| `src/attachments/` | Attachment description |
| `prisma/` | Schema and migrations |
| `evals/`, `tools/` | Router evaluation harness; operational scripts |
| `test/` | Vitest suites and helpers |
