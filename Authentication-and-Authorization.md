# Authentication and Authorization

Verified against `server/src/routes/auth.js`, `server/src/middleware/auth.js`, `server/src/lib/roles.js` and `server/src/routes/admin.js` at commit `82b5cdd`. Back to [Home](Home).

## Identity model

- A `User` belongs to one `School`. Email is unique **per school** (`@@unique([schoolId, email])`), so the same email can exist at several schools.
- Credentials are an **email and password**, hashed with bcrypt (cost 10, `bcryptjs`). New passwords must be 8–72 characters (72 is bcrypt's input limit). The old name+PIN scheme is gone; `User.pinHash` is a dead column.
- A user can also be created or signed in with **Google** (`googleSub` on the user).
- `status` is `active`, `pending` or `rejected`. Login returns 403 with `pending_approval` or `registration_rejected` for the latter two.

## Sign-up

`POST /api/auth/register` (`schoolCode` optional):

- With a school code, the user joins that school (invalid code → 400). Without one, the user joins school `RAMPUR01` (`DEFAULT_REGISTRATION_SCHOOL_CODE`); if that school does not exist the request fails with 400.
- The role is always `teacher` and the status is `active` immediately. The `pending`/approve/reject machinery in `routes/admin.js` still exists, but current self-registration does not use it. (A comment in `auth.js` suggests otherwise; the code is what runs.)
- Duplicate email at the school → 409.

`POST /api/auth/google` verifies a Google ID token against `GOOGLE_CLIENT_ID` (503 `google_not_configured` when unset, 401 on a rejected token). For an unknown identity it creates an `active` account and returns 201; a known `googleSub` signs in.

## Sign-in, tokens and sessions

| Item | Behavior |
| --- | --- |
| Login | `POST /auth/login` with `email`, `password`, optional `schoolId`. If the email matches several schools and no `schoolId` is given, the response lists the matching `schools` so the client can ask which one |
| Access token | HS256 JWT, payload `{ sub, role, schoolId, name }`, lifetime `ACCESS_TOKEN_TTL` (default `15m`) |
| Refresh token | Random 32 bytes (base64url). **Only its SHA-256 hash** is stored, in `Session.tokenHash`. Lifetime `REFRESH_TOKEN_TTL_DAYS` (default 7) |
| Refresh | `POST /auth/refresh` marks the presented session revoked, links it to the new one via `replacedBy`, and issues a new pair |
| Reuse detection | Presenting an **already-revoked** refresh token revokes **all** of that user's sessions and returns 401 |
| Logout | `POST /auth/logout` revokes the session; if a `deviceToken` is also sent it is deleted for that user |
| Session list | `GET /auth/sessions`, `DELETE /auth/sessions/:id` (own sessions only) |
| Admin revoke | `POST /admin/users/:id/revoke-sessions` (within the admin's scope) |

`authRequired` verifies the JWT signature and expiry only — **it does not query the database**. Consequently a role change, rejection or session revocation does not stop an already-issued access token until it expires (at most `ACCESS_TOKEN_TTL`, 15 minutes by default). Revocation takes effect at the next refresh.

Boot guards in `middleware/auth.js`: the process exits if `JWT_SECRET` is missing, shorter than 32 characters, or equal to the `.env.example` placeholder.

### Lockout

Each wrong password increments `failedLoginCount`. At `LOGIN_MAX_ATTEMPTS` (default 5) the account is locked for `LOGIN_LOCKOUT_MINUTES` (default 15) and the counter resets; a locked account gets **423**. A successful login clears the counter. Separately, `/api/auth/*` has an IP rate limiter (see [Backend and API Reference](Backend-and-API-Reference#rate-limits)).

### Password reset

`POST /auth/forgot-password` looks up an active account that has a password, stores a hashed one-time token (TTL `PASSWORD_RESET_TTL_MINUTES`, default 60), and emails a link built from `APP_URL` through the Brevo API (`lib/email.js`; requires `BREVO_API_KEY`, sender from `EMAIL_FROM`). `POST /auth/reset-password` redeems it, sets the new password and **revokes every session** for the user.

## Roles

The closed set is defined in `server/src/lib/roles.js` (`APP_ROLES`) and duplicated on purpose in the client, mobile and a few server files — change them together.

| Role | Typical capabilities (from route guards) |
| --- | --- |
| `teacher` | Coach, generator, library, own classroom and attendance data, notifications |
| `school_admin` | Everything a teacher has, plus own-school analytics and user lists, approve/reject pending users, send notifications, teacher-attendance administration |
| `resource_person` | Analytics and user lists across their district, send notifications |
| `super_admin` | All schools; create schools, change roles, admin feature-flag overrides, support inbox |

Guards are declared per route with `requireRole(...)`; the full per-route list is in [Backend and API Reference](Backend-and-API-Reference). The Coach, Generator, Library and history routes require only a valid login, and their data is owner-scoped rather than role-scoped.

### Tenant scoping

`schoolScope(user)` in `routes/admin.js` decides which schools an admin sees:

- `super_admin` → all schools
- `school_admin` → only their own school
- `resource_person` → every school with the same `district` as theirs, or only their own school if it has no district
- anything else → no schools

Role changes: only `super_admin`, and never on yourself (403). A `role` change writes a `user_role_changed` event.

### Ownership rule

Resources, history and classroom data are filtered by the caller's id, and a record that is missing or belongs to someone else returns **404**, identically, so existence is never revealed.

## Where each client keeps the session

- Web: `localStorage`, kept in sync across tabs (`client/src/auth.tsx`, `lib/authStorageSync.ts`).
- Mobile: `expo-secure-store` (`mobile/src/api/session.ts`).
- Sockets: the access token is passed in `socket.handshake.auth.token`.

## Security properties to preserve

See [Development Guidelines](Development-Guidelines#security-invariants). In short: keep bcrypt hashing, hashed refresh tokens with rotation and reuse detection, lockout, `requireRole` on admin routes, Zod validation on request bodies, and 404-not-403 for others' records.
