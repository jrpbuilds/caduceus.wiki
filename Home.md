<p align="center">
  <img src="https://github.com/barkley-assistant/caduceus/raw/main/caduceus-logo.webp" width="360" alt="Caduceus">
</p>

# Caduceus

<p align="center"><em>Your agent does the thinking. Caduceus does the paperwork.</em></p>

Caduceus is a Hermes-managed Unix tick daemon that:

1. **Auto-reviews pull requests** in an OCI sandbox (opt-in) — sticky PASS/FAIL
   with findings; trusted `/caduceus review` re-runs.
2. **Implements handoff tickets** labeled `autofix` — claim, worktree, your AI
   harness, then commit / push / PR / comment / close, with checkpoints before
   each side effect.

One Rust binary, one Python bridge you own, one Hermes plugin. Pull-only. No
auto-merge. Your credentials stay on your host.

## Get it running

```bash
hermes plugins install barkley-assistant/caduceus --enable
hermes caduceus setup
hermes caduceus cron-install
hermes caduceus status
```

Full paths (including standalone): [Installation](Installation).

> **The one rule**
>
> Never edit Caduceus state, claim files, or transcripts by hand. Use
> [State Recovery](State-Recovery) when something is wedged.

## Start here

| Page | What you get |
| --- | --- |
| [Installation](Installation) | Hermes / standalone, cron, hosts, doctor |
| [Configuration](Configuration) | Keys that matter, sandbox, auto_review, reference |
| [Auto Review](Auto-Review) | Enable OCI review, sticky comments, re-runs |
| [The Bridge](The-Bridge) | Issue + PR worker contracts, harness.py |
| [State Recovery](State-Recovery) | Queue / review / migrate / worktree-gc |
| [Troubleshooting](Troubleshooting) | Symptom → fix |
| [FAQ](FAQ) | Short policy answers |
| [Migration](Migration) | Investigation removal, label changes |

In-repo depth:
[CLI](https://github.com/barkley-assistant/caduceus/blob/main/docs/cli.md),
[Auto Review](https://github.com/barkley-assistant/caduceus/blob/main/docs/auto-review.md).

## What Caduceus is not

- **Not an agent framework.** Your harness thinks; Caduceus runs the loop and
  lands the result.
- **Not a CI/CD replacement.** No build/test/deploy pipeline.
- **Not a cloud service.** Runs on your machine with your token.
- **Not an auto-merger.** Reviews recommend; PRs wait for a human.
