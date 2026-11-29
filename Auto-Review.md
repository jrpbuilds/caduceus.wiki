# Auto Review

PR review half of Caduceus. Polls open PRs, admits new head SHAs, runs an
isolated OCI worker, publishes one sticky PASS/FAIL comment per PR.

Deep reference (in-repo):
[docs/auto-review.md](https://github.com/barkley-assistant/caduceus/blob/main/docs/auto-review.md).

## Enable

Requires OCI — TrustedHost is rejected at config load.

```yaml
caduceus:
  executor_mode: oci
  sandbox:
    image: registry.example.com/caduceus-worker@sha256:<64-hex-digest>
  auto_review:
    enabled: true
    # require_ci_pass: true  # default — set false for fire-on-push
```

1. Run `caduceus doctor` (or `hermes caduceus doctor`).
2. Confirm `READY` for OCI.
3. Next tick discovers eligible PRs.

The `autoreview` GitHub label is reserved and **inert**. Dispatch is only
`auto_review.enabled: true`.

## Eligibility

Admitted when all hold:

- PR open
- Not draft (unless `draft_pull_requests: true`)
- Head SHA not already reviewed / queued / CI-failed (unless trusted re-run)
- Not a fork, unless base repo is in `auto_review.fork_policy.allow_fork_prs`
  (quarantine clone)
- CI green or absent when `require_ci_pass` is on (default): pending
  defers (`review_skipped_ci_pending`); failure records the SHA
  (`review_skipped_ci_failed`) and later polls are
  `review_skipped_already_complete`

Skips emit structured events (`review_skipped_draft`,
`review_skipped_fork_unsupported`, `review_skipped_ci_*`, …) — not silent.

## Sticky comment and re-runs

- One comment per PR (`<!-- caduceus-auto-review -->`), updated in place
  (`publication_mode: update`) or one comment per generation (`new_comment`).
- New heads re-review automatically.
- Allowlisted authors (`feedback_author_allowlist`) can comment `/caduceus
  review` (configurable via `rerun_command`) for a same-SHA re-run. Empty
  allowlist = fail-closed.

## Operator CLI

```bash
caduceus review status [owner/repo] [--json]
caduceus review list [--json]
caduceus review show owner/repo PR [--json]
```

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
[fork-trust-posture.md](https://github.com/barkley-assistant/caduceus/blob/main/docs/security/fork-trust-posture.md).

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Config load fails mentioning TrustedHost | Set `executor_mode: oci` + `sandbox:` |
| No reviews | `enabled: true`? `doctor` READY? open non-draft PRs? skip events in log? |
| Stuck review | `review show owner/repo PR` |
| Forks skipped | list base repo in `allow_fork_prs` |

More: [Troubleshooting](Troubleshooting),
[docs/auto-review.md](https://github.com/barkley-assistant/caduceus/blob/main/docs/auto-review.md).
