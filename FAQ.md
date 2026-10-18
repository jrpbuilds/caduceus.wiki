# FAQ

**What does Caduceus do?**

Two jobs: (1) opt-in **Auto Review** of PRs in an OCI sandbox with a sticky
PASS/FAIL comment; (2) **implement handoff tickets** labeled `autofix` through
your AI harness. See [Home](Home).

**Does Caduceus replace human code review?**

No. Auto Review is a recommendation. Ticket PRs still need a human to merge.
There is no auto-merge.

**How do I turn on Auto Review?**

`executor_mode: oci` + digest-pinned `sandbox:` + `auto_review.enabled: true`.
Run `caduceus doctor` first. [Auto Review](Auto-Review).

**TrustedHost vs OCI?**

TrustedHost (default) runs the worker on the host and requires
`reduced_containment_acknowledged: true`. Auto Review **requires** OCI.

**Is Caduceus a GitHub App?**

No. Fine-grained PAT today.

**Windows?**

No. Linux tier-1; macOS tier-2 (CI). WSL2 if you must.

**HTTP API / webhooks?**

No. Pull-only. Webhook shims are your code.

**Without Hermes?**

Yes — [Installation](Installation). Same daemon; you wire cron and set
`worker_command`.

**Database?**

Local state dir. JSON default; SQLite via `caduceus migrate-state --to-sqlite`.

**Two daemons?**

Same host, different state dirs/labels: ok. Same repos from two hosts: no (they
race).

**Why no GitHub token in the worker?**

Security model. Always denied. Worker uses the local clone + context JSON.

**Why was my comment rejected for “caduceus”?**

Only if that substring is in `comment_forbidden_strings` (default `[]`). Fix the
outbound text or the list — see [Troubleshooting](Troubleshooting).

**Dry-run?**

`dry_run: true` or `CADUCEUS_DRY_RUN=1` — no commit/push/comment/PR/
label/close; writes `.dry-run.md`.

**Investigation tickets?**

Removed. Config key `ticket_label_investigation` fails load. Use `autofix` for
code work and Auto Review for PRs. [Migration](Migration).

**Corrupt state?**

[State Recovery](State-Recovery) — never hand-edit.

**Contribute / security?**

[CONTRIBUTING.md](https://github.com/barkley-assistant/caduceus/blob/main/CONTRIBUTING.md),
[SECURITY.md](https://github.com/barkley-assistant/caduceus/blob/main/SECURITY.md).
