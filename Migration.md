# Migration

Operator summary of the v2.0.0 Investigation removal (Auto Review and code
tickets only). Later 2.x releases do not repeat this migration. Full detail:
[docs/migration.md](https://github.com/jrpbuilds/caduceus/blob/main/docs/migration.md),
[docs/release-notes.md](https://github.com/jrpbuilds/caduceus/blob/main/docs/release-notes.md).

## Labels today

| Label | Status |
| --- | --- |
| `autofix` (`ticket_label_code`) | Active — code / handoff tickets |
| `autoreview` | Reserved, inert |
| Investigation / `autofix-investigate` | Removed (v2.0.0) |

Legacy emoji `🤖 auto-fix` still remaps at config load to `autofix`. Re-label
open issues to the canonical name.

## Before the Investigation-removal upgrade

1. Stop the daemon.
2. `caduceus queue show` — note `investigation` rows (they will be terminated
   and archived).
3. Delete `ticket_label_investigation` from YAML if present — unknown field
   fails load.
4. Note sandbox networking: `sandbox.network` is `none` | `unrestricted`
   only — host networking is gone. `reserved_host_disk_mb: 0` now disables
   the disk watchdog (previously invalid).
5. Schedulers must call `caduceus run` explicitly — bare `caduceus` prints
   help and exits 0 (does not tick).

## After upgrade (first store open)

Startup reconcile terminates and archives non-terminal investigation rows:

| Pre-upgrade phase | Post-upgrade |
| --- | --- |
| `queued` / `in_progress` / `awaiting_review` | `skipped` + archived |
| `done` / `skipped` (already terminal) | unchanged |

- For code work: label issues `autofix`.
- For PR review: enable [Auto Review](Auto-Review) (OCI required). Default
  CI gate is on (`require_ci_pass: true`).
- Findings from skipped investigation rows are not recovered.

### Direct pre-1.0.0 → 2.0.0

Same first-open reconcile as above. You do not need to stop at a 1.0.0-era
binary. See [docs/migration.md](https://github.com/jrpbuilds/caduceus/blob/main/docs/migration.md)
for the 1.0.0-era deprecation path if you are mid-upgrade there.

### Schema 10

Stores written by 2.0.0 (including the Auto Review CI-rejection table) will
**not** open on an older binary. Backup before upgrading if you may roll
back.

## Rollback

2.0.0 stores remain loadable by a 1.0.0-era binary only if no reconcile
terminations have fired **and** the store is not schema-10. After
termination, those rows appear as `skipped` under 1.0.0-era. To re-queue
them, restore the pre-upgrade state backup before restarting under the
older binary. Schema-10 stores will not open on an older binary at all.

Parse-compat for old investigation rows lives in
`src/state/queue/legacy_investigation.rs` — do not delete it while any
supported upgrade path from a pre-2.0.0 store remains.

## Related

- [State Recovery](State-Recovery) — CLI playbooks; JSON→SQLite carries
  the issue queue, meta, and review sidecars into empty tables.
- [Configuration](Configuration) — removed keys fail load.
