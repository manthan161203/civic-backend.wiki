# Deploy and Release

## Branches

| Branch | Role |
|---|---|
| `development` | The default branch. Every feature branch starts from it and merges back by pull request |
| `production` | What is live. Changes only through a release pull request from `development` |

Both are protected: pull requests only, CI must pass, no force-push or deletion, for admins too.
Nobody pushes to either branch directly.

## The release flow

1. Work happens on feature branches off `development`, merged back by pull request once CI is
   green.
2. A release is a pull request from `development` to `production`.
3. Once it is merged, `production` is tagged with a version: `vMAJOR.MINOR.PATCH` (for example
   `v1.2.0`), and the tag is pushed.
4. The tag starts the **Release** workflow:
   - The **image** job checks the tag format, builds the Docker image and pushes it to the GitHub
     Container Registry, tagged with the version.
   - The **deploy** job waits for approval in the GitHub `production` environment (a required
     reviewer). Once approved, it connects to the server with a deploy key that can run only one
     restricted command, and asks it to release that version.
5. On the server, the release script takes over (below).

Only one release runs at a time, both in GitHub Actions and on the server (a file lock), so two
approved releases can never overwrite each other. The workflow can also be started by hand with an
existing tag, to redeploy or roll back.

The backend and the frontend are released separately, each from its own repository and tags.

## What `deploy/release.sh` does

1. **Pulls** the new images. If a pull fails, nothing running changes.
2. **Backs up** the database before touching it.
3. **Migrates** the schema. A failed migration leaves the running release untouched.
4. **Switches** the containers to the new version.
5. **Checks health**: waits a few minutes for `/health/ready` (and the frontends) to answer.
6. Records the release as the **last good** one, or, if it is unhealthy, **rolls back** by starting
   the previous versions again and fails the job.

**Migrations must work with the previous release's code.** A rollback runs the old code against
the new schema, so a release only adds columns, tables and indexes. Dropping or renaming happens
in a later release, once no running code uses the old shape.

## Production layout

Everything runs on one Linux server with Docker Compose: the API, the jobs process, PostgreSQL 16,
Redis, the admin console, the mobile app's web build, and Caddy for automatic HTTPS.

| Address | Serves |
|---|---|
| `api.civicseva.tech` | The API (`/api/v1`, `/health/*`, signed `/uploads`) |
| `admin.civicseva.tech` | The admin console |
| `civicseva.tech` | The public website |

The API and the database listen only on loopback; only Caddy faces the internet. On first start
the API refuses unsafe settings (see [Configuration](Configuration)).

## Rolling back

- **Automatic:** an unhealthy release puts the previous version back by itself.
- **Through GitHub:** run the Release workflow by hand with the earlier tag, and approve it.
- **On the server:** run the release script with the earlier version.
- **A migration that broke the previous code:** restore the backup taken before it, then release
  the previous tag.

## Backups and restore

| What | How |
|---|---|
| Nightly backup | A cron job writes a compressed database dump and an archive of uploaded photos, verifies both, keeps 14 days, then copies them off the server |
| Before every release | `release.sh` takes a backup before it migrates |
| Verification | A dump that fails `pg_restore --list` (or an archive that fails `tar -t`) is deleted and the run fails, so a broken backup never replaces a good one |

**Restoring:**

1. Practise first: restore the dump into a scratch database, count rows and check the Alembic
   version matches the code.
2. For a real restore, stop the API and jobs, recreate the database empty, restore the dump, run
   migrations up to the code's revision, then start the API and jobs again.
3. Restore the photo archive from the **same** backup run, or issues keep photo links that 404.

With a daily backup, up to 24 hours of data can be lost, and recovery takes minutes. For less loss,
use WAL archiving or a managed Postgres with continuous backup.

## Day-two tasks

- Logs: `deploy/compose.sh logs` for the API, jobs, frontends, Caddy and the database.
- Errors go to Sentry; an uptime monitor watches `/health/ready`.
- Account deletion requests that cannot be done in the app are handled with
  `scripts/delete_account.py`, which runs the same deletion as `DELETE /api/v1/me`.
- Places (districts, talukas, wards) are refreshed from the Local Government Directory's published data with
  `scripts/build_lgd_locations.py`, released, then seeded; seeding only adds what is missing.

Details in the repo:
[deploy/DEPLOY.md](https://github.com/manthan161203/civic-backend/blob/development/deploy/DEPLOY.md),
[deploy/release.sh](https://github.com/manthan161203/civic-backend/blob/development/deploy/release.sh),
[.github/workflows/release.yml](https://github.com/manthan161203/civic-backend/blob/development/.github/workflows/release.yml),
[RESTORE.md](https://github.com/manthan161203/civic-backend/blob/development/RESTORE.md)
