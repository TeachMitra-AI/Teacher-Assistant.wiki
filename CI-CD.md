# CI/CD

Verified against `.github/workflows/ci.yml`, `.gitleaks.toml`, `.gitleaksignore` and `.githooks/pre-commit` at commit `82b5cdd`. Back to [Home](Home).

## Continuous integration

There is exactly **one workflow**, `.github/workflows/ci.yml`, named `CI`. It runs on every pull request and on every push to `main`. It has four independent jobs on `ubuntu-latest`:

| Job | Working dir | Steps |
| --- | --- | --- |
| **Secret scan** (`secrets`) | repo root | checkout with full history → install gitleaks CLI 8.30.1 → compute commit range → `gitleaks detect --config .gitleaks.toml --redact -v` |
| **Server (lint, test)** | `server` | Node 20, `npm ci`, `npx prisma generate`, `npm run lint`, `npm test` |
| **Client (lint, build)** | `client` | Node 20, `npm ci`, `npm run lint`, `npm test`, `npm run build` (with `VITE_API_BASE=http://localhost:3000/api`) |
| **Mobile (lint, typecheck)** | `mobile` | Node 20, `npm ci`, `npm run lint`, `npm run typecheck`, `npm test` |

The job display names ("Client (lint, build)", "Mobile (lint, typecheck)") omit the test steps that the job also runs.

npm caching is keyed on each workspace's `package-lock.json`. `npm ci` means lock files must be in sync with `package.json`.

### Server test environment

The server job sets only two variables, both obviously fake and marked `# gitleaks:allow`: `GEMINI_API_KEY=ci-dummy-not-a-real-key` and `JWT_SECRET=ci-dummy-jwt-secret-at-least-32-characters-long`. They exist only because the app's boot guards need non-empty secrets. `DATABASE_URL` is deliberately unset, because `test/helpers/testEnv.js` forces a throwaway database (see [Testing Guide](Testing-Guide)).

### Secret scanning

- The CLI is installed directly rather than via `gitleaks-action`, because the action needs a paid license for organization-owned repositories.
- **Scope is new commits only**: for a PR, `base.sha..head.sha`; for a push, `before..after`. A first push of a new branch (no prior commit) falls back to a full-history scan.
- Reason for the scope: the repository history contains keys leaked before scanning existed, so a full-history scan would fail on every run. Purging history is a separate manual task documented in `docs/git-history-secret-purge.md` (a runbook, not executed).
- Rules (`.gitleaks.toml`): the default ruleset plus a custom `google-api-key` rule (`AIza…`), with allow-listed placeholder strings and the paths `.env.example` and `server/evals/cassettes/*.json`.
- `.gitleaksignore` contains one fingerprint: the fake CI key at `ci.yml:91`.

### Local pre-commit hook

Enable once per clone: `git config core.hooksPath .githooks`. `.githooks/pre-commit` runs `gitleaks protect --staged` and blocks the commit on a finding. If gitleaks is not installed it prints a warning and **allows** the commit — CI is the real gate.

## What is not automated

- **No deployment workflow.** Nothing in `.github/` deploys the server, the web app or the mobile app. There are no other workflows (no scheduled jobs, no release job, no CodeQL/Dependabot config in the repo).
- No Docker build, no image publishing.
- Required status checks and branch-protection settings live in GitHub settings, not in the repository **[unverified]**.
- The client job does not run the prerender step separately; it runs as part of `npm run build`.

## Passing CI locally

Run the same gate before opening a PR:

```bash
# server/
npx prisma generate && npm run lint && npm test
# client/
npm run lint && npm test && npm run build
# mobile/
npm run lint && npm run typecheck && npm test
```

Branch and commit conventions are in [Development Guidelines](Development-Guidelines#git-workflow).
