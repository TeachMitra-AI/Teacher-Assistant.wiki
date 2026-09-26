# AI / Gemini Integration

Verified against `server/src/gemini.js`, `prompts.js`, `safety/`, `lib/geminiKeyPool.js`, `lib/geminiPolicy.js`, `lib/sendAiError.js` and `server/src/index.js` at commit `82b5cdd`. Back to [Home](Home).

## Where Gemini is used

| Feature | Endpoint | Service instance (in `index.js`) | Default model endpoint |
| --- | --- | --- | --- |
| Coach | `POST /api/coach` | `gemini` | `GEMINI_ENDPOINT` → `gemini-2.5-flash` |
| Classroom Mode plan | inside `POST /api/coach` | `geminiFast` | `ASSISTANT_GEMINI_ENDPOINT` → `gemini-flash-lite-latest` |
| AI Action Router | `POST /api/assistant/interpret` | `geminiFast` | same as above |
| Attachments | `POST /api/coach/attachment` | `attachmentGemini` | `ATTACHMENT_GEMINI_ENDPOINT`, falling back to `GEMINI_ENDPOINT` |
| Generator, lesson plans, AI revise | `routes/resources.js` | `gemini` (via `app.locals`) | `GEMINI_ENDPOINT` |
| Learning Representation | `POST /api/coach/learning-representation` | both `geminiFast` and `gemini` (`app.locals`) | see `routes/learningRepresentation.js` |

All instances share **one** `GeminiKeyPool`. The service calls the endpoint URL directly with `fetch` and the `x-goog-api-key` header; the SDK is not used.

## The API key never leaves the server

Within `server/src`, `GEMINI_API_KEY` is read only in `index.js` (to build the key pool) from git-ignored `server/.env`, and the key is used only in `gemini.js`. The offline `evals/` tooling also reads it for live evaluation runs. Nothing sends it to the web or mobile clients, and neither client has a Gemini variable. The server exits at boot if it is empty.

### Multiple keys and failover

`GEMINI_API_KEY` accepts a comma-separated list. `GeminiKeyPool`:

- hands out keys round-robin and skips any key in cooldown;
- on **429 (quota/rate limit)** a key rests until the next daily reset at `GEMINI_KEY_RESET_HOUR_IST`:`GEMINI_KEY_RESET_MINUTE_IST` (default 12:30 IST);
- on **401/403** a key rests for `GEMINI_KEY_AUTH_COOLDOWN_MS` (default 1 hour);
- when no key is available the request fails with the usual 429/502 mapping.

Cooldown state is in memory and resets on restart. `docs/multiple_api_key.md` records the original design discussion.

## Prompt construction and injection boundary

- **Trusted** instructions (templates from `prompts.js`, language and response-style directives) go in Gemini's `systemInstruction` field.
- **Untrusted** input — the teacher's question, and content fed back for continuations — goes in `contents`, wrapped in triple-backtick delimiters. User text is never concatenated into the system instruction.
- The template is chosen by keyword matching on the question (`selectTemplate`): classroom management, concept explanation, multi-grade, student engagement, FLN support, assessment, resource-constrained, else general.
- **Emergency detection** (`detectEmergency`) swaps in a dedicated emergency prompt.
- Languages (`LANGUAGE_NAMES`): `en`, `hi`, `bn`, `te`, `mr`, `ta`, `gu`, `kn`, `or`, `hinglish`. An unsupported `language` is a 400.
- Response styles come from the user's saved preference (`preferences.responseStyle`): `concise`, `detailed`, `step_by_step`, `practical`, `balanced` (no extra directive).
- Fixed sampling: temperature 0.7, topK 40, topP 0.95. Four safety categories (harassment, hate speech, sexually explicit, dangerous content) are set to `BLOCK_MEDIUM_AND_ABOVE`.

## Safety layers

| Layer | File | Behavior |
| --- | --- | --- |
| Input normalization | `safety/inputGuard.js` `normalizeQuery` | NFKC-normalize and strip invisible/control characters. Query max 500 characters (`MAX_QUERY_LENGTH` in `index.js`) |
| Injection flagging | `flagPossibleInjection` | Regex categories such as `ignore_instructions`, `reveal_system_prompt`, `role_override`, `jailbreak`. It **only logs and records an `ai_safety_flag` `Event`**; it does not block the request |
| Gemini's own filters | `gemini.js` | Input block (`promptFeedback.blockReason`) and output `finishReason` `SAFETY`/`RECITATION` become `INPUT_BLOCKED` / `OUTPUT_BLOCKED` → HTTP 422 `SAFETY_BLOCKED` |
| Output guard | `safety/outputGuard.js` `sanitizeOutput` | Caps output at 12,000 characters (clean truncation with a note) and checks the answer does not echo the system instruction verbatim or contain secret-like markers |
| Untrusted structured output | Zod schemas / `responseSchema` | Router and generator responses are schema-validated before use |

## Reliability and cost controls

For a single `/api/coach` request, **every** Gemini call — the first attempt, each retry, and each continuation — draws from one shared call budget and one shared deadline. Retries are not independent budgets.

- Retryable statuses: 408, 429, 500, 502, 503, 504, plus network errors. Backoff starts at 500 ms, capped at 8 s, honoring `Retry-After`.
- 429 also rotates to the next key in the pool.
- Truncated answers (`finishReason` `MAX_TOKENS`) are continued up to `LLM_MAX_CONTINUATIONS` times.
- Non-retryable 4xx and exhausted budgets surface as the errors in [Backend and API Reference](Backend-and-API-Reference#ai-error-mapping-libsendaierrorjs).

Defaults (all env-tunable, clamped to safe bounds with a startup warning instead of crashing — see [Configuration Reference](Configuration-Reference)):

| Setting | Coach | Router (`geminiFast`) | Attachments |
| --- | --- | --- | --- |
| Per-call timeout | 30 s | 3.5 s | 30 s |
| Overall deadline | 60 s | 5 s | 60 s |
| Max retries | 2 | 1 | 2 |
| Max calls per request | 8 | 2 | 8 |
| Max output tokens | 8192 | 512 | 4096 |
| Continuations | 4 | 0 | 4 (`LLM_MAX_CONTINUATIONS`) |

Per-user daily budgets (in-memory, reset on restart and per instance): router `ASSISTANT_DAILY_BUDGET_PER_USER` (100), attachments `ATTACHMENT_DAILY_BUDGET_PER_USER` (20), Learning Representation `LEARNING_REPRESENTATION_DAILY_BUDGET_PER_USER` (50). The Coach itself has an IP rate limiter but no per-user daily budget.

## Observability

- Structured `[ai] <event>` log lines via `logAiEvent` (`coach_completed`, `coach_request_failed`, `possible_injection_flagged`, …) carrying a `requestId`.
- Notable reliability outcomes write `Event` rows: `ai_deadline_exceeded`, `ai_budget_exhausted`, `ai_rate_limit_exhausted`, `ai_upstream_failed`.
- Every Coach response returns the `requestId` for correlation.

## Related features

- **Attachments** — description of uploaded images/PDFs (`server/src/attachments/describeAttachment.js`, `routes/attachments.js`); limits set by `ATTACHMENT_*`.
- **Learning Representation** — classifies an answer into a visual form and renders structured data (`server/src/learningRepresentation/`); falls back to a verbal explanation.
- **Generator** — schema-validated assessment and lesson-plan generation with LaTeX validation and retry (`lib/assessmentSchema.js`, `lib/lessonPlanSchema.js`, `lib/latexGuard.js`).
- **Action Router** — see [AI Action Router](AI-Action-Router).

The Learning Representation and generator internals were not traced line-by-line for this page **[unverified beyond file-level structure]**.
