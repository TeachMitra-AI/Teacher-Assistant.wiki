# Backend and API Reference

Generated from the route files in `server/src/routes/` and `server/src/index.js` at commit `82b5cdd`. Back to [Home](Home).

All paths are relative to the API base (`http://localhost:3000` locally). Everything is under `/api`. Bodies are JSON unless noted. Errors are `{ "error": "message" }`, often with a machine-readable `code`.

**Auth column:** `—` public · `JWT` any signed-in user (`Authorization: Bearer <access token>`) · a role list means `requireRole(...)` as well.
**Flag column:** the feature gate. When off, the route answers `503` with the listed `code`.

Request-body detail (field names, limits) lives in the Zod schemas at the top of each route file; this page does not duplicate them. Most schemas are `.strict()`, so unknown fields are rejected.

## Conventions

- **Ownership:** history, resources and classroom data are owner-scoped. A missing record and someone else's record both return **404** so existence is not leaked.
- **Pagination:** admin/notification lists take `page` (default 1) and `limit` (default 25, max 100) and return `{ items, total, page, limit }` under a resource-named key. `GET /queries` takes `limit` (default 20, max 50); `GET /resources` takes `limit` (default 50, max 100).
- **Roles:** `ADMIN_ROLES` in `routes/admin.js` = `school_admin`, `resource_person`, `super_admin`.
- **Admin scoping:** `super_admin` sees everything; `school_admin` only their own school; `resource_person` every school in their school's `district` (or just their own school if it has no district). `teacher` gets an empty scope.

## Health and Coach (`server/src/index.js`)

| Method | Path | Auth | Flag | Notes |
| --- | --- | --- | --- | --- |
| GET | `/api/health` | — | — | `{ status: "ok", timestamp }` |
| POST | `/api/coach` | JWT | — | Body: `query` (1–500 chars, required), `context` (`grade`, `subject`, `classroomType`, `issueType`; each truncated to 60), `language` (must be a supported code, default `en`), `classroomMode` (bool). Returns `{ success, text, …, context, queryId, requestId }`, plus `classroom` and `classroomMode` when Classroom Mode ran. Persists a `Query` row; writes an `Event` for suspected prompt injection. Error mapping in `lib/sendAiError.js` |

### AI error mapping (`lib/sendAiError.js`)

Used by Coach and the other Gemini-backed routes.

| Condition | Status | `code` |
| --- | --- | --- |
| Input or output blocked by safety | 422 | `SAFETY_BLOCKED` |
| Overall deadline or per-call timeout | 504 | `TIMEOUT` |
| Gemini 429 (all keys exhausted) | 429 | `RATE_LIMITED` |
| Gemini 401/403 | 502 | `UPSTREAM_AUTH` |
| Anything else upstream | 502 | `UPSTREAM_UNAVAILABLE` |

## Auth — `/api/auth` (router: `routes/auth.js`)

The whole prefix has the auth limiter. See [Authentication and Authorization](Authentication-and-Authorization) for behavior.

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| POST | `/auth/register` | — | Create a `teacher` (status `active`). Optional `schoolCode`, default school `RAMPUR01` |
| POST | `/auth/login` | — | Email + password; optional `schoolId` to disambiguate. 423 when locked. Response includes tokens and `featureFlags` |
| POST | `/auth/google` | — | Google ID-token sign-in/sign-up. 503 if `GOOGLE_CLIENT_ID` is unset |
| POST | `/auth/forgot-password` | — | Emails a reset link (Brevo) |
| POST | `/auth/reset-password` | — | Consumes reset token; revokes all sessions |
| POST | `/auth/refresh` | — | Rotates the refresh token, returns a new access token |
| POST | `/auth/logout` | — | Revokes the presented refresh-token session (and the device push token, if sent) |
| GET | `/auth/sessions` | JWT | Caller's active sessions |
| DELETE | `/auth/sessions/:id` | JWT | Revoke one of the caller's sessions |
| GET | `/auth/me` | JWT | Current user and `featureFlags` |
| PATCH | `/auth/me` | JWT | Update profile / preferences / dismissed tips |
| PATCH | `/auth/me/password` | JWT | Change password (needs current password) |
| POST | `/auth/me/avatar` | JWT | Upload profile picture (multipart; JPEG/PNG/WebP, max 5 MB, magic-byte checked) |
| DELETE | `/auth/me/avatar` | JWT | Remove profile picture |
| GET | `/users/:userId/avatar` | — | Serve a profile picture (`Cache-Control: public, max-age=31536000, immutable`; URL carries a `?v=` cache-buster) |

## History and feedback (`routes/queries.js`)

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| GET | `/queries` | JWT | Caller's history, newest first |
| DELETE | `/queries` | JWT | Delete the caller's entire history (and its feedback) |
| DELETE | `/queries/:id` | JWT | Delete one entry (owner only) |
| PATCH | `/queries/:id` | JWT | Rename / pin an entry (owner only) |
| POST | `/feedback` | JWT | Thumbs up/down on a response |
| GET | `/queries/:id/classroom-artifacts` | JWT | Saved Classroom Mode artifacts for an entry |
| PUT | `/queries/:id/classroom-artifacts` | JWT | Save them (64 kb body limit) |

## Resources — My Library and Generator (`routes/resources.js`)

Resource `type` is one of `lesson_plan`, `classroom_activity`, `assessment`, `explanation`, `general`.

| Method | Path | Auth | Purpose |
| --- | --- | --- | --- |
| GET | `/resources` | JWT | List own resources; filters `type`, `q`, `sourceQueryId`, `limit` |
| POST | `/resources` | JWT | Save a resource |
| GET | `/resources/:id` | JWT | One owned resource (404 if not yours) |
| PATCH | `/resources/:id` | JWT | Update an owned resource |
| DELETE | `/resources/:id` | JWT | Delete an owned resource |
| POST | `/resources/:id/ai-action` | JWT | AI-suggested revision; **never saved** — the client applies it with a `PATCH` |
| POST | `/resources/generate` | JWT | Generate one assessment |
| POST | `/resources/generate-set` | JWT | Generate several assessment artifacts in one call |
| POST | `/resources/generate-lesson-plan` | JWT | Generate a structured lesson plan |

Structured question types (`STRUCTURED_QUESTIONS_ENABLED`) return `503 STRUCTURED_QUESTIONS_DISABLED` from `generate` and `generate-set` when the flag is off. Generation retries when LaTeX validation fails, and a response that fails schema validation is returned as `502 INVALID_AI_RESPONSE`.

## AI Action Router — `/api/assistant` (`routes/assistant.js`)

| Method | Path | Auth | Flag | Purpose |
| --- | --- | --- | --- | --- |
| GET | `/assistant/catalog` | JWT | `ASSISTANT_*` | Role-filtered action catalog. Outside the rollout it returns the inert catalog `{ catalogVersion: 0, actions: [] }` (never an error) |
| POST | `/assistant/interpret` | JWT | `ASSISTANT_*` | Classify an utterance. Outside the rollout: `{ passthrough: true, reason: "disabled" }`. Only 400 is an envelope error; the design forbids 5xx here |
| POST | `/assistant/events` | JWT | `ASSISTANT_*` | Telemetry (prefill delivered, outcome). Writes nothing when the flags are off |

See [AI Action Router](AI-Action-Router).

## Attachments, visuals, support

| Method | Path | Auth | Flag | Purpose |
| --- | --- | --- | --- | --- |
| POST | `/coach/attachment` | JWT | `ATTACHMENTS_ENABLED` (`ATTACHMENTS_DISABLED`) | Multipart file(s); AI description used as Coach context. Limits from `ATTACHMENT_*` variables |
| POST | `/coach/learning-representation` | JWT | Learning Representation (flag + admin override) | A malformed body gets 400. When the feature is disabled or generation fails it still answers 200 with the `verbal_explanation` fallback and `data: null` |
| POST | `/support/tickets` | JWT | `HELP_SUPPORT_ENABLED` (`HELP_SUPPORT_DISABLED`) | Bug report / feedback ticket |

## Notifications (`routes/notifications.js`)

| Method | Path | Auth | Flag | Purpose |
| --- | --- | --- | --- | --- |
| GET | `/notifications` | JWT | `NOTIFICATIONS_ENABLED` | Caller's notifications (paged) |
| GET | `/notifications/unread-count` | JWT | same | Unread count |
| PATCH | `/notifications/read-all` | JWT | same | Mark all read |
| PATCH | `/notifications/:id/read` | JWT | same | Mark one read |
| POST | `/notifications` | `school_admin`, `resource_person`, `super_admin` | same | Send an announcement. Admin-sendable types: `announcement`, `system_update`, `reminder` |
| POST | `/notifications/device-tokens` | JWT | `MOBILE_PUSH_ENABLED` (`MOBILE_PUSH_DISABLED`) | Register an Expo push token |
| DELETE | `/notifications/device-tokens/:token` | JWT | same | Unregister it |

The remaining notification types (`lesson_generated`, `assessment_ready`, `report_ready`) are created only by server code.

## Classroom management (`routes/classroom.js`)

Flag `CLASSROOM_MANAGEMENT_ENABLED` (`CLASSROOM_MANAGEMENT_DISABLED`), auth JWT on all routes. Data is scoped to the teacher (`teacherId`), not the school.

| Method | Path | Purpose |
| --- | --- | --- |
| GET, POST | `/classroom/classes` | List (`?includeArchived=true`) / create |
| GET, PATCH, DELETE | `/classroom/classes/:classId` | Read / update (incl. `archived`, `feeAmount`) / delete |
| GET, POST | `/classroom/classes/:classId/students` | List / add |
| PATCH, DELETE | `/classroom/students/:studentId` | Update / delete |
| GET, POST | `/classroom/classes/:classId/attendance` | Read / bulk-mark a day |
| GET | `/classroom/classes/:classId/attendance/summary` | Summary |
| GET | `/classroom/classes/:classId/attendance/history` | History |
| GET | `/classroom/classes/:classId/attendance/export` | Export (file download) |
| GET | `/classroom/students/:studentId/attendance/history` | One student's history |
| GET | `/classroom/classes/:classId/fees` | Fee records |
| PATCH | `/classroom/students/:studentId/fees/:period` | Update a period's fee |
| GET | `/classroom/classes/:classId/fees/export` | Fee report export |
| GET | `/classroom/analytics/overview` | Cross-class analytics |
| GET | `/classroom/analytics/classes/:classId` | One class's analytics |

Fee and attendance exports are file downloads (CSV/Excel helpers in `lib/csv.js`, `lib/feeReportExcel.js`); `Content-Disposition` is exposed to browsers through CORS.

## Teacher attendance (`routes/teacherAttendance.js`)

Flag `TEACHER_ATTENDANCE_ENABLED` (`TEACHER_ATTENDANCE_DISABLED`). "Any" = any signed-in role in the rollout; "school_admin" = `requireRole('school_admin')` only.

| Method | Path | Who | Purpose |
| --- | --- | --- | --- |
| POST | `/teacher-attendance/check-in` | any | Check in |
| POST | `/teacher-attendance/check-out` | any | Check out |
| GET | `/teacher-attendance/today` | any | Own record for today |
| GET | `/teacher-attendance/history` | any | Own history |
| GET | `/teacher-attendance/school-config` | any | School's attendance configuration |
| GET | `/teacher-attendance/holidays` | any | School holidays |
| GET | `/teacher-attendance/today-summary` | school_admin | School-wide today summary |
| GET | `/teacher-attendance/school-history` | school_admin | School-wide history |
| GET | `/teacher-attendance/school-history/export` | school_admin | Export |
| GET | `/teacher-attendance/school-history/:userId` | school_admin | One teacher's history |
| POST | `/teacher-attendance/:id/review` | school_admin | Review a flagged day |
| PUT | `/teacher-attendance/school-config` | school_admin | Update configuration |
| POST, PUT, DELETE | `/teacher-attendance/holidays[/:id]` | school_admin | Manage holidays |
| GET | `/teacher-attendance/activity-log` | school_admin | Activity log |

A teacher's own view omits the evidence fields (raw GPS, device id).

## Admin (`routes/admin.js`, `adminSettings.js`, `adminSupport.js`)

| Method | Path | Roles | Purpose |
| --- | --- | --- | --- |
| GET | `/admin/analytics` | ADMIN_ROLES | Usage analytics, scoped |
| GET | `/admin/schools` | `super_admin` | List schools |
| POST | `/admin/schools` | `super_admin` | Create a school |
| GET | `/admin/users` | ADMIN_ROLES | Scoped user list; filters `role`, `status`, `schoolId`, `q` |
| GET | `/admin/users/pending` | ADMIN_ROLES | Scoped pending users |
| PATCH | `/admin/users/:id/approve` | `school_admin`, `super_admin` | Approve a pending user |
| PATCH | `/admin/users/:id/reject` | `school_admin`, `super_admin` | Reject a pending user |
| PATCH | `/admin/users/:id/role` | `super_admin` | Change role (cannot change your own → 403) |
| POST | `/admin/users/:id/revoke-sessions` | ADMIN_ROLES | Revoke a user's sessions (scope-checked) |
| GET | `/admin/feature-flags` | `super_admin` | List admin-toggleable settings and their effective values |
| PATCH | `/admin/feature-flags/:id` | `super_admin` | Set an override (`:id` must be in the registry) |
| GET | `/admin/support/tickets` | `super_admin` | Ticket list |
| GET | `/admin/support/tickets/stats` | `super_admin` | Ticket stats |
| GET | `/admin/support/tickets/:id` | `super_admin` | One ticket |
| PATCH | `/admin/support/tickets/:id/status` | `super_admin` | Change status |
| POST | `/admin/support/tickets/:id/notes` | `super_admin` | Add an internal note |

## Rate limits

Limiters use `express-rate-limit` with the default per-IP memory store. The window is `RATE_LIMIT_WINDOW_MINUTES` (default 15) except the auth limiter, which is a fixed 15 minutes. "Prod / other" is `NODE_ENV=production` versus anything else.

| Applies to | Env override | Prod / other |
| --- | --- | --- |
| `POST /api/coach` | `RATE_LIMIT_MAX_REQUESTS` | 60 / 300 |
| `/api/auth/*` | `AUTH_RATE_LIMIT_MAX_REQUESTS` | 30 / 300 |
| `/api/auth/me/avatar` (in addition to auth) | none (hard-coded) | 20 / 300 |
| `/api/resources/generate` (and `generate/…`) | `RESOURCE_GENERATE_RATE_LIMIT_MAX` | 30 / 600 |
| `/api/assistant/*` | `ASSISTANT_RATE_LIMIT_MAX_REQUESTS` | 120 / 600 |
| `/api/coach/attachment` | `ATTACHMENT_RATE_LIMIT_MAX_REQUESTS` | 20 / 300 |
| `/api/coach/learning-representation` | `LEARNING_REPRESENTATION_RATE_LIMIT_MAX_REQUESTS` | 60 / 600 |
| `/api/support/tickets` | `SUPPORT_RATE_LIMIT_MAX_REQUESTS` | 20 / 300 |
| `POST /api/notifications*` | `NOTIFICATIONS_SEND_RATE_LIMIT_MAX_REQUESTS` | 20 / 300 |
| `/api/classroom/*` | `CLASSROOM_MANAGEMENT_RATE_LIMIT_MAX_REQUESTS` | 300 / 1200 |
| `/api/teacher-attendance/*` | `TEACHER_ATTENDANCE_RATE_LIMIT_MAX_REQUESTS` | 300 / 1200 |

**Observation (verified by test):** the generate limiter is mounted at `/api/resources/generate` with `app.use`, which matches `/generate` and `/generate/…` but **not** `/generate-set` or `/generate-lesson-plan`. Those two routes, `POST /resources/:id/ai-action`, and the admin, queries, resources CRUD and feedback routes have no rate limiter of their own. Whether that is intended is **[unverified]**.

Also: `POST /api/coach` and the `/api/coach/attachment` and `/api/coach/learning-representation` sub-paths are limited separately; the `/api/coach` limiter is attached to the one `POST /api/coach` route only.
