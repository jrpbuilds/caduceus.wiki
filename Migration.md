# Migration

Operator summary for label and Investigation changes. Full detail:
[docs/migration.md](https://github.com/barkley-assistant/caduceus/blob/main/docs/migration.md),
[docs/release-notes.md](https://github.com/barkley-assistant/caduceus/blob/main/docs/release-notes.md).

## Labels today

| Label | Status |
| --- | --- |
| `autofix` (`ticket_label_code`) | Active — code / handoff tickets |
| `autoreview` | Reserved, inert |
| Investigation / `autofix-investigate` | Removed (v2.0.0) |

Legacy emoji `🤖 auto-fix` still remaps at config load to `autofix`. Re-label
open issues to the canonical name.

## Before upgrading to v2.0.0 (Investigation removed)

1. Stop the daemon.
2. `caduceus queue show` — note `investigation` rows (they will be terminated
   and archived).
3. Delete `ticket_label_investigation` from YAML if present — unknown field
   fails load.

## After upgrade

- Surviving investigation rows → `skipped` + archived on first open.
- For code work: label issues `autofix`.
- For PR review: enable [Auto Review](Auto-Review) (OCI required).

Rollback notes and compatibility surface: see in-repo migration guide.
