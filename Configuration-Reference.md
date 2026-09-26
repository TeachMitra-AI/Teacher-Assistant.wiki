# Configuration Reference

Generated from `server/.env.example`, `client/.env.example`, `mobile/.env.example`, and the code that reads each variable (`server/src/index.js`, `server/src/lib/flags.js`, the route files, `client/src/config.ts`, `mobile/src/config.ts`) at commit `82b5cdd`. Back to [Home](Home).

## How the server reads configuration

- `dotenv` loads `server/.env` at boot (`require('dotenv').config()`). The real `.env` is git-ignored; **never commit it**.
- **Integers** go through `parseIntEnv` (`lib/config.js`): an invalid value uses the default, an out-of-range value is **clamped**, both with a startup warning — a typo never crashes the server.
- **Booleans** (`lib/flags.js`) accept `true/1/yes/on` and `false/0/no/off`; anything else warns and uses the default.
- **Lists** (`*_ALLOWED_SCHOOL_CODES`, `ASSISTANT_ALLOWED_ROLES`) are comma-separated. For school codes, **empty means all schools** — it is a filter; `*_ENABLED` is the gate.
- Two variables are fatal when bad: `GEMINI_API_KEY` and `JWT_SECRET`. `CORS_ORIGINS` is fatal when empty under `NODE_ENV=production`.
- Most feature flags are re-read on each request; a process restart is still needed to change an environment variable. `CLASSROOM_MODE_*` and the values that construct Gemini services, budgets and limiters are read **once at boot**.

"Prod / other" below means `NODE_ENV=production` versus anything else.

## Server (`server/.env`)

### Core

| Variable | Default | Purpose |
| --- | --- | --- |
| `NODE_ENV` | unset | `production` enables the CORS allow-list and lower rate-limit defaults, and blocks `npm run seed`. Tests set `test` |
| `PORT` | `3000` | Listening port |
| `DATABASE_URL` | `"file:./dev.db"` (example) | Prisma SQLite URL, relative to `server/prisma/` |
| `CORS_ORIGINS` | empty | Comma-separated allowed origins. **Required** in production; ignored (any origin reflected) otherwise. Also governs Socket.IO origins |

### Authentication and email

| Variable | Default | Purpose |
| --- | --- | --- |
| `JWT_SECRET` | none, **required** | ≥ 32 characters, not the placeholder |
| `ACCESS_TOKEN_TTL` | `15m` | Access-JWT lifetime |
| `REFRESH_TOKEN_TTL_DAYS` | `7` | Refresh-token session lifetime |
| `LOGIN_MAX_ATTEMPTS` | `5` | Failures before lockout |
| `LOGIN_LOCKOUT_MINUTES` | `15` | Lockout duration |
| `PASSWORD_RESET_TTL_MINUTES` | `60` | Reset-link lifetime |
| `GOOGLE_CLIENT_ID` | empty | Audience for Google ID-token verification. Unset → `POST /auth/google` returns 503 `google_not_configured` |
| `BREVO_API_KEY` | empty | Brevo transactional email. **Not fatal** if unset (email is skipped) |
| `EMAIL_FROM` | `Teacher Assistant <no-reply@example.com>` | Sender; must be a verified Brevo sender in practice |
| `APP_URL` | `http://localhost:5173` | Frontend base used to build reset links (trailing slash stripped) |

### Gemini (Coach and shared)

| Variable | Default | Bounds | Purpose |
| --- | --- | --- | --- |
| `GEMINI_API_KEY` | none, **required** | — | One key, or several comma-separated for failover. **Server-side only** |
| `GEMINI_ENDPOINT` | `…/v1beta/models/gemini-2.5-flash:generateContent` | — | Coach / generator model URL |
| `LLM_TIMEOUT_MS` | `30000` | 1000–120000 | Per-call timeout |
| `LLM_TOTAL_TIMEOUT_MS` | `60000` | 5000–180000 | Overall deadline per request |
| `LLM_MAX_RETRIES` | `2` | 0–5 | Retries |
| `LLM_MAX_CALLS_PER_REQUEST` | `8` | 1–20 | Shared call budget |
| `LLM_MAX_CONTINUATIONS` | `4` | 0–8 | Continuations for truncated answers (also used by attachments) |
| `LLM_MAX_OUTPUT_TOKENS` | `8192` | 256–8192 | Output cap |
| `GEMINI_KEY_RESET_HOUR_IST` | `12` | 0–23 | Daily quota-reset hour (IST) for rate-limited keys |
| `GEMINI_KEY_RESET_MINUTE_IST` | `30` | 0–59 | Reset minute |
| `GEMINI_KEY_AUTH_COOLDOWN_MS` | `3600000` | 60000–86400000 | Cooldown after 401/403 on a key |

### Rate limiting

| Variable | Default (prod / other) | Notes |
| --- | --- | --- |
| `RATE_LIMIT_WINDOW_MINUTES` | `15` | Window for every limiter except auth (fixed 15 min) |
| `RATE_LIMIT_MAX_REQUESTS` | 60 / 300 | `POST /api/coach` |
| `AUTH_RATE_LIMIT_MAX_REQUESTS` | 30 / 300 | `/api/auth/*` |
| `RESOURCE_GENERATE_RATE_LIMIT_MAX` | 30 / 600 | `/api/resources/generate` |
| `ASSISTANT_RATE_LIMIT_MAX_REQUESTS` | 120 / 600 | `/api/assistant/*` |
| `ATTACHMENT_RATE_LIMIT_MAX_REQUESTS` | 20 / 300 | Attachments |
| `LEARNING_REPRESENTATION_RATE_LIMIT_MAX_REQUESTS` | 60 / 600 | Learning Representation |
| `SUPPORT_RATE_LIMIT_MAX_REQUESTS` | 20 / 300 | Support tickets |
| `NOTIFICATIONS_SEND_RATE_LIMIT_MAX_REQUESTS` | 20 / 300 | `POST /api/notifications*` |
| `CLASSROOM_MANAGEMENT_RATE_LIMIT_MAX_REQUESTS` | 300 / 1200 | Classroom |
| `TEACHER_ATTENDANCE_RATE_LIMIT_MAX_REQUESTS` | 300 / 1200 | Teacher attendance |

All are integers clamped to 1–100000. The avatar limiter (20 / 300) has no variable.

### Feature flags

All default to **off / empty**. `*_ALLOWED_SCHOOL_CODES` empty = all schools.

| Feature | Enable | School allow-list | Other |
| --- | --- | --- | --- |
| Classroom management | `CLASSROOM_MANAGEMENT_ENABLED` | `CLASSROOM_MANAGEMENT_ALLOWED_SCHOOL_CODES` | |
| Classroom Mode (Coach artifacts) | `CLASSROOM_MODE_ENABLED` | `CLASSROOM_MODE_ALLOWED_SCHOOL_CODES` | Costs extra AI calls per Coach turn |
| Teacher attendance | `TEACHER_ATTENDANCE_ENABLED` | `TEACHER_ATTENDANCE_ALLOWED_SCHOOL_CODES` | |
| Attachments | `ATTACHMENTS_ENABLED` | `ATTACHMENT_ALLOWED_SCHOOL_CODES` | see below |
| Help and Support | `HELP_SUPPORT_ENABLED` | `HELP_SUPPORT_ALLOWED_SCHOOL_CODES` | |
| Learning Representation | `LEARNING_REPRESENTATION_ENABLED` (admin-overridable) | `LEARNING_REPRESENTATION_ALLOWED_SCHOOL_CODES` | `LEARNING_REPRESENTATION_DAILY_BUDGET_PER_USER` (50, 1–100000) |
| Notifications (in-app + Socket.IO) | `NOTIFICATIONS_ENABLED` | none | |
| Mobile push | `MOBILE_PUSH_ENABLED` | none | `EXPO_ACCESS_TOKEN` (optional; passed to the Expo push client) |
| Structured question types | `STRUCTURED_QUESTIONS_ENABLED` | none | Gates new question types in the generator |
| AI Action Router | `ASSISTANT_ENABLED` | `ASSISTANT_ALLOWED_SCHOOL_CODES` | see below |

### AI Action Router

| Variable | Default | Bounds | Purpose |
| --- | --- | --- | --- |
| `ASSISTANT_ALLOWED_ROLES` | `teacher` | closed role set | Roles that may use it (admin-overridable at runtime) |
| `ASSISTANT_ACTION_GENERATE_ASSESSMENT` | `false` | — | Per-action flag |
| `ASSISTANT_ACTION_OPEN_GENERATOR` | `false` | — | Per-action flag |
| `ASSISTANT_DAILY_BUDGET_PER_USER` | `100` | 1–100000 | Interpret calls per user per day (in memory) |
| `ASSISTANT_BREAKER_429_THRESHOLD` | `5` | 1–100 | 429s that open the breaker |
| `ASSISTANT_BREAKER_WINDOW_MS` | `60000` | 1000–3600000 | Counting window |
| `ASSISTANT_BREAKER_COOLDOWN_MS` | `300000` | 1000–3600000 | Time the breaker stays open |
| `ASSISTANT_EVENT_RETENTION_DAYS` | `90` | — | Read only by `npm run assistant:prune-events`, not by the server |
| `ASSISTANT_GEMINI_ENDPOINT` | `…/models/gemini-flash-lite-latest:generateContent` | — | Fast routing model |
| `ASSISTANT_LLM_TIMEOUT_MS` | `3500` | 1000–10000 | Per call |
| `ASSISTANT_LLM_TOTAL_TIMEOUT_MS` | `5000` | 2000–15000 | Overall |
| `ASSISTANT_LLM_MAX_RETRIES` | `1` | 0–2 | |
| `ASSISTANT_LLM_MAX_CALLS` | `2` | 1–3 | |
| `ASSISTANT_LLM_MAX_OUTPUT_TOKENS` | `512` | 128–1024 | |

### Attachments

| Variable | Default | Bounds | Purpose |
| --- | --- | --- | --- |
| `ATTACHMENT_DAILY_BUDGET_PER_USER` | `20` | 1–100000 | Per user per day (in memory) |
| `ATTACHMENT_MAX_FILE_SIZE_MB` | `8` | 1–20 | Per file |
| `ATTACHMENT_MAX_PDF_PAGES` | `30` | 1–500 | |
| `ATTACHMENT_MAX_FILES` | `5` | 1–10 | Files per request |
| `ATTACHMENT_MAX_TOTAL_SIZE_MB` | `15` | 1–40 | Total per request |
| `ATTACHMENT_GEMINI_ENDPOINT` | `GEMINI_ENDPOINT` | — | Model URL |
| `ATTACHMENT_LLM_TIMEOUT_MS` | `30000` | 1000–120000 | |
| `ATTACHMENT_LLM_TOTAL_TIMEOUT_MS` | `60000` | 5000–180000 | |
| `ATTACHMENT_LLM_MAX_RETRIES` | `2` | 0–5 | |
| `ATTACHMENT_LLM_MAX_CALLS_PER_REQUEST` | `8` | 1–20 | |
| `ATTACHMENT_LLM_MAX_OUTPUT_TOKENS` | `4096` | 256–8192 | |

## Web client (`client/.env`, build-time)

Vite inlines `VITE_*` at **build** time, so changing one requires a rebuild.

| Variable | Default | Purpose |
| --- | --- | --- |
| `VITE_API_BASE` | `http://localhost:3000/api` | API base. A bare origin gets `/api` appended. CI builds with `http://localhost:3000/api` |
| `VITE_GOOGLE_CLIENT_ID` | empty | Enables the Google button |
| `VITE_GA_MEASUREMENT_ID` | empty | Google Analytics |
| `VITE_SUPPORT_WHATSAPP_NUMBER` | empty | Empty hides the WhatsApp support option |
| `VITE_BUILD_ID` | `dev` | Build identifier (attached to support reports) |
| `VITE_ASSISTANT_ENABLED`, `VITE_ATTACHMENTS_ENABLED`, `VITE_HELP_SUPPORT_ENABLED`, `VITE_LEARNING_REPRESENTATION_ENABLED`, `VITE_NOTIFICATIONS_ENABLED`, `VITE_CLASSROOM_MODE_ENABLED`, `VITE_CLASSROOM_MANAGEMENT_ENABLED`, `VITE_TEACHER_ATTENDANCE_ENABLED`, `VITE_STRUCTURED_QUESTIONS_ENABLED` | `false` | UI visibility; only the exact string `true` enables. The server flag remains the authority |

## Mobile (`mobile/.env`, inlined by Expo at build)

| Variable | Default | Purpose |
| --- | --- | --- |
| `EXPO_PUBLIC_API_BASE` | `http://localhost:3000/api` | API base; a physical device needs a reachable address (LAN IP or `adb reverse`) |
| `EXPO_PUBLIC_GOOGLE_ANDROID_CLIENT_ID`, `…_IOS_CLIENT_ID`, `…_WEB_CLIENT_ID` | empty | Google button shows if at least one is set |
| `EXPO_PUBLIC_STRUCTURED_QUESTIONS_ENABLED`, `…_NOTIFICATIONS_ENABLED`, `…_MOBILE_PUSH_ENABLED`, `…_HELP_SUPPORT_ENABLED`, `…_ATTACHMENTS_ENABLED`, `…_CLASSROOM_MODE_ENABLED`, `…_TEACHER_ATTENDANCE_ENABLED` | `false` | UI visibility; only `true` enables |
| `EXPO_PUBLIC_SUPPORT_WHATSAPP_NUMBER` | empty | WhatsApp support number |

`mobile/eas.json` sets `EXPO_PUBLIC_API_BASE` and three flags for the `preview` build profile.

## Feature-flag pairs

| Feature | Server | Web | Mobile |
| --- | --- | --- | --- |
| AI Action Router | `ASSISTANT_ENABLED` | `VITE_ASSISTANT_ENABLED` | none (no mobile assistant flag) |
| Attachments | `ATTACHMENTS_ENABLED` | `VITE_ATTACHMENTS_ENABLED` | `EXPO_PUBLIC_ATTACHMENTS_ENABLED` |
| Help and Support | `HELP_SUPPORT_ENABLED` | `VITE_HELP_SUPPORT_ENABLED` | `EXPO_PUBLIC_HELP_SUPPORT_ENABLED` |
| Learning Representation | `LEARNING_REPRESENTATION_ENABLED` | `VITE_LEARNING_REPRESENTATION_ENABLED` | none |
| Classroom Mode | `CLASSROOM_MODE_ENABLED` | `VITE_CLASSROOM_MODE_ENABLED` | `EXPO_PUBLIC_CLASSROOM_MODE_ENABLED` |
| Classroom management | `CLASSROOM_MANAGEMENT_ENABLED` | `VITE_CLASSROOM_MANAGEMENT_ENABLED` | none found in `mobile/src/config.ts` |
| Teacher attendance | `TEACHER_ATTENDANCE_ENABLED` | `VITE_TEACHER_ATTENDANCE_ENABLED` | `EXPO_PUBLIC_TEACHER_ATTENDANCE_ENABLED` |
| Notifications | `NOTIFICATIONS_ENABLED` | `VITE_NOTIFICATIONS_ENABLED` | `EXPO_PUBLIC_NOTIFICATIONS_ENABLED` |
| Mobile push | `MOBILE_PUSH_ENABLED` | — | `EXPO_PUBLIC_MOBILE_PUSH_ENABLED` |
| Structured questions | `STRUCTURED_QUESTIONS_ENABLED` | `VITE_STRUCTURED_QUESTIONS_ENABLED` | `EXPO_PUBLIC_STRUCTURED_QUESTIONS_ENABLED` |

The web client additionally receives live `featureFlags` from login and `/auth/me` (`getEffectiveFeatureFlags`), which reflect admin overrides; see [System Architecture](System-Architecture#feature-flag-layers).

## Discrepancies found

- `EXPO_PUBLIC_TEACHER_ATTENDANCE_ENABLED` is read in `mobile/src/config.ts` but is **not listed** in `mobile/.env.example`.
- The server verifies Google ID tokens against a single audience (`GOOGLE_CLIENT_ID`), while the mobile app has three platform client IDs. Which client ID the server must be given for the mobile flow is **[unverified]**; `mobile/.env.example` itself says to confirm this during setup.
- `README.md`'s env table predates many of the variables above; use this page.
