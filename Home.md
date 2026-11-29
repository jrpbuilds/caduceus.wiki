<p align="center">
  <img src="https://github.com/barkley-assistant/caduceus/raw/main/caduceus-logo.webp" width="360" alt="Caduceus">
</p>

# Caduceus

<p align="center"><em>Your agent does the thinking. Caduceus does the paperwork.</em></p>

Caduceus is a Hermes-managed Unix tick daemon that:

1. **Auto-reviews pull requests** in an OCI sandbox (opt-in) — sticky PASS/FAIL
   with findings; trusted `/caduceus review` re-runs. By default it waits for
   green CI (or no CI) before admitting a head (`require_ci_pass: true`).
2. **Implements handoff tickets** labeled `autofix` — claim, worktree, your AI
   harness, then commit / push / PR / comment / close, with checkpoints before
   each side effect.

One Rust binary, one Python bridge you own, one Hermes plugin. Pull-only. No
auto-merge. Your credentials stay on your host (API PAT and git push are
separate — see [Installation](Installation)).

## Get it running

```bash
hermes plugins install barkley-assistant/caduceus --enable
hermes caduceus setup
hermes caduceus cron-install
hermes caduceus status
```

Full paths (including standalone): [Installation](Installation).

### Checking status from chat

- **`/caduceus-status`** — compact chat verdict (emoji line, issue + review
  activity, live workers including `#pr/N`, tick-in-flight). Same facts as
  `hermes caduceus status`, shorter.
- **`caduceus:caduceus` skill** (opt-in) — load with
  `skill_view("caduceus:caduceus")` for queue/recovery guidance covering all
  four queue actions.

CLI depth:
[docs/cli.md](https://github.com/barkley-assistant/caduceus/blob/main/docs/cli.md).

> **The one rule**
>
> Never edit Caduceus state, claim files, or transcripts by hand. Use
> [State Recovery](State-Recovery) when something is wedged.

## Start here

| Page | What you get |
| --- | --- |
| [Installation](Installation) | Hermes / standalone, cron, auth, worker image, doctor |
| [Configuration](Configuration) | Keys that matter, sandbox, auto_review (incl. CI gate) |
| [Auto Review](Auto-Review) | Enable OCI review, CI gate, sticky comments, re-runs |
| [The Bridge](The-Bridge) | Issue + PR worker contracts, OCI mounts, harness.py |
| [State Recovery](State-Recovery) | Queue / review / migrate / worktree-gc |
| [Troubleshooting](Troubleshooting) | Symptom → fix (incl. status / logs / CI skips) |
| [FAQ](FAQ) | Short policy answers |
| [Migration](Migration) | Investigation removal, schema-10, labels |

In-repo depth:
[CLI](https://github.com/barkley-assistant/caduceus/blob/main/docs/cli.md),
[Auto Review](https://github.com/barkley-assistant/caduceus/blob/main/docs/auto-review.md),
[Migration](https://github.com/barkley-assistant/caduceus/blob/main/docs/migration.md).

## What Caduceus is not

- **Not an agent framework.** Your harness thinks; Caduceus runs the loop and
  lands the result.
- **Not a CI/CD replacement.** No build/test/deploy pipeline. Auto Review can
  *gate on* CI; it does not replace it.
- **Not a cloud service.** Runs on your machine with your token.
- **Not an auto-merger.** Reviews recommend; PRs wait for a human.
