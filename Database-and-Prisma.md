# Database and Prisma

Verified against `server/prisma/schema.prisma` and `server/prisma/migrations/` at commit `82b5cdd`. Back to [Home](Home).

## Setup

- ORM: Prisma 6 (`@prisma/client`, `prisma`), client generated with `prisma-client-js`.
- Datasource: **SQLite** (`provider = "sqlite"`, also pinned in `migrations/migration_lock.toml`), URL from `DATABASE_URL` (example: `"file:./dev.db"`, resolved relative to `server/prisma/`).
- One shared client: `server/src/lib/db.js` exports a single `PrismaClient`.
- **Postgres is not in use.** `docs/postgres-migration-plan.md` is a plan only. The project's rule is not to start it unasked.
- `.gitignore` excludes `prisma/*.db`, `*.db-journal`, `*.db.backup*`, `*.sqlite*` because a copy of the database holds real emails and password hashes.

## Commands (run in `server/`)

| Command | Use |
| --- | --- |
| `npx prisma generate` (`npm run generate`) | Regenerate the client. CI runs it before lint/test |
| `npx prisma migrate deploy` | Apply committed migrations. `npm start` runs this on every boot |
| `npm run migrate` (`prisma migrate dev`) | Create/apply a new migration during development |
| `npm run studio` | Prisma Studio |
| `npm run seed` | Demo schools/users; refuses when `NODE_ENV=production` |

## Conventions in the schema

- IDs are `cuid()` strings.
- **Enums are not used.** `role`, `status`, `type` and similar are plain strings whose allowed values live in application code (for example `lib/roles.js`, `lib/notificationTypes.js`, `RESOURCE_TYPES` in `routes/resources.js`). The schema comments list the values.
- **JSON is stored as strings** (for example `Query.context`, `User.preferences`, `Event.metadata`, `Resource.structured`) and parsed in code.
- Only `Conversation` and `Message` declare `onDelete: Cascade`; other relations have no cascade, so deleting a parent requires deleting children first (for example `DELETE /queries` removes feedback and queries in one transaction).
- Some references are deliberately soft (no foreign key), e.g. `Resource.sourceQueryId`.

## Models

| Group | Model | Notes |
| --- | --- | --- |
| Tenancy | `School` | Unique `code`; optional `district`, `state`. `district` drives `resource_person` scope |
| | `User` | Unique `(schoolId, email)` — the same email may exist at several schools. `role`, `status` (`active` / `pending` / `rejected`), `passwordHash`, `googleSub` (indexed), `failedLoginCount`, `lockedUntil`, `preferences` (JSON string). `pinHash` is legacy and unused |
| | `ProfilePicture` | Image bytes in their own table so ordinary user queries never load them |
| Auth | `Session` | Refresh-token session: unique `tokenHash` (SHA-256), `expiresAt`, `revokedAt`, `replacedBy`, `userAgent`, `lastUsedAt` |
| | `PasswordResetToken` | One-time reset tokens |
| Coach | `Query` | One AI answer: `queryText`, `responseText`, `language`, `context`, `responseTimeMs`, `finishReason`, `classroomPlan`, `classroomArtifacts`, `title`, `pinned` |
| | `Feedback` | Thumbs up/down on a `Query` |
| | `Event` | Rare-incident and analytics log (`type`, JSON `metadata`). Types written by current code include `ai_safety_flag`, `classroom_mode_planned`, `classroom_artifact_saved`, `feature_flag_updated`, `user_role_changed`, `user_approved`, `user_rejected` and the `ai_*` reliability events |
| | `Conversation`, `Message` | Defined and indexed, but **no code under `server/src` reads or writes them** (verified by search). Treat as unused **[unverified beyond a source search]** |
| Library | `Resource` | `type`, `title`, `grade`, `subject`, `language`, markdown `content`, JSON `structured`, `sourceQueryId`. Indexed by `userId`, `(userId, type)` |
| Support | `SupportTicket`, `SupportNote` | Tickets from teachers; internal notes by super admins |
| Runtime config | `SystemSetting` | `key` → string `value`; backs the admin feature-flag overrides |
| Notifications | `Notification` | Per-recipient, indexed by `(recipientId, read)` and `(recipientId, createdAt)` |
| | `DeviceToken` | One row per installed app instance for Expo push |
| Classroom | `SchoolClass`, `Student` | Scoped by `teacherId`, never `schoolId` |
| | `AttendanceRecord` | Unique `(studentId, date)` |
| | `FeeRecord` | Unique `(studentId, period)` |
| Teacher attendance | `SchoolAttendanceConfig` | Per-school configuration |
| | `TeacherAttendance` | Unique `(userId, date)` |
| | `TeacherAttendanceReview`, `SchoolHoliday` (unique `(schoolId, date)`), `TeacherAttendanceActivityLog` | Review actions, holidays, audit log |

Read the schema comments before changing a model — many record the reason a column or index exists.

## Migrations

21 migrations, applied in name order:

`init` → `add_teacher_preferences` → `add_sessions` → `add_conversations_and_messages` → `add_resources` → `add_email_password_auth` → `add_support_ticket` → `add_support_notes_and_admin_indexes` → `add_classroom_plan_to_query` → `add_classroom_artifacts_to_query` → `add_profile_picture` → `add_system_settings` → `add_query_title_pinned` → `add_notifications` → `add_classroom_management` → `add_device_tokens` → `add_fee_amounts` → `add_teacher_attendance` → `add_weekly_off_days` → `add_teacher_attendance_activity_log` → `add_checkout_reminder_settings`.

Never edit an applied migration; add a new one. The email/password migration toggles `PRAGMA foreign_keys` because SQLite table rebuilds need it.

## Scoping rules enforced in code

- History and resources: filtered by `userId = req.user.id`; not-yours returns 404.
- Classroom data: `teacherId` on every class/student/attendance/fee row; helpers `findOwnedClass` / `findOwnedStudent` in `routes/classroom.js`.
- Admin lists and analytics: `schoolScope()` in `routes/admin.js` (see [Authentication and Authorization](Authentication-and-Authorization#tenant-scoping)).

## Operational notes

- SQLite is single-writer. `Event` is a rare-incident table that several request paths write to, which is why router telemetry is capped at two rows per routed session (`server/src/assistant/README.md`).
- Backup, restore and the production database location are **not defined in the repository** — see [Deployment and Operations](Deployment-and-Operations).
- Tests never touch this database; they create `server/test/.tmp-test.db` (see [Testing Guide](Testing-Guide)).
