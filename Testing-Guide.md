# Testing Guide

Verified against the test configuration and suites at commit `82b5cdd`. Back to [Home](Home).

## Summary

| Workspace | Runner | Command | Test files | What CI runs |
| --- | --- | --- | --- | --- |
| `server/` | Vitest 2 + Supertest | `npm test` (`vitest run`) | 93 under `test/` | `npx prisma generate`, `npm run lint`, `npm test` |
| `client/` | Vitest 2 + jsdom + Testing Library | `npm test` | 65 under `src/` | `npm run lint`, `npm test`, `npm run build` |
| `mobile/` | Jest 29 + `jest-expo` + React Native Testing Library | `npm test` (`jest`) | 69 under `src/` | `npm run lint`, `npm run typecheck`, `npm test` |

Run from inside the workspace; there is no root `package.json`. `npm run test:watch` exists on the server. To run one server file: `npx vitest run test/auth.test.js`.

## Server

### Isolation from real data

`test/globalSetup.js` runs once before the suite: it applies the test environment, deletes any old `server/test/.tmp-test.db` (and its `-journal`/`-wal`/`-shm` files), runs `npx prisma migrate deploy` against it, and deletes it again on teardown. `test/helpers/testEnv.js` **always** sets `DATABASE_URL` to that throwaway file regardless of your shell environment, so tests can never reach a real database. It also sets dummy values for `GEMINI_API_KEY`, `JWT_SECRET`, `BREVO_API_KEY` and `GOOGLE_CLIENT_ID`, generous rate-limit ceilings, and short LLM timeouts.

`vitest.config.js` sets `fileParallelism: false` (files share one SQLite file), a 15 s test and hook timeout, and `globals: true`.

### How tests are written

- Route tests import the real Express `app` (`test/helpers/testApp.js` → `src/index.js`) and drive it with Supertest — no listening socket. `src/index.js` only binds a port and starts the reminder timer when run directly.
- Gemini is never called for real. `test/helpers/geminiMock.js` (`mockGeminiFetch`) replaces `fetch` with a queue of canned responses (status, JSON, headers such as `retry-after`, or a rejection); the last entry repeats when the queue runs out. Email and Google verification are mocked the same way (`emailMock.js`, `google-auth.test.js`).
- `test/helpers/auth.js` (`loginAs`) logs in through the real endpoint, and `fixtures.js` builds schools and users.

### Layout

| Path | Covers |
| --- | --- |
| `test/*.test.js` | Endpoint suites: `auth`, `rbac`, `tenant-isolation`, `classroom*`, `teacherAttendance`, `notifications*`, `resources`, `sessions`, `gemini.*` (contract, reliability, key rotation, multimodal), `ai-safety`, `cors`, `prompts`, … |
| `test/assistant/`, `test/actions/` | Router pipeline, policy, resolver, breaker, budget, registry, vocabulary, **contract-drift** tests |
| `test/lib/`, `test/routes/`, `test/safety/`, `test/tools/`, `test/attachments/`, `test/learningRepresentation/` | Units for helpers, flags, config parsing, guards, tooling |
| `test/evals/` | Replay-based router regression gate (see below) |

Security-relevant suites to keep green: `rbac`, `tenant-isolation`, `classroom-tenant-isolation`, `auth`, `sessions`, `ai-safety`, `cors`, `assistant/security`.

### Router evals

`server/evals/` measures routing quality outside `test/` on purpose: live runs are non-deterministic and cost money. `npm run eval:replay` replays recorded Gemini responses from `evals/cassettes/` offline and deterministically; it checks the **code**, not the model. `test/evals/*.test.js` runs a replay-based gate inside the normal suite. See [AI Action Router](AI-Action-Router#operations-and-quality).

## Client

`client/vitest.config.ts` uses `jsdom` and `src/setupTests.ts`, and only picks up files matching `src/assistant/**/*.test.ts`, `src/lib/**/*.test.ts`, `src/seo/**/*.test.ts`, `src/pages/**/*.test.tsx` and `src/components/**/*.test.tsx`. A test outside those globs will silently not run. `restoreMocks` is on. The file header records that component tests were originally excluded and later added deliberately for the structured-question editor.

`npm run build` is also the **type-check** (`tsc -b`), and it prerenders the public pages.

## Mobile

`jest-expo` preset, 15 s timeout, `jest.setup.ts` mocks `react-native-safe-area-context`. Tests live in `__tests__` folders beside the code (`src/api`, `src/auth`, `src/navigation`, `src/notifications`, `src/screens`, `src/lib`). Read `mobile/AGENTS.md` before changing mobile code. CI has no device or emulator, so behavior that needs one (push, Google sign-in, geolocation, real builds) is **not** covered by automation.

## Not covered by automated tests

- Real Gemini quality and live-key behavior (only the manual `npm run eval` covers routing).
- Deployed environments, Railway/Vercel configuration, real push delivery.
- End-to-end browser flows: `@playwright/test` is listed in `server/package.json` devDependencies, but no Playwright config or spec files exist in the repository.
- Manual test scripts exist in `docs/MANUAL-TESTING-GUIDE.md` and `docs/MOBILE-RESPONSIVE-TESTING-GUIDE.md`; both claim to be current, but they were **not** verified against the code for this wiki.

## Adding tests

- Server: mirror the closest existing suite; use the mocks above; never point a test at `dev.db`.
- Client: place the file under one of the included globs, or add the glob deliberately.
- Follow the rule from [Development Guidelines](Development-Guidelines): never relax authentication, RBAC, validation, rate limiting or safety guards to make a test pass.
