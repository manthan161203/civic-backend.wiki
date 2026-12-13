# Contributing

## Branches and pull requests

- Start every change on a feature branch off `development`, for example `feat/issue-export` or
  `fix/scope-hole`.
- One small pull request per change, back into `development`.
- **Never push to `development` or `production` directly.** Both are protected: pull requests
  only, CI must pass, no force-push.
- `production` changes only through a release pull request from `development`, followed by a
  version tag (see [Deploy and Release](Deploy-and-Release)).

## Commits

- Subjects follow Conventional Commits: `feat`, `fix`, `refactor`, `docs`, `test`, `build`, `ci`,
  `chore`, `perf`. For example `fix: refuse a report with no ward nearby`.
- The body is a short list of bullet points saying what changed and why.
- Keep commits small and focused. No unrelated refactors or reformatting.

## The README status line

Every branch updates `README.md` so it describes the repo as it is after the merge:

- fix any section the change makes wrong (layout, commands, settings, the list of `/api/v1`
  domains), and
- add one line to the **"Status and recent changes"** table: PR number, branch name, what changed.

A pull request without its README line is not finished.

## Ask before

Open a discussion or ask the maintainer before:

- adding or removing a dependency
- any schema change or migration
- changing anything in `app/core/`
- changing the public API contract
- adding a top-level folder

## Before you open a pull request

- `make check` passes (lint, types, tests with the coverage floor, migrations, audit, lock check).
- Every bug or security fix has a test that fails before the fix and passes after it.
- A model change ships with a migration, and there is still exactly one Alembic head. Never edit a
  migration that has been applied or merged.
- When something is removed, everything only it used goes too: routes, schemas, services,
  helpers, constants, settings and their `.env.example` keys, tests and doc references.

## Code rules in short

- Import direction: routes -> services -> repositories / integrations -> core, constants, utils.
  Routes never query the database; repositories never commit.
- One implementation per concept. Reuse what exists (distance math, the leaderboard, scope
  helpers) instead of writing a second one.
- Names say what a thing is, in full words: `snake_case` functions and files, `PascalCase`
  classes, `UPPER_SNAKE_CASE` constants. Units go in names (`timeout_seconds`, `radius_km`).
- Function prefixes: `get_` returns one or raises, `find_` returns one or `None`, `list_`
  returns many, `is_` / `has_` / `can_` return a bool.
- Roles, statuses and priorities are `StrEnum` members, never raw strings.
- Settings come only from `app.core.config.settings`.
- Log with `get_logger(__name__)` and `%`-style arguments; never log phone numbers, codes, tokens
  or document contents. No `print()`.
- Raise `CivicException` subclasses; pass a `code=` when a client must react to the error.
- Every new route has a typed response model, a summary and its error codes.
- Use `now_utc()`; never naive datetimes.
- Dependencies through uv only: `make add pkg=<name>`, never `pip install`, never a version in
  `pyproject.toml`.

## Reporting a security problem

Report vulnerabilities to the maintainers privately, not in a public issue.

Details in the repo:
[README.md](https://github.com/manthan161203/civic-backend/blob/development/README.md),
[docs/QUICK-REFERENCE.md](https://github.com/manthan161203/civic-backend/blob/development/docs/QUICK-REFERENCE.md)
