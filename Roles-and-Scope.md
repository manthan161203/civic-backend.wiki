# Roles and Scope

## The role ladder

From least to most privilege:

```
citizen < worker < ward_admin < taluka_admin < district_admin < admin
```

| Role | Does |
|---|---|
| `citizen` | Reports issues with photos or a voice note, follows wards, upvotes, comments, rates a fix, disputes one, complains about a worker |
| `worker` | Accepts, rejects, blocks and resolves tasks with an after-photo; sets shifts, availability and location |
| `ward_admin`, `taluka_admin`, `district_admin` | Manage issues, workers and citizens inside their own area |
| `admin` (state admin) | Everything, plus sub-admins, role changes, override grants and custom issue types |

Roles are a `StrEnum` (`UserRole`) whose values match the Postgres enum; `ADMIN_ROLES` is the set
of the four admin roles. Routes guard with `require_role_async(UserRole...)`, or
`require_role_async(*ADMIN_ROLES)` for any admin.

## Places

Places form a hierarchy: **district -> taluka -> ward**. Rural talukas have wards too (one per
village council area, or a single "whole taluka" ward where none exists), so every report and
every scoped admin can be tied to a ward.

## Scope filters fail closed

Every issue a worker or admin reads goes through the scope helpers in `app/core/deps.py`:

| Helper | Use |
|---|---|
| `get_admin_scope_filter` | The admin's own district, taluka or ward |
| `apply_admin_scope` | Applies that filter to a query, plus live override grants |
| `user_scope_filter` | Limits a query of users to the admin's area, plus live grants |
| `user_in_area` | Matches a user through their ward and taluka as well as their own columns |

Issue visibility itself lives in one place (`issue_access_service`:
`restrict_to_listable_issues`, `restrict_to_readable_issues`).

**An empty scope means nothing, never everything.** An admin with no place recorded gets
`DENY_ALL` and sees no rows. This is why seeding places matters before creating scoped admins.

Assigning or routing a worker always goes through `user_in_area`, because workers often have only
a ward recorded. Workers are assigned, routed and created only inside the admin's or the issue's
area.

## Override grants

The state admin can grant another admin temporary access to an extra ward, taluka or district
(`admin_overrides`). A grant counts while it is not revoked and not expired.

- `apply_admin_scope` and `user_scope_filter` include live grants automatically.
- A check that reads `get_admin_scope_filter` directly must add the granted wards itself.
- Grants and revocations are validated and written to the audit log.

## Privacy invariants

These are rules the code must never break:

- **Phone numbers** never appear in base response schemas, nor as a fallback for a missing name.
  The standard issue response omits the reporter's phone; only admin variants add it back. An
  unnamed worker is shown with a neutral label, never by phone number.
- **Staff notes stay internal.** What staff say to each other about a task (a reply to a block, a
  rejection reason) is an internal comment, never the resolution notes, which every citizen reads.
  Admin unblock notes are blanked in citizen responses.
- Internal comments are readable only by staff with access to the issue.
- Sign-in codes, tokens, phone numbers and document contents are never logged; the logger also
  masks phone, Aadhaar and email numbers as a backstop.
- Error reports to Sentry carry no request bodies, cookies, query strings, client addresses or
  local variables, and personal field names are scrubbed.
- Text a user wrote has personal numbers redacted before any AI model sees it.
- A device push token belongs to one account at a time; sign-out, ending all sessions and
  deactivation clear it.
- Google sign-in joins an existing account by email only when that email was verified, never on
  an address the user only typed.

## Account deletion

Deleting an account (`DELETE /api/v1/me`) erases the personal fields on it (name, phone, email,
Google link, Aadhaar hash, password and photo), so the person is no longer identifiable. An
admin's "delete user" in the console only deactivates an account.

Details in the repo:
[app/core/deps.py](https://github.com/manthan161203/civic-backend/blob/development/app/core/deps.py),
[app/constants/enums.py](https://github.com/manthan161203/civic-backend/blob/development/app/constants/enums.py),
[app/services/issue_access_service.py](https://github.com/manthan161203/civic-backend/blob/development/app/services/issue_access_service.py),
[docs/SECURITY.md](https://github.com/manthan161203/civic-backend/blob/development/docs/SECURITY.md)
