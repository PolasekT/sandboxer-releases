# Troubleshooting

Start with facts, never with a workaround:
```sh
sandboxer version
sandboxer doctor                 # add --json for details
sandboxer config validate
sandboxer status                 # live and recent runs
sandboxer report --last          # what the last run did, including denials
```

Report to the user:
- the exact command;
- the redacted error;
- the relevant `doctor` lines;
- what you propose.

**Don't fix things by weakening isolation:** `--net host`, `--mount-force`,
`--confinement lower`, trusting project config. Don't fix them by deleting
state either.

## Symptoms

### "Blocked by sandboxer" / 403 / a request fails
- **How to recognize it:** the proxy answers denials with `403 Blocked by
  sandboxer` and an `X-Sandboxer-Denied: <host:port> …` header. An upstream
  403 has no such header.
- **Find the decision:**
  ```sh
  sandboxer proxy logs <run>
  sandboxer proxy explain api.example.com:443   # needs DNS; else: proxy test https://api.example.com/
  sandboxer policy suggest --run <run>       # review-only suggestions
  ```
- **The fix:** the narrowest that works. Add a named service
  (`--service github`; `sandboxer service show pypi` shows that `pypi`
  also covers `files.pythonhosted.org`), or one host (`--allow api.example.com:443`), or
  persist it in a network profile ([configure.md](configure.md) §2).
- **Tools that ignore `HTTP_PROXY`** (raw TCP, SSH, UDP) can't work in
  `proxy` mode. Say so, and offer `--net transparent` (public only) as the
  user's choice.

### `egress` quarantine or taint
If the run uses `--egress`:
- `sandboxer egress status <run>` and `sandboxer egress explain <run>`;
- `sandboxer egress approve <run> …` only with the user;
- `sandboxer egress reset <run>` after review.

### The run won't start
- **`doctor` shows the cause** for Bubblewrap, user namespaces, AppArmor,
  SELinux, and overlay support.
- **`refusing sensitive app mount source …` or `… mount source`:** a mount
  points at a sensitive host path. Show it to the user. Only they decide on
  `--mount-force`.
- **"resolves outside the workspace":** a symlink inside the project points
  out of it. Remove or fix the link; it isn't a sandboxer bug.
- **`run id '…' already exists`:** use another `--run-id`. Or remove the
  old one with `sandboxer session remove <id>` after checking it's stopped.
- **Profile in use:** another run holds the agent profile. Wait, stop it,
  or use `--profile fresh`.
- **Config errors:** `sandboxer config validate` names the key.
  `sandboxer config migrate` handles schema changes; it asks before
  rewriting and keeps backups.

### A file is missing or read-only inside the sandbox
- **Only the workspace and what the app needs are visible.** Check with
  `sandboxer run --explain <app>`.
- **Masks:** secret-scan masks, `visibility.ignore`, `--protect` and
  `--exec-surfaces ro` make files empty or read-only on purpose.
  `sandboxer report --last` lists them.
- **Inside a run,** `/run/sandboxer/policy.json` and
  `/run/sandboxer/AGENTS.md` describe its limits.

### A child or helper agent is refused (spawn)
- **The refusal names the rule:** `forbidden` with, for example,
  `network_providers: provider not in parent` or `budget: token budget
  exhausted`.
- **The fix is the operator's:** widen the parent run, or change the role
  and re-add it with `sandboxer spawn catalogue add`. Never widen from
  inside the sandbox.
- **`source changed`:** someone edited a role file. Review it with
  `sandboxer spawn catalogue diff <catalogue>`, then re-add it.

### An agent waits forever
- **Approvals:** `sandboxer approve` lists pending tool approvals. Claude
  Code asks for some. For unattended runs, `--agent-permissions allow` (or
  `agent_permissions = "allow"` in a spec or role) answers them
  automatically. Ask the user first.
- **Usage limits:** `sandboxer session usage <run>` shows them.
- **Logs:** `sandboxer session logs <run>`, and for detached runs
  `sandboxer session attach <run>`.

### Leftovers
```sh
sandboxer session list --all
sandboxer clean --stale --dry-run   # show first, then run without --dry-run with the user's OK
sandboxer session remove <id>
```

## Where things are (read-only inspection)

| What | Where |
| --- | --- |
| user config | `~/.config/sandboxer/` |
| runs, logs, records | `~/.local/state/sandboxer/runs/<run>/` |
| agent profiles | `sandboxer profile list` |
| a run's own policy (inside) | `/run/sandboxer/policy.json` |

Don't edit run records or state files by hand; use the commands.
