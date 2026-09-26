# Development Guidelines

Sources: the repository's `CLAUDE.md` and `mobile/AGENTS.md`, plus conventions visible in the code at commit `82b5cdd`. Back to [Home](Home).

## Working principles

- **Read before changing.** Follow the real call path (route → middleware → lib/service → Prisma). Don't infer behavior from the README or from old docs; verify in the code.
- **Smallest correct change.** No new abstraction, dependency or config knob unless the task needs it. Don't refactor or reformat lines you aren't changing.
- **Match the local style.** `server/` is CommonJS; `client/` and `mobile/` are ESM/TSX. Follow the file you are editing.
- **Define "done" first**, then run the matching verification gate (below) and report real results. If something cannot be verified (needs a device, a live key, a deployed environment), say so.
- **Debug from evidence.** Reproduce or inspect the failure, classify it (application code, the test itself, environment/secrets, build system, infrastructure), fix the root cause, then run the wider gate rather than only the failing test.

## Verification gates (same as CI)

| Workspace | Gate |
| --- | --- |
| `server/` | `npx prisma generate` → `npm run lint` → `npm test` |
| `client/` | `npm run lint` → `npm test` → `npm run build` (the build is the type-check) |
| `mobile/` | `npm run lint` → `npm run typecheck` → `npm test` |

There is no root `package.json`; `cd` into the workspace first. Before touching anything under `mobile/`, read `mobile/AGENTS.md` (it requires consulting the versioned Expo 57 docs, and takes precedence over general guidance).

## Security invariants

These hold in the current code. Do not regress them. **Never weaken authentication, RBAC, Zod validation, rate limiting, safety guards or production behavior to make a test pass** — if a test only passes with a control relaxed, fix the test or the code.

1. **Gemini API key is server-side only.** It is read in `server/src/index.js` and used in `server/src/gemini.js`; it must never reach `client/` or `mobile/`.
2. **Trusted vs untrusted content.** Instructions go in `systemInstruction`; teacher input and resource content go in `contents` as delimited untrusted text. Never concatenate user content into a system instruction.
3. **Admin routes** stay behind `requireRole(...)`. Analytics and user lists stay scoped by role (own school / district / all).
4. **Ownership.** Resources, history and classroom data are owner-scoped; missing and not-yours both return **404**.
5. **Validate every request body with Zod**, mostly `.strict()`. A new endpoint gets a schema.
6. **Auth design.** bcrypt-hashed passwords, short-lived access JWTs, rotating and revocable refresh tokens (hashed at rest), lockout after repeated failures. (`CLAUDE.md` calls these "PINs"; the code uses passwords — see [Home](Home#known-documentation-discrepancies).)
7. **Never commit secrets.** gitleaks is a hard CI gate on new commits; enable the local hook with `git config core.hooksPath .githooks`. Real `.env` files are git-ignored.
8. **Database is SQLite via Prisma.** The Postgres migration is planned but not sanctioned; don't start it unasked.

## Git workflow

- Conventional Commits: `feat:`, `fix:`, `docs:`, `chore:`.
- Work on a feature branch and open a PR into `main`; don't commit directly to `main`.
- Leave unrelated working-tree changes alone; never stage or revert what you didn't touch.
- When finishing, list the files changed and summarize what and why.

## Adding a server endpoint (checklist)

1. Put the route in the matching file under `server/src/routes/` (or a new router mounted in `index.js`, **before** the error handler).
2. Wrap the handler in `asyncHandler` so rejections reach the error handler.
3. Add `authRequired`, then `requireRole(...)` if role-restricted, then the feature gate if the feature is flagged.
4. Define a Zod schema for the body, preferably `.strict()`.
5. For per-user data: filter by the caller's id (or `teacherId` for classroom data) and return 404 when the record isn't theirs.
6. Choose a rate limiter. Mount it in `index.js` **before** the router. Note that `app.use('/path', …)` matches path segments, so `/generate` does not cover `/generate-set` (see [Backend and API Reference](Backend-and-API-Reference#rate-limits)).
7. Don't echo raw error messages or stacks to clients.
8. If it calls Gemini, use `sendAiError` for error mapping and go through `GeminiService` (see [AI Gemini Integration](AI-Gemini-Integration)).
9. Add tests using the helpers in `server/test/helpers/` and update the [Backend and API Reference](Backend-and-API-Reference).

## Adding a feature flag

1. Add a `read<Feature>Flags` reader and defaults (default **off**) in `server/src/lib/flags.js`, following the existing pattern; `*_ALLOWED_SCHOOL_CODES` empty means all schools.
2. Gate the routes with a `require<Feature>Enabled()` middleware that returns 503 with a `code`, and fail closed on database errors.
3. Add the variable to `server/.env.example` and, for UI, the `VITE_*` / `EXPO_PUBLIC_*` variable to the matching `.env.example` and `config.ts`.
4. To make it runtime-overridable, add an entry to `ADMIN_SETTINGS_REGISTRY` in `server/src/lib/systemSettings.js` and a row in the client's Admin Settings list. That registry is the only allow-list of what the admin settings API can touch.
5. Update the [Configuration Reference](Configuration-Reference).

## Deliberately duplicated vocabularies

Some closed lists are duplicated across server, client and mobile on purpose (role names in `lib/roles.js`, notification types in `lib/notificationTypes.js` and the client's `config.ts`, languages/grades/subjects). Comments in the code say "change both in the same commit", and there are drift tests for some (`server/test/assistant/contractDrift.test.js`, `server/test/actions/vocabDrift.test.js`). When you change one copy, search for the others.

## Database changes

Edit `schema.prisma`, run `npm run migrate` to create a migration, commit the generated migration folder, and never edit a migration that has already been applied. Keep to SQLite features. See [Database and Prisma](Database-and-Prisma).

## Documentation

- Update this wiki when you change routes, environment variables, roles or deployment behavior, and mark anything you could not verify.
- Historical and planning documents in `docs/` are design history, not current reference; several are stale.
- Don't rely on `README.md` for facts — verify against the code (see the discrepancy table on [Home](Home)).
