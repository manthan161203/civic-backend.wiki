# Configuration

Every setting is read from environment variables (or `.env` locally) through
`app.core.config.settings`; no other code reads the environment. Every setting is listed with a
comment in `.env.example`, and production settings are listed in `deploy/production.env.example`.
This page names the settings only; it never shows values.

## Setting groups

| Group | Settings |
|---|---|
| Runtime | `ENVIRONMENT`, `APP_VERSION`, `PORT`, `UVICORN_WORKERS`, `RUN_BACKGROUND_JOBS`, `DOCS_ENABLED` |
| Database | `DATABASE_URL`, `POSTGRES_*`, `DB_POOL_SIZE`, `DB_MAX_OVERFLOW`, `DB_STATEMENT_TIMEOUT_MS`, `DB_LOCK_TIMEOUT_MS`, `DB_IDLE_IN_TRANSACTION_TIMEOUT_MS`, `DB_CONNECT_TIMEOUT_SECONDS` |
| Tokens and cookies | `SECRET_KEY`, `ALGORITHM`, `ACCESS_TOKEN_EXPIRE_MINUTES`, `AUTH_COOKIE_SECURE`, `AUTH_COOKIE_SAMESITE`, `AUTH_COOKIE_DOMAIN` |
| HTTP | `CORS_ORIGINS`, `RATE_LIMIT_PER_MINUTE`, `MAX_BODY_SIZE`, `REDIS_URL`, `FORWARDED_ALLOW_IPS` |
| Integrations | the `*_BACKEND` switches below, plus provider credentials (`MSG91_*`, `SMTP_*`, `FIREBASE_CREDENTIALS_PATH`, `GOOGLE_CLIENT_ID`, `GOOGLE_IOS_CLIENT_ID`, `AADHAR_KYC_*`, `CLOUDINARY_*`) |
| Feature switches | `GOOGLE_AUTH_ENABLED`, `AADHAAR_ENABLED` |
| AI | `GEMINI_API_KEY`, `GEMINI_FAST_MODEL`, `GEMINI_SMART_MODEL`, `GEMINI_TRANSCRIBE_MODEL`, `GEMINI_EMBEDDING_MODEL`, `AI_MONTHLY_BUDGET_USD`, per-user daily limits (`AI_*_PER_USER_PER_DAY`) and one `AI_*_ENABLED` switch per feature |
| Jobs | `OUTBOX_POLL_SECONDS` |
| Email content | `APP_DOWNLOAD_URL`, `APP_HELP_URL`, `SUPPORT_EMAIL` |
| Logging and errors | `LOG_LEVEL`, `LOG_FORMAT`, `LOG_TO_FILE`, `LOG_DIR`, `SENTRY_DSN` |
| Setup | `SETUP_TOKEN` (needed in production to create the first admin) |
| Development only | `OTP_ECHO_IN_RESPONSE`, `EXTRA_CA_BUNDLE_PATH`, `DEV_MODE`, `POOL_HEALTH_ENDPOINT_ENABLED` |

## Console and real backends

Every outside service has a real backend and a `console` backend that logs instead of sending.
Local development uses `console` everywhere, so no keys are needed.

| Setting | Choices | With `console` |
|---|---|---|
| `SMS_BACKEND` | `msg91`, `console` | Sign-in codes and status texts are written to the log |
| `EMAIL_BACKEND` | `smtp`, `console` | The recipient (and any code) is logged; nothing is sent |
| `PUSH_BACKEND` | `fcm`, `console` | Pushes are logged; in-app notification rows are still created |
| `AADHAAR_BACKEND` | `surepass`, `idfy`, `console` | Any well-formed number is accepted |
| `GOOGLE_AUTH_BACKEND` | `google`, `console` | **Any** token is accepted as a Google sign-in |
| `GEOCODING_BACKEND` | `nominatim`, `console` | Works offline with no address lookups |

Two related switches:

| Setting | Choices | Meaning |
|---|---|---|
| `STORAGE_BACKEND` | `local`, `cloudinary` | `local` writes photos to `uploads/` and serves them at `/uploads` only on signed links that expire at the end of the next day |
| `OTP_DELIVERY` | `sms`, `email`, `both` | Where sign-in and password-reset codes go. With `email`, phone-number changes are refused until SMS works |

At startup, the API logs one warning line that names every integration running in mocked mode,
so you never have to guess whether a key took effect.

## Without an AI key

Without `GEMINI_API_KEY` everything still works: photo fields stay empty, issues still file and
resolve, transcription and chat answer "unavailable", and the admin insights return all their
numbers with no written summary. See [AI Features](AI-Features).

## Production safety checks

With `ENVIRONMENT=production`, `validate_settings` refuses to start when any setting is unsafe,
and lists every problem at once. It refuses:

- a weak or placeholder `SECRET_KEY`
- any `console` integration backend
- `OTP_ECHO_IN_RESPONSE`, `DEV_MODE`, `EXTRA_CA_BUNDLE_PATH` or `POOL_HEALTH_ENDPOINT_ENABLED`
- `CORS_ORIGINS=*` or a non-HTTPS origin
- insecure sign-in cookies
- missing provider credentials for a backend that is switched on

**Never weaken this check to make something start.** Fix the settings instead. The interactive
docs (`/docs`, `/redoc`, `/openapi.json`) are off in production unless `DOCS_ENABLED` turns them
on, which logs a warning.

## Connection budget

Each process keeps `DB_POOL_SIZE` + `DB_MAX_OVERFLOW` connections; the jobs process takes one more
for its advisory lock. Keep `(api workers + 1) x (size + overflow) + 1` below Postgres
`max_connections` minus about 10.

## Adding a setting

Add it to `app/core/config.py` and to `.env.example` with a comment, and add a README row if people
are expected to set it. If it is unsafe in production, add a refusal to `validate_settings`.

Details in the repo:
[.env.example](https://github.com/manthan161203/civic-backend/blob/development/.env.example),
[app/core/config.py](https://github.com/manthan161203/civic-backend/blob/development/app/core/config.py),
[deploy/production.env.example](https://github.com/manthan161203/civic-backend/blob/development/deploy/production.env.example),
[docs/SECURITY.md](https://github.com/manthan161203/civic-backend/blob/development/docs/SECURITY.md)
