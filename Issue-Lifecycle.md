# Issue Lifecycle

## Statuses

| Status | Meaning |
|---|---|
| `open` | Filed, waiting for a worker |
| `assigned` | Given to a worker who has not started |
| `in_progress` | The worker accepted and is working on it |
| `resolved` | The worker finished it with an after-photo |
| `closed` | Finished and no longer active |

"Escalated" and "blocked" are flags on an issue, not statuses.

## 1. Report

A citizen files a report (`POST /api/v1/issues`) with a type, description, map pin and photos or a
voice note. The app can first ask `POST /api/v1/ai/report-assist` to draft the fields from a
photo, voice note or text; nothing is filed by that call. A citizen can file up to 10 reports a
day.

Before-photos are checked as real images and classified by AI. A report marked SOS also alerts
nearby citizens.

## 2. Ward resolution

A report is filed only in a ward:

- the ward the reporter picked, or
- the ward nearest the pin, within a fixed radius (10 km).

With neither, the report is **refused with 422**. The reporter's home ward is never copied onto a
report, so the ward always matches where the problem is.

## 3. Duplicate checks

- **Same type nearby:** the same type in the same ward within 24 hours links to the original.
- **Same meaning:** an AI embedding compares the description with originals of any type within
  50 m and 48 hours; a close enough match is marked a duplicate.
- The reporter can confirm "not a duplicate", and the report is then filed and routed on its own.

## 4. Auto-assignment

A new report (or a reopened one) is auto-assigned to a worker in the area who is on shift,
available, and has room in their workload. Workers who already turned the issue down are skipped.
The reporter is told when a worker gets their issue. Admins can also assign by hand (single, bulk
or by editing the issue); all three use one rule, and an admin can run an auto-assign sweep over
waiting issues.

## 5. Worker actions

| Action | Effect |
|---|---|
| Accept | `assigned` -> `in_progress`; the start time is recorded |
| Reject | Back to `open` for another worker; this worker is not offered it again |
| Block | Stays with the worker, flagged for the admins over the ward with a reason |
| Resolve | `in_progress` -> `resolved` with an after-photo and notes |

An admin answers a block ("can proceed" clears it). Replies to a block and rejection reasons are
staff-only internal comments. An assignment the worker never starts is reclaimed by the jobs
process and returned to the open pool.

## 6. AI verification

When an issue is resolved, Gemini compares the after-photo with the before-photo. If it looks like
another place or an unfixed problem, the issue goes to **admin review**; the resolution stands and
is never silently rejected.

## 7. Rating, dispute and reopen

- The citizen rates the fix once the issue is resolved.
- The citizen can **dispute** a resolution; an admin decides it with a note. An accepted dispute
  reopens the issue and takes back the resolution's points.
- The reporter, or an admin in scope, can **reopen** a resolved issue; the rating is cleared and a
  worker is found again.

## SLA and escalation

SLA hours depend on priority:

| Priority | SLA |
|---|---|
| urgent | 24 h |
| high | 48 h |
| medium (default) | 72 h |
| low | 168 h |

The jobs process escalates unfinished issues past their SLA in tiers: at 1x the SLA to the ward
admin, at 2x to the taluka admin, at 3x to the district admin and the state admin. Deleted issues
never escalate. The SLA dashboard shows escalated and at-risk issues and SLA compliance over
recently resolved issues.

## Rewards and badges

Points are recorded in one reward ledger, which also feeds every leaderboard.

- Citizens earn points for reporting, rating and receiving upvotes, plus a first-report bonus.
- Workers earn points for resolutions, fast resolutions and five-star ratings, plus a
  first-resolution bonus and a weekly streak bonus (granted on Sundays by the jobs process).
- Badges mark milestones, for example First Report, Active Reporter, Dedicated Worker, Fast
  Responder and Top Rated.
- Points are taken back when a reopen or an accepted dispute undoes a resolution.

## Notifications through the outbox

Every change that tells someone something (assignment, resolution, block, escalation, dispute
decision) queues a push or a status message in the outbox, in the same transaction as the change.
The jobs process delivers it with retries. Every push carries the `issue_id` and an `action_type`
so the app can open the right screen, and notifications name the issue type in words. In-app
notification rows are created as well, so the inbox works even without push.

Details in the repo:
[app/services/issue_command_service.py](https://github.com/manthan161203/civic-backend/blob/development/app/services/issue_command_service.py),
[app/services/worker_task_service.py](https://github.com/manthan161203/civic-backend/blob/development/app/services/worker_task_service.py),
[app/constants/sla.py](https://github.com/manthan161203/civic-backend/blob/development/app/constants/sla.py),
[app/services/rewards_service.py](https://github.com/manthan161203/civic-backend/blob/development/app/services/rewards_service.py),
[docs/OVERVIEW.md](https://github.com/manthan161203/civic-backend/blob/development/docs/OVERVIEW.md)
