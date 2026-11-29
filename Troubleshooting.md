# Troubleshooting

Start with `<state_dir>/processor.log` and `caduceus status --json` (or `hermes
caduceus logs` / `logs --doctor`).

## Install

| Symptom | Fix |
| --- | --- |
| `setup`: rustc not found | Install rustup; ensure `~/.cargo/bin` on PATH for the Hermes user |
| rustc too old | `rustup update` (need 1.97+) |
| Cargo.lock would need updates | Build uses `--locked`; update/commit lockfile, rerun setup |
| Standalone: `worker_command` required | Set it under `caduceus:` — see [Configuration](Configuration) |

## Auth / polling

| Symptom | Fix |
| --- | --- |
| `last_http_status: 401` | Refresh PAT scopes (Metadata, Contents, Issues, PRs) |
| `next_allowed_poll_at` in future | Rate limit — wait for reset; do not bypass |
| Concurrent tick message | Exit 0 is normal. Exit 1 on lock → check `state_dir` mode 0700 / owner |

## Tickets not claimed

Check cadence (`poll_interval_seconds`), `next_attempt_at`, and `phases.*` in
`status --json`. Label must be canonical `autofix` (or your
`ticket_label_code`). Legacy emoji alone is not enough after upgrade — re-label
issues.

Repeated same failure → read transcript, then `caduceus queue reset owner/repo#N
--dry-run`.

## Auto Review / OCI

| Symptom | Fix |
| --- | --- |
| Config load: Auto Review needs OCI | `executor_mode: oci` + digest-pinned `sandbox:` |
| `doctor` UNAVAILABLE on TrustedHost | Expected until you switch to OCI |
| Reviews not appearing | `auto_review.enabled`? doctor READY? open non-draft PRs? forks need `allow_fork_prs`; CI pending/failed (`review_skipped_ci_*`); 401/403 = token missing Checks/Commit statuses read; check skip events in log |
| Stuck review | `caduceus review show owner/repo PR` |
| Drafts skipped | `draft_pull_requests: true` |
| Forks skipped | list watched **base** repo in `fork_policy.allow_fork_prs` |

Full checklist: [Auto Review](Auto-Review) and
[docs/auto-review.md](https://github.com/barkley-assistant/caduceus/blob/main/docs/auto-review.md).

## Worker / bridge

| Symptom | Fix |
| --- | --- |
| Exit 2 missing env | Daemon should supply `CADUCEUS_*`; check log; re-seed bridge for PR path |
| Exit 137 | Hard timeout — raise `worker_timeout_seconds` or fix hang |
| Empty `worker-result.json` | Harness must write valid schema before exit 0 |
| Hang forever | Transcript under `runs/<run_id>.log`; supervisor SIGTERM→SIGKILL |

## Cron

- Fires but nothing: check `processor.log` and that the wrapper calls `caduceus
  run` (not bare `caduceus`).
- Never fires: Hermes gateway / managed cron down.
- Slower cadence: edit cron interval; `poll_interval_seconds` is a floor.

## Corrupt state

`state_corrupt: true` → [State Recovery](State-Recovery). Do not edit files in
place.

## Public-voice rejection

Outbound text matched `comment_forbidden_strings` (default empty — only
configured substrings). Fix the summary/template; don't fight the filter.

## Review crash semantics (summary)

- Mid-run kill → next tick reconciles OCI + reaps dead claims → re-queue.
- Mid-publish → resume via sticky marker; no duplicate comment.
- Older generation finishing late → history kept; sticky comment stays newer
  generation.
- Terminal skips (mutation / SHA gone / PR gone / oversized) do not burn the
  normal worker retry budget.

## Getting help

Include: `caduceus status --json`, log tail, `last_error`, transcript path. No
secrets. File on the project GitHub issues.
