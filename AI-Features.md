# AI Features

Gemini is the only AI provider. Every feature is optional: without `GEMINI_API_KEY`, or with its
`AI_*_ENABLED` switch off, the platform still works and the feature answers empty or
"unavailable".

## The one client

Every call goes through `app/integrations/ai/gemini_client.py`:

| Concern | How it is handled |
|---|---|
| Calls | `generate_structured` (typed output), `generate` and `embed`, all async |
| Timeouts | Every call has a timeout |
| Retries | Retries on 429 and 5xx answers, with a growing delay |
| Budget | A monthly spending cap (`AI_MONTHLY_BUDGET_USD`); calls stop when it is reached |
| Ledger | Tokens and estimated cost of every call are recorded in `ai_usage_events` |
| Models | One setting per task: fast, smart, transcription and embedding models |

Prompts live in one file, `app/integrations/ai/prompts.py`. A request that has read the database
ends its read transaction before it waits on Gemini, so a slow model cannot leave a database
connection idle in a transaction. A busy Gemini gives the chat a clear "busy" reply.

## What uses AI

| Feature | Where | What it does |
|---|---|---|
| Photo classification | `issue_ai_service` | Reads a report's before-photo and suggests its type and severity, as a hint an admin can read |
| Resolution verification | `issue_ai_service` | Compares the after-photo with the before-photo; a mismatch goes to admin review |
| Voice-note transcription | `transcription_service` | Turns a voice note into text (English, Hindi or Gujarati); the audio format is read from the bytes |
| Report assist | `report_assist_service` | Drafts a report (category, severity, description) from a photo, voice note or text; nothing is filed |
| Translation | `translation_service` | Lets workers and admins read an issue's description and comments in English, Hindi or Gujarati; originals are unchanged |
| Semantic duplicates | `semantic_duplicate_service` | Embeds each description and marks a report that means the same as one within 50 m and 48 h |
| Admin insights | `insight_ai_service` | A written summary on the insights page, a weekly ward digest and an explained SLA-risk list |
| Worker suggestions | `insight_ai_service` | An optional written explanation of the suggested workers; the ranking itself is always computed in code |
| Moderation | `moderation_service` (jobs process) | Reads new comments and descriptions; abuse and spam become flags in the admins' queue; nothing is hidden automatically |
| Chat assistant | `chat_service`, `chat_tool_service` | Answers questions about issues using typed lookups |

In every admin-facing feature, the numbers are computed in code and stay available when the AI is
off; the model only writes the explanation.

## The chat assistant

The chat runs a manual function-calling loop: the model may ask for lookups, the server runs them
and returns the results, for at most 4 rounds of 4 lookups each.

- Every lookup is a typed, scope-checked function, closed over the signed-in user. It can see only
  what that user could see through the normal API.
- **There is no raw SQL tool.** The model never writes or runs queries.
- Chat turns, transcriptions and report drafts each have a per-user daily limit.

## Personal data

- Text a user wrote goes through `redact_personal_numbers` (`app/utils/pii_redaction.py`) before
  any model sees it, so phone, Aadhaar and similar numbers are not sent.
- Worker suggestions name workers as #1, #2 and so on, never by name.
- AI tests use a fake client, and the test suite blanks the API key unless live AI tests are
  explicitly switched on, so ordinary test runs never spend the budget.

## Switches

| Setting | Controls |
|---|---|
| `AI_RESOLUTION_CHECK_ENABLED` | Before/after photo comparison (when off, the after-photo is checked alone) |
| `AI_REPORT_ASSIST_ENABLED` | Report drafts |
| `AI_TRANSLATION_ENABLED` | Translations for staff |
| `AI_SEMANTIC_DUPLICATES_ENABLED` | Duplicates by meaning |
| `AI_MODERATION_ENABLED` | Moderation in the jobs process |
| `AI_WARD_DIGEST_ENABLED`, `AI_SLA_RISK_ENABLED` | Written admin insights |
| `AI_WORKER_SUGGESTION_EXPLANATION_ENABLED` | Written worker-suggestion explanations |
| `AI_*_PER_USER_PER_DAY` | Per-user daily limits |

Details in the repo:
[app/integrations/ai/gemini_client.py](https://github.com/manthan161203/civic-backend/blob/development/app/integrations/ai/gemini_client.py),
[app/services/chat_tool_service.py](https://github.com/manthan161203/civic-backend/blob/development/app/services/chat_tool_service.py),
[app/utils/pii_redaction.py](https://github.com/manthan161203/civic-backend/blob/development/app/utils/pii_redaction.py),
[docs/SECURITY.md](https://github.com/manthan161203/civic-backend/blob/development/docs/SECURITY.md)
