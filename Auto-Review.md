# Auto Review

PR review half of Caduceus. Polls open PRs, admits new head SHAs, runs an
isolated OCI worker, publishes one sticky PASS/FAIL comment per PR.

Deep reference (in-repo):
[docs/auto-review.md](https://github.com/jrpbuilds/caduceus/blob/main/docs/auto-review.md).

## Enable

Requires OCI — TrustedHost is rejected at config load.

```yaml
caduceus:
  executor_mode: oci
  sandbox:
    image: registry.example.com/caduceus-worker@sha256:<64-hex-digest>
  auto_review:
    enabled: true
    # require_ci_pass: true   # default — omit, or set false for fire-on-push
    # cancel_if_merged: true  # default — cancel reviews when the PR merges
```

1. Run `caduceus doctor` (or `hermes caduceus doctor`).
2. Confirm `READY` for OCI.
3. Next tick discovers eligible PRs.

The `autoreview` GitHub label is reserved and **inert**. Dispatch is only
`auto_review.enabled: true`.

### Cancel on merge (default on)

Closed or merged PRs are never admitted. When a PR merges **after**
admission, `cancel_if_merged` (default `true`) cancels instead of posting
a sticky comment — pre-dispatch quiet skip, in-flight run-scoped kill
(`merge_poll_interval_seconds`, default `30`), and a finalize publication
backstop. Set `cancel_if_merged: false` to restore publish-on-merge.

## Eligibility

Admitted when all hold:

- PR open
- Not draft (unless `draft_pull_requests: true`)
- Head SHA not already reviewed / queued / CI-failed (unless trusted
  re-run)
- Not a fork, unless base repo is in `auto_review.fork_policy.allow_fork_prs`
  (quarantine clone)
- With `require_ci_pass: true` (the **default**): combined commit
  statuses + check runs on the watched **base** repo are success, or no
  CI is reported at all

Skips emit structured events — not silent:

| Condition | Event |
| --- | --- |
| Draft PR | `review_skipped_draft` |
| Fork PR (not in `allow_fork_prs`) | `review_skipped_fork_unsupported` |
| Already-reviewed / queued / CI-failed SHA | `review_skipped_already_complete` |
| CI still pending (or `action_required`) | `review_skipped_ci_pending` |
| CI failed (first sight) | `review_skipped_ci_failed` |
| Diff over 1 MiB budget | `review_skipped_oversized_pr` |

### CI gate (default on)

`auto_review.require_ci_pass` defaults to `true`. Pending checks defer
admission and re-evaluate every poll. A failing head is recorded in
`review_ci_rejections` (JSON sidecar or SQLite schema v10) and later
polls emit `review_skipped_already_complete` without another CI call.
Set `require_ci_pass: false` to restore fire-on-push.

A green re-run of a previously failed SHA (same commit) is **not**
auto-admitted — use `/caduceus review` or push a new head. The gate
queries the watched base repo only; fork CI that exists only on the
head repository looks like “no CI” and is admitted.

Fine-grained PATs need **Checks** and **Commit statuses** read for the
gate; classic `repo` already covers both. A 401/403 in the log usually
means those permissions are missing — see [Installation](Installation).

## Sticky comment and re-runs

- One comment per PR. Markers are generation-tagged
  (`<!-- caduceus-auto-review gen=N -->`).
- `publication_mode: update` (default) — PATCH the single sticky
  comment in place. Re-reviews (generation ≥ 2) prepend a
  `> [!IMPORTANT]` banner naming the short SHA and generation.
- `publication_mode: new_comment` — publish a fresh comment per
  generation; never edit history; banner suppressed.
- New heads re-review automatically.
- Allowlisted authors (`feedback_author_allowlist`) can comment
  `/caduceus review` (configurable via `rerun_command`) for a same-SHA
  re-run. Matching: own line, case-insensitive, not inside a fenced
  code block, once per comment. Empty allowlist = fail-closed.

## Verdict vs execution status

These are intentionally distinct:

- **Execution status** (`Success` / `Failure`) — did the review run?
  Drives retry.
- **Verdict** (`Pass` / `Fail`) — did the code pass? Drives
  publication only.

A FAIL verdict is a successful execution. A FAILED status is
infrastructure. Findings use severity `Blocking`, `Warning`, or
`Suggestion`.

## Operator CLI

```bash
caduceus review status [owner/repo] [--json]
caduceus review list [--json]
caduceus review show owner/repo PR [--json]
```

`caduceus status --json` (schema `7.8.0`) also reports zero-filled
`review_phases` and annotates tick-in-flight when live workers outlast
the last completed tick.

## Forks

Default: skip forks. Opt in per watched **base** repo:

```yaml
auto_review:
  enabled: true
  fork_policy:
    allow_fork_prs:
      - owner/repo
```

Trust model:
[fork-trust-posture.md](https://github.com/jrpbuilds/caduceus/blob/main/docs/security/fork-trust-posture.md).

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Config load fails mentioning TrustedHost | Set `executor_mode: oci` + `sandbox:` |
| No reviews | `enabled: true`? `doctor` READY? CI green/absent? open non-draft PRs? skip events in log? |
| CI pending forever | Stuck pending is never reviewed; check Actions / required checks |
| CI failed SHA skipped | Push a new head, or trusted `/caduceus review` |
| 401/403 on CI gate | PAT needs Checks + Commit statuses read |
| Review cancelled after merge | Expected with default `cancel_if_merged`; look for `review_skipped_pr_gone` reason `merged`, `review_cancelled_pr_merged`, or `last_publish_error: merged` |
| Stuck review | `review show owner/repo PR` — mutation → `NeedsAttention` |
| Oversized PR | Diff > 1 MiB → `review_skipped_oversized_pr` (no retry burn) |
| Forks skipped | list base repo in `allow_fork_prs` |

More: [Troubleshooting](Troubleshooting),
[docs/auto-review.md](https://github.com/jrpbuilds/caduceus/blob/main/docs/auto-review.md).
