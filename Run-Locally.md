# Run Locally

You need Docker, `make` and [uv](https://docs.astral.sh/uv/). No API keys are needed: every
integration has a `console` backend that logs instead of sending.

## First run

```bash
make install           # .venv from uv.lock (Python 3.13 + dev tools) and the git hooks
cp .env.example .env   # then set SECRET_KEY: openssl rand -hex 32
make migrate           # starts the dev Postgres (localhost:5434) and applies migrations
make seed              # districts, talukas and wards; safe to re-run
make run               # API with auto-reload on localhost:8000 (jobs off)
make run-jobs          # the background jobs process, in a second terminal
```

Then check it:

- `GET /health/live` answers 200
- Interactive API docs (development only): `/docs`

`SECRET_KEY` is the one setting you must change: startup refuses a placeholder value. The database
URL in `.env.example` already points at the dev Postgres.

## Make targets

`make help` lists every target. The ones used daily:

| Command | What it does |
|---|---|
| `make run` / `make run-jobs` | API with reload / the jobs process |
| `make migrate` / `make seed` | Dev Postgres up and migrated / location hierarchy |
| `make test` / `make test-fast` | All tests with coverage / stop at the first failure |
| `make lint` / `make format` / `make typecheck` | ruff, ruff with fixes, mypy |
| `make migration m="add issue index"` | Autogenerate a migration from model changes |
| `make check` | Everything CI runs |
| `make add pkg=<name>` / `make upgrade` | Add a dependency by name / move every dependency, then check |
| `make audit` | Vulnerability and secret scan |
| `make docker-up` / `make docker-down` | The whole stack in Docker / stop it (keeps the data) |
| `make loadtest-smoke` | A 20-user k6 run against a throwaway API and database |

Heavy targets run under `nice` so a laptop stays responsive. Never run `docker compose down -v`:
it deletes the dev database volume.

## Local ports

| Port | Service |
|---|---|
| 8000 | API (`make run`) |
| 5434 | Dev Postgres, bound to loopback only |
| 5435, 6384 | Throwaway test Postgres and Redis (`make test`) |
| 8100 | The API that `make loadtest-smoke` starts and stops |

## Seeding places

A fresh database has no districts, talukas or wards. Every scoped admin depends on them: an admin
with no place recorded sees nothing, because scope filters fail closed. `make seed` loads the
bundled location data and only adds what is missing, so it is safe to re-run.

## The first admin

While the database has no admin, `POST /api/v1/setup/admin` creates the first one (with a phone
number and a name); afterwards it answers 403. `GET /api/v1/setup/status` says whether setup is
still needed. In production this call also needs a setup token.

## Signing in without SMS

With `SMS_BACKEND=console`, one-time sign-in codes are **written to the API log** instead of
being sent. The flow is:

1. Call `POST /api/v1/auth/send-otp` with the phone number on the account.
2. Read the code from the API's log output (look for the OTP line).
3. Call `POST /api/v1/auth/verify-otp` with the phone number and that code to get tokens.

With `OTP_DELIVERY=email`, codes go to the email address on the account through `EMAIL_BACKEND`;
with the `console` email backend the code again appears in the log. In development,
`OTP_ECHO_IN_RESPONSE` can also return the code in the response body. Never expose a backend with
that setting, or with `GOOGLE_AUTH_BACKEND=console`, beyond your own machine.

Status messages and push notifications are queued and delivered by the jobs process, so run
`make run-jobs` to see them appear in its log.

## Running the clients against it

- **Admin console:** it signs in with httpOnly cookies, so `CORS_ORIGINS` must list the console's
  local origin explicitly (`*` refuses cookies). Open the console and the API on the same host
  name (both `localhost`).
- **Mobile app on a phone:** `localhost` on the phone means the phone. Point the app at your
  machine's LAN address and add that origin to `CORS_ORIGINS`.

## Gotchas

- Compose services run built images. After editing code, rebuild them (`docker compose build`)
  rather than only restarting. The `tests` service bind-mounts the code and is the exception.
- The `jobs` container has no health status: it serves no HTTP, so `Up` without `(healthy)` is
  correct.
- Behind a firewall that re-signs HTTPS, set `EXTRA_CA_BUNDLE_PATH` to its CA certificate so
  geocoding works, or use `GEOCODING_BACKEND=console` offline. Production refuses this setting.

Details in the repo:
[RUN-LOCALLY.md](https://github.com/manthan161203/civic-backend/blob/development/RUN-LOCALLY.md),
[Makefile](https://github.com/manthan161203/civic-backend/blob/development/Makefile),
[docs/QUICK-REFERENCE.md](https://github.com/manthan161203/civic-backend/blob/development/docs/QUICK-REFERENCE.md)
