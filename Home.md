# Teacher Assistant (SarasTech)

An AI coaching and classroom-management platform for teachers. Teachers ask pedagogy questions (answered by Google Gemini), generate quizzes, worksheets and lesson plans, keep a personal resource library, and — behind feature flags — manage classes, student attendance, fees and their own attendance.

> **Source of truth.** This wiki was written from the code and configuration at commit `82b5cdd` (branch `feat/homepage-product-tour`, 2026-09-26), not from the README. Where the README or an older document in `docs/` disagrees with the code, this wiki follows the code and says so. Anything that could not be verified from the repository is marked **[unverified]**.

## The three workspaces

There is **no root `package.json`**. Always `cd` into a workspace before running `npm`.

| Workspace | Stack | Role |
| --- | --- | --- |
| `server/` | Node 18+ (CI uses 20), Express 4, CommonJS, Prisma 6 → SQLite, Zod 4, Socket.IO | REST API, Gemini proxy, auth, realtime notifications |
| `client/` | React 18, TypeScript, Vite 5, React Router 6, Recharts, KaTeX, PWA | Web app. Public pages are prerendered for SEO |
| `mobile/` | Expo 57, React Native 0.86, React 19 | Native app (Android package `com.teachmitra.assistant`) sharing the same API |

`archive/` holds the original static prototype and `src/`, `test/` at the repo root are empty leftovers. Neither is part of the running system.

## Roles

`teacher`, `school_admin`, `resource_person`, `super_admin`. See [Authentication and Authorization](Authentication-and-Authorization).

## What the product does (by area)

- **Coach** — `POST /api/coach`: a question plus optional grade/subject/context returns an AI answer in one of the supported languages; every answer is saved to history. Optional add-ons: file attachments, "Learning Representation" visuals, Classroom Mode artifacts.
- **Generator and Library** — AI-generated assessments (single and multi-artifact sets) and lesson plans, saved as owner-scoped resources.
- **AI Action Router** — an optional intent layer that turns "make a quiz on fractions" into a pre-filled Generator form. See [AI Action Router](AI-Action-Router).
- **Classroom management** *(flag)* — a teacher's own classes, students, daily attendance, fee tracking and CSV/Excel export.
- **Teacher attendance** *(flag)* — check-in/out with geolocation evidence, school-admin review, holidays and an activity log.
- **Notifications** *(flag)* — in-app (Socket.IO) and Expo push notifications; admins send announcements.
- **Help and Support** *(flag)* — tickets from teachers, an inbox for super admins.
- **Admin** — role-scoped analytics, user approval/role changes/session revocation, schools, runtime feature-flag overrides.

Every optional feature is **off by default** on the server. See [Configuration Reference](Configuration-Reference).

## Wiki map

| Page | Read it when you need to… |
| --- | --- |
| [System Architecture](System-Architecture) | understand how the pieces fit and how a request flows |
| [Local Development Setup](Local-Development-Setup) | run everything on your machine |
| [Backend and API Reference](Backend-and-API-Reference) | find an endpoint, its auth and its gating |
| [Database and Prisma](Database-and-Prisma) | understand the data model and migrations |
| [Authentication and Authorization](Authentication-and-Authorization) | change login, tokens, roles or scoping |
| [AI Gemini Integration](AI-Gemini-Integration) | change prompts, safety, budgets or key handling |
| [AI Action Router](AI-Action-Router) | work on the intent-routing pipeline |
| [Configuration Reference](Configuration-Reference) | look up an environment variable |
| [Testing Guide](Testing-Guide) | run or write tests |
| [CI/CD](CI-CD) | understand the pipeline and secret scanning |
| [Deployment and Operations](Deployment-and-Operations) | ship and operate the app |
| [Development Guidelines](Development-Guidelines) | follow project conventions and security invariants |

## Historical and planning documents

`docs/` in the repository contains about 45 design plans, audits and reports. Many describe intent at a point in time and some are out of date (for example `docs/mobile-app-plan.md` says "no mobile code exists yet", but `mobile/` is a full app). They are **not** used as sources here. Use them for design history only, and check the code before relying on them.

## Known documentation discrepancies

| Where | Says | Code says |
| --- | --- | --- |
| `README.md` | 4 Prisma migrations | 21 migrations in `server/prisma/migrations/` |
| `README.md` / `docs/mobile-app-plan.md` | mobile app "in progress" / "planning only" | `mobile/` has full navigation, screens, push and tests |
| `CLAUDE.md` §4 | "bcrypt-hashed PINs" | Email + password (8–72 chars). `User.pinHash` is a legacy column no code reads or writes |
| Comment above `DEFAULT_REGISTRATION_SCHOOL_CODE` in `server/src/routes/auth.js` | new accounts are reviewed as pending | `POST /auth/register` creates the user with `status: 'active'` immediately |
