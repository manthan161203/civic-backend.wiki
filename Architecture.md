# Architecture

## Stack

| Area | Choice |
|---|---|
| Language and framework | Python 3.13, FastAPI |
| Database | PostgreSQL 16, async SQLAlchemy 2 on asyncpg, Alembic migrations |
| Cache and rate limits | Redis (shared rate limits, a short read cache), slowapi |
| AI | Gemini only, through one client (see [AI Features](AI-Features)) |
| Monitoring | Sentry, structured logs with a request id on every line |
| Dependencies | uv: names in `pyproject.toml`, exact versions in `uv.lock` |

## Two processes, one codebase

| Process | Command | Does |
|---|---|---|
| `api` | `uvicorn app.main:app` with `RUN_BACKGROUND_JOBS=false` | Serves HTTP |
| `jobs` | `python -m app.jobs` | Runs the hourly loop and drains the outbox |

Requests never call an SMS or push provider. They queue the message in the outbox in the same
transaction as the change, and the jobs process delivers it. See [Background Jobs](Background-Jobs).

Each process keeps one asyncpg pool. Every connection carries a statement timeout, a lock timeout
and an idle-in-transaction timeout. A cancelled statement answers 503 and a lock that could not be
taken answers 409, so clients retry instead of seeing a 500. On shutdown the API gives requests in
flight time to finish.

## Layers and import direction

```
routes  ->  services  ->  repositories / integrations  ->  core, constants, utils
```

| Layer | Rule |
|---|---|
| Routes (`app/api/v1/routes/`) | Parse the request, pick the response model. Never query the database or call an SDK |
| Services (`app/services/`) | Business rules; each service owns its transaction |
| Repositories (`app/repositories/`) | Async `select()` queries on `BaseRepository`. Never commit |
| Integrations (`app/integrations/`) | Third-party clients, each with a `console` backend that logs instead of sending |

**One implementation per concept.** Issue visibility, issue listing, the leaderboard, ward health,
SLA hours, photo validation and distance math each live in exactly one place, and offline sync
calls the same services as the online endpoints.

Older code written for a sync session (the outbox, notifications, rewards, the jobs) runs through
`AsyncSession.run_sync`. There is no sync engine.

## Middleware, outermost first

1. `log_requests`: request id (a caller's id is kept only when it is 8-64 plain characters) and
   security headers
2. CORS, placed outside the limits so 413 and 429 answers carry CORS headers
3. SlowAPI rate limiting
4. Request size limit
5. `IdempotencyMiddleware` for `Idempotency-Key` on `/api/v1` writes
6. The router

## Folder map

```
app/main.py               create_app(): middleware, exception handlers, routers, lifespan
app/api/health_routes.py  /health/live, /health/ready, /health/integrity (no envelope)
app/api/auth_cookies.py   the admin console's sign-in cookies
app/api/v1/router.py      mounts every v1 router in the required order; /api/v1/meta
app/api/v1/routes/        <domain>_routes.py; admin endpoints in routes/admin/
app/schemas/              <domain>_schemas.py; ApiResponse[T], PageResponse[T]
app/services/             <domain>_service.py: business logic, owns the transaction
app/repositories/         BaseRepository + <domain>_repository.py
app/models/               SQLAlchemy models (<entity>_model.py)
app/integrations/         ai (Gemini), cache (Redis), geocoding, google_auth, storage
app/jobs/                 one module per job + job_runner.py
app/core/                 config, database, auth and scope deps, security, exceptions,
                          logger, rate_limit, idempotency, pagination, sentry, time
app/constants/            StrEnums (roles, statuses, priorities), SLA hours, limits
app/utils/                geo_math.py (the only distance math), photo validation, signed uploads
alembic/                  migrations
deploy/                   one-server production: compose override, release scripts, Caddyfile
tests/                    pytest on real Postgres; helpers in tests/support/
```

## Database rules in short

- One engine, one `AsyncSession` per request, relationships loaded with `selectinload`.
- Blocking work (password hashing, storage and Google clients) runs in `asyncio.to_thread`.
- A request that has read the database and then waits on Gemini ends its read transaction first.
- A service that changes an existing issue takes a row lock until commit; a lock timeout is a 409.
- Exactly one Alembic head, and every model change ships with a migration.
- Timestamps always come from `now_utc()`; never naive datetimes.

Details in the repo:
[README.md](https://github.com/manthan161203/civic-backend/blob/development/README.md),
[docs/OVERVIEW.md](https://github.com/manthan161203/civic-backend/blob/development/docs/OVERVIEW.md),
[app/main.py](https://github.com/manthan161203/civic-backend/blob/development/app/main.py)
