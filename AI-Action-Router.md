# AI Action Router

Verified against `server/src/assistant/`, `server/src/actions/`, `server/src/routes/assistant.js`, `client/src/assistant/`, `server/evals/` and `server/tools/` at commit `82b5cdd`. Back to [Home](Home).

## What it is

An optional layer in front of the Coach composer. It looks at what a teacher typed and decides whether it is a **command** ("make a 10-question quiz on fractions for class 6") or an ordinary coaching question. For a command it returns a structured action with pre-filled parameters; the client then opens the Generator with the form filled in. For everything else it steps aside (`passthrough`) and the normal Coach answers.

It is **off by default** and, when enabled, is limited by role and school. When it is off the composer behaves exactly as if the feature did not exist.

## Actions available today

The registry (`server/src/actions/registry.js`) lists two descriptors:

| Action id | Effect | Per-action flag | Roles |
| --- | --- | --- | --- |
| `generate_assessment` | `draft` | `ASSISTANT_ACTION_GENERATE_ASSESSMENT` | any (`requiredRoles: []`) |
| `open_generator` | `read` | `ASSISTANT_ACTION_OPEN_GENERATOR` | any |

Each has `autoExecute: false`. Phase 1 policy may only return the decisions `prefill`, `ask` and `passthrough`; `execute` and `suggest` exist in the contract but are not emitted. A registry effect ceiling (`PHASE1_MAX_EFFECT`) is enforced at startup.

## Server pipeline (`assistant/interpret.js`)

`POST /api/assistant/interpret` runs these stages (numbering from the source):

1. **Rollout gate** (route): `ASSISTANT_ENABLED`, allowed roles, allowed school codes. Outside it the answer is `{ passthrough: true, reason: "disabled" }` with `catalogVersion: 0`.
4. **Envelope validation** (route, Zod): the only stage that returns a 400.
5. **Normalize** the utterance with the shared `inputGuard`.
6. **Emergency short-circuit** — an active-emergency utterance goes straight to the Coach (`emergency_detected`).
7. **Per-user daily budget** (`ASSISTANT_DAILY_BUDGET_PER_USER`, in memory) → `budget_exhausted`.
8. **Build the role-filtered catalog**; nothing to classify against → `disabled`.
8b. **Circuit breaker** — after `ASSISTANT_BREAKER_429_THRESHOLD` upstream 429s within `ASSISTANT_BREAKER_WINDOW_MS`, routing is skipped for `ASSISTANT_BREAKER_COOLDOWN_MS`, reported as `classifier_error` with `breakerOpen`.
9. **Classify** — the *only* AI call, on the fast model instance (`geminiFast`) with a structured `responseSchema` built from the catalog.
10. **Validate the proposal** (Zod shape, then a separate check that the action id is in the caller's role-filtered catalog), recover vocabulary deterministically, canonicalize and merge slots (`utterance > session memory > profile > default`) with per-field provenance.
11. **Decide** (`policy.js`, pure).
12. **Shape the response.**

`passthrough` reasons (`contracts.js`): `not_an_action`, `low_confidence`, `disabled`, `classifier_timeout`, `classifier_error`, `safety_blocked`, `invalid_proposal`, `budget_exhausted`, `emergency_detected`. A timeout is a *decision*, not an error: the endpoint is designed never to return 5xx (the global handler also turns malformed JSON into a 400 for this reason), so a client never opens its breaker over one bad request.

Two other endpoints: `GET /api/assistant/catalog` (role-filtered catalog, or the inert catalog outside the rollout) and `POST /api/assistant/events` (telemetry; writes nothing when the feature is off).

### Untrusted-model boundary

The model's output is treated as untrusted. `proposalSchema.js` validates shape with Zod, and `parseProposal` separately authorizes the action id against the role-filtered catalog. Keep these two checks separate: merging them makes the authorization check unreachable (see `server/src/assistant/README.md`).

### Configuration

Flags: `ASSISTANT_ENABLED`, `ASSISTANT_ALLOWED_ROLES` (default `teacher`; admin-overridable at runtime through `SystemSetting` `assistant_allowed_roles`), `ASSISTANT_ALLOWED_SCHOOL_CODES` (empty = all), the two per-action flags, budgets, breaker and `ASSISTANT_LLM_*` limits. Full list in [Configuration Reference](Configuration-Reference#ai-action-router). The web client also needs `VITE_ASSISTANT_ENABLED=true`.

## Client (`client/src/assistant/`)

A self-contained, removable folder. Key modules: `intentGate.ts` (cheap precision-first "does this look like a command?" filter that runs before any network call), `RouterProvider.tsx` (session memory, pending clarification, client circuit breaker, catalog version), `catalog.ts`, `repeatCache.ts`, `ActionExecutor.ts` + `handlers/` (per-action behavior and the only AI-navigation route strings), `draftStore.ts` (sessionStorage prefill drafts), `generatorPrefill.ts` (the Generator's single seam), `telemetry.ts` and `telemetryTransport.ts`. A 6-second client deadline applies to the interpret call.

Rule from the folder README: pages must not consume the provider; `GeneratorPage` renders correctly without it.

## Telemetry and privacy

- At most **two** `Event` rows per routed session (prefill delivered, outcome); corrections are counted into the outcome row instead of written individually.
- Event metadata is built from an explicit key list, and `actionId` / `requestId` are constrained to values that cannot carry prose. Utterance text and field values are never logged.

## Operations and quality

| Task | Command (in `server/`) | Notes |
| --- | --- | --- |
| Read launch metrics | `npm run assistant:metrics` | Reads `Event` rows over a window (default 90 days) |
| Delete old events | `npm run assistant:prune-events` | Retention from `ASSISTANT_EVENT_RETENTION_DAYS` (default 90); read by this tool, not by the running server |
| Offline regression check | `npm run eval:replay` | Deterministic, free, no key; replays recorded responses from `evals/cassettes/` |
| Live model-quality run | `npm run eval` | Needs a real `GEMINI_API_KEY`, costs money, non-deterministic |
| Compare runs | `npm run eval:compare` | Flip table between two runs |

A green replay run measures the **code**, not the model. Details: `server/evals/README.md`; the corpus is under `server/evals/corpus/`. The pipeline-regression replay test is `server/test/evals/replay.test.js`.

## Existing design documents

`docs/AI_ACTION_ROUTER_README.md` (very long), `ai-action-router-architecture.md`, `-phase1-spec.md`, `-guardrails.md`, `-security-review.md`, `-rollout-runbook.md` and `-m10-completion-report.md` are design history and the rollout procedure. Their "G##" guardrail numbers are referenced in code comments. Read them for rationale; verify behavior in the code. Staged production exposure of the router was reported as outstanding in the M10 report **[unverified whether it has since happened]**.
