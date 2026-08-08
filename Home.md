# Caduceus

Caduceus is a Hermes Agent plugin daemon that watches your
watched GitHub repositories, claims issues, dispatches
workers, and finalises the result — commit, push, pull
request, comment — with durable checkpoints at every step.
A crash mid-work resumes from the last checkpoint instead
of re-running side effects.

The daemon is one Rust binary, one Python bridge, one
Hermes plugin. It is small on purpose: the supervisor
contract is the design, not a framework.

## The one rule

**Never edit daemon state, claim files, or transcripts
directly.** State recovery has its own page — follow it
when something is corrupt or wedged:

- [State Recovery](State-Recovery) — corruption, migration,
  queue reset, lock cleanup

## The manual

Pick the page that matches what you're trying to do:

- [Installation](Installation) — install on a new host
  (Hermes plugin path or standalone)
- [Configuration](Configuration) — the full config schema
- [The Bridge](The-Bridge) — write or modify
  `worker-bridge.py`
- [Architecture](Architecture) — internal design
- [Plugin Lifecycle](Plugin-Lifecycle) — the Hermes plugin
  lifecycle
- [Hermes Integration](Hermes-Integration) — cron, gateway,
  slash commands
- [CI](CI) — the GitHub Actions matrix and required-check
  contract
- [Troubleshooting](Troubleshooting) — something broke
- [FAQ](FAQ) — common questions
- [Public Voice](Public-Voice) — the public-voice rule

The migration procedure for replacing a prior install is in
the repository [README](https://github.com/barkley-assistant/caduceus#readme).
Operators with an outage should not have to navigate a docs
tree.

## Contributing

Contributor guidance lives in the repository:
[AGENTS.md](https://github.com/barkley-assistant/caduceus/blob/main/AGENTS.md),
[CONTRIBUTING.md](https://github.com/barkley-assistant/caduceus/blob/main/CONTRIBUTING.md),
and the [README](https://github.com/barkley-assistant/caduceus#readme).
