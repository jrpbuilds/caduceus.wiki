# The Bridge

Integration surface between Caduceus and your AI harness.

Setup seeds `~/.hermes/caduceus/worker-bridge.py` (never overwritten on update;
may write a sibling `.new`). Prefer the small harness hook:

1. Copy `plugin-assets/caduceus_harness.py.example` →
   `$HERMES_HOME/caduceus/harness.py`
2. Implement `run_task(ctx)` returning the harness argv
3. Parent bridge loads it, runs inside the worktree, synthesizes
   `worker-result.json` when needed

Legacy full-bridge edits via `invoke_harness(...)` still work.

Re-seed (`hermes caduceus setup`) before enabling Auto Review — older bridges
fail closed on the PR env contract.

## Two work targets

| Mode | Marker | Result |
| --- | --- | --- |
| Issue / ticket | (no `CADUCEUS_WORK_TARGET`) | Issue `worker-result.json` |
| PR review | `CADUCEUS_WORK_TARGET=pr` | `ReviewResult` at `CADUCEUS_RESULT_PATH` |

### Shared env

| Variable | Meaning |
| --- | --- |
| `CADUCEUS_CONTEXT_JSON` | Structured run context |
| `CADUCEUS_RUN_ID` | Run id / transcript name |
| `CADUCEUS_WORKTREE_PATH` | Isolated worktree |
| `CADUCEUS_RESULT_PATH` | Where to write the result file |

### Issue path

| Variable | Meaning |
| --- | --- |
| `CADUCEUS_ISSUE_*` | number, title, body, repo, labels JSON |
| `CADUCEUS_BRANCH_NAME` | Daemon-owned branch — read only |

### PR path

| Variable | Meaning |
| --- | --- |
| `CADUCEUS_WORK_TARGET` | `pr` |
| `CADUCEUS_PR_NUMBER` / `CADUCEUS_PR_REPO` | PR identity |
| `CADUCEUS_PR_BASE_SHA` / `CADUCEUS_PR_HEAD_SHA` | Frozen SHAs |

Plus `worker_env_allowlist` / defaults (`PATH`, `HOME`, `OPENAI_*`, …). **GitHub
tokens are always denied** (`GITHUB_TOKEN`, `CADUCEUS_GITHUB_TOKEN`, `GH_TOKEN`,
…) — not configurable.

## Issue result (`worker-result.json`)

```json
{
  "status": "success",
  "summary": "Markdown for the PR body",
  "commit_message": "fix(component): description",
  "pull_request_title": "fix(component): description"
}
```

- `status` must be `"success"`.
- Unknown top-level fields rejected; file capped at 1 MiB.
- Optional `artifacts` map may appear in the PR body.

## Review result

PR path requires a review-shaped document (schema enforced by the daemon):
`schema_version`, execution `status`, and `review.verdict` / findings. See
[docs/auto-review.md](https://github.com/barkley-assistant/caduceus/blob/main/docs/auto-review.md)
and `src/worker/review_prompt.rs`. Missing result file on the PR path is an
execution failure (no issue-path fallback).

## Exit codes

- `0` — success; daemon reads the result file and finalizes.
- Non-zero — failure; transcript captured; retry budget applies (issue path). Do
  not retry inside the bridge.

## Must not

- Write into `<state_dir>`
- Create or rename git branches
- Call the GitHub API (no token)
- Install signal handlers or daemonize children
- Retry the harness internally
