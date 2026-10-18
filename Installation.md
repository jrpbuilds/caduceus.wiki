# Installation

Hermes plugin path (recommended) or standalone. Same daemon either way.

## Prerequisites

- **Hermes Agent** v0.22.x+ (plugin path)
- **Rust** 1.97+ (to build; `setup` builds for you on the plugin path)
- **Python 3.12+** (bridge / tests; repo `requires-python >= 3.12`)
- **Git** with non-interactive credentials for watched repos
- **Fine-grained GitHub PAT** — Metadata read; Contents / Issues / Pull requests
  read+write
- **OCI engine** (Docker or Podman) if you enable Auto Review

## Path 1: Hermes plugin

```bash
hermes plugins install barkley-assistant/caduceus --enable
hermes caduceus setup          # build binary, seed bridge
hermes caduceus cron-install   # ~2-minute no-agent job
hermes caduceus status
hermes caduceus doctor         # install + OCI readiness
```

- **`setup`** — build `--release --locked`, install `<plugin>/bin/caduceus`,
  create state dirs, seed `~/.hermes/caduceus/worker-bridge.py` if absent (never
  clobbers; may write `.new`).
- **`cron-install`** — one named no-agent job every 2 minutes. Hermes gateway
  (or managed cron) must be running.
- **`doctor`** — install health + live OCI checks.

### Update

```bash
hermes plugins update caduceus
hermes caduceus setup
```

### Uninstall

```bash
hermes caduceus cron-remove
hermes plugins remove caduceus
```

State, bridge, config, and repos survive.

## Path 2: Standalone

```bash
git clone https://github.com/barkley-assistant/caduceus
cd caduceus
cargo build --release --locked
install -m 0755 target/release/caduceus ~/.local/bin/caduceus
# ~/.config/caduceus/config.yaml — worker_command is mandatory
# cron: */2 * * * * ~/.local/bin/caduceus run >>... 2>&1
```

Standalone **must** set `worker_command`. `caduceus setup` only writes minimal
non-secret config; it does not build or seed the Hermes bridge.

## Cron contract

- Schedule **`caduceus run`**. Bare `caduceus` prints help and exits 0; it does
  **not** run a tick.
- Processed / idle / concurrent / cadence-gated / rate-limited / cancelled →
  exit 0 (diagnostics on stderr).
- Exit 1 → real failure (config, corruption, unrecovered pipeline).
- Whole-tick flock: multiple schedulers are safe; only one tick runs.

## Hosts

- **Linux** — tier 1 (CI + release).
- **macOS** — tier 2, CI-enforced.
- **Windows** — not supported (use WSL2 if you must).

## Next steps

1. Put clones at `<workdir_base>/<owner>/<repo>` with working `origin`.
2. Configure [Configuration](Configuration) (`watched_repos`, labels).
3. For PR review: OCI + [Auto Review](Auto-Review).
4. First traffic with `CADUCEUS_DRY_RUN=1`.
