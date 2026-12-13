# Testing

The suite is pytest against a **real PostgreSQL**, never mocks of the database and never the dev
database.

## Running it

```bash
make test        # all tests with coverage and the coverage floor
make test-fast   # stop at the first failure, no coverage
make check       # everything CI runs
```

`make test` starts a throwaway Postgres (port 5435) and Redis (port 6384) in Docker, both in
memory, then runs the suite.

## How the database works in tests

- The schema is built from the models (`Base.metadata.create_all`) at the start of each run, so a
  model change is picked up automatically.
- Each test runs inside a SAVEPOINT that is rolled back afterwards, so tests never see each
  other's rows.
- The suite refuses any database whose name does not contain "test".
- Because the schema comes from the models and not from migrations, migrations are checked
  separately (`make migrations-check`): exactly one Alembic head, and the models match the
  migrations.

## Fixtures and helpers

| Fixture or helper | Use |
|---|---|
| `async_session`, `async_client` | Async database session and HTTP client (`tests/support/async_db.py`) |
| `make_async_user` / `make_user` | Create a user with a role and fields |
| `auth_header` | A bearer header for a user |
| `hierarchy` | A district, taluka and ward to scope users to |
| `citizen`, `worker`, `ward_admin`, `other_ward_admin`, `taluka_admin`, `super_admin` | Ready-made users by role |

A sync test that takes `db` runs inside `async_session.run_sync`, so it sees the same rows as the
async fixtures.

## Rules for tests

- **Every security or bug fix ships with a test that fails before the fix and passes after it.**
- Test names read `test_<subject>_<expected outcome>_<condition>`, for example
  `test_issue_timeline_returns_403_for_out_of_scope_admin`.
- Files are `tests/test_<domain>_<topic>.py`; shared helpers go in `tests/support/`.
- A test that returns a value instead of asserting is an error.
- A `DeprecationWarning` raised from the app or the tests is an error: replace the deprecated API.
- AI tests use a fake client. The suite blanks the Gemini key unless live AI tests are switched on
  explicitly, so a real key is never spent by ordinary runs.
- Sign-in code delivery is pinned to SMS in tests, so a developer's local setting cannot break them.

## Coverage floor

`make test` fails if total coverage drops below the floor set in `pyproject.toml`
(`[tool.coverage.report] fail_under`, currently 77%). Never lower it.

## `make check`

Runs, in order:

1. `lint`: ruff check and ruff format check
2. `typecheck`: mypy over the whole app (no per-module ignores)
3. `test`: the suite with the coverage floor
4. `migrations-check`: one head, models match migrations
5. `audit`: `pip-audit` on the locked dependencies and a secret scan
6. `uv lock --check`: `uv.lock` matches `pyproject.toml`

## CI

The **CI** workflow runs on every push and pull request to `development` and `production`:

| Job | Checks |
|---|---|
| Lint and types | Lock file matches, ruff, mypy |
| Tests | The suite with the coverage floor, against Postgres 16 and Redis service containers |
| Migrations | Apply to an empty database, one head and models match, reversible back to the merge point |
| Audit | Dependency vulnerabilities and secrets |
| Docker build | The runtime image builds, and the production image contains no test tools |

Both protected branches require CI to pass before a pull request can merge.

## Load testing

`make loadtest-smoke` runs a 20-user k6 test (in Docker) against a throwaway API on port 8100 and
the test database, with targets as thresholds. `make loadtest BASE_URL=...` runs the larger test
against a staging address.

Details in the repo:
[tests/conftest.py](https://github.com/manthan161203/civic-backend/blob/development/tests/conftest.py),
[tests/support/async_db.py](https://github.com/manthan161203/civic-backend/blob/development/tests/support/async_db.py),
[.github/workflows/ci.yml](https://github.com/manthan161203/civic-backend/blob/development/.github/workflows/ci.yml),
[Makefile](https://github.com/manthan161203/civic-backend/blob/development/Makefile)
