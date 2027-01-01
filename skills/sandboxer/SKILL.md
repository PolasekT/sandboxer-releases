---
name: sandboxer
description: Use sandboxer to run coding agents and commands in an unprivileged Linux sandbox for the user. Covers installing and upgrading, choosing a safe run, configuring apps, services, providers, mounts and secrets, troubleshooting denied or failing runs, and orchestrating agents (agent API, spawn catalogues, orchestrator entries, operator services, audit and model-traffic review). Use when the user mentions sandboxer, wants to run an agent or untrusted code in a sandbox, or asks why a sandboxed run was blocked.
---

# sandboxer

`sandboxer` runs an app (usually a coding agent such as OpenCode or Claude
Code) or a plain command in an unprivileged Linux sandbox:
- **The workspace** keeps the same absolute path inside the sandbox.
- **The rest of the home directory is hidden.**
- **The network** is limited to named services.

It's a single binary, with no root and no daemon. This skill matches
**sandboxer v0.8.0** (run-spec/agent contract `1.20.0`). Check what is
installed with `sandboxer version`.

You are acting **for the user, on the host**. If you are yourself inside a
sandboxer sandbox (`/run/sandboxer/policy.json` exists), you can't change
its configuration: tell the user what to change instead. Inside a sandbox,
commands that would start or plan a run (`run`, `run --explain`, `plan
explain`) are refused on purpose. A spawn parent's `sandboxer child` commands
are the one exception.

## Rules

1. **Inspect before changing anything.** Use `sandboxer config path`,
   `sandboxer config show`, `sandboxer app list`, `sandboxer service list`
   and `sandboxer doctor`.
2. **Explain before running.** Before starting a run, check it with
   `sandboxer run --explain …` or `sandboxer plan explain …`, and show the
   user the parts that matter: workspace mode, network, mounts and secrets.
3. **Never write secrets** into config files, specs, scripts, logs or your
   answers.
   - **Credentials** are referenced by source, never written as values:
     `keyring:…`, `file:…`, `command:…` or `env:…`.
   - **Never print** a token or a credential file's contents.
4. **Ask before weakening isolation.** These need the user's explicit,
   informed consent each time:
   - the network: `--net host`, `--net internet`, host services,
     `allow_private`;
   - mounts: extra mounts and `--mount-force`;
   - trust and protections: `--trust-project-config`, `sandboxer trust`,
     `--writable-agent-config`;
   - confinement: `--confinement lower`, GPUs;
   - interception: `--transparent-intercept mitm-all`.

   Never add these silently to "make it work".
5. **Prefer named services and apps** over ad-hoc flags. Widen the network
   with a named service or one `--allow` host, not a broader mode.
6. **Generated config belongs to the user.** Don't overwrite existing files
   (`config generate --force` only when asked). Use
   `sandboxer config migrate` to merge new defaults.
7. **Don't leave files in the user's repository** unless asked. Runtime
   state lives in `~/.local/state/sandboxer`. If a command creates project
   files (`sandboxer init`), say which ones, with a `.gitignore` hint.
8. **Report honestly.** If a requested protection can't be applied, say so.
   Examples: cgroup limits on a host without delegation, or no Bubblewrap
   overlay support.

## Task router

| The user wants to… | Read |
| --- | --- |
| install, upgrade, check the host | [run-and-review.md](references/run-and-review.md) §1 |
| run an agent or a command safely | [run-and-review.md](references/run-and-review.md) §2–3 |
| add an app, service, provider, mount, layer, secret mask | [configure.md](references/configure.md) |
| understand why a run was denied, failed, or is stuck | [troubleshoot.md](references/troubleshoot.md) |
| drive an agent from a program, run role agents, spawn helpers, launch an orchestrator, give runs containers, review a team | [orchestrate.md](references/orchestrate.md) |
| know what sandboxer protects against and what it doesn't | [safety.md](references/safety.md) |

## Command map

```sh
sandboxer doctor                         # host and config checks
sandboxer run opencode                   # an agent in the current project (default network profile)
sandboxer run --net none -- make test    # a command, no network
sandboxer run --mode overlay opencode    # changes kept aside until you apply them
sandboxer run --explain opencode         # what a run would do, without starting it
sandboxer status                         # live and recent runs
sandboxer session list --all             # run history
sandboxer report --last                  # what the last run did (redacted)
sandboxer proxy explain example.com:443                 # why a host is allowed or denied
sandboxer policy suggest --last          # review-only suggestions from denials
sandboxer agent audit --summary          # recorded conversations, one row per run
sandboxer clean --stale --dry-run        # what stale state would be removed
```

Every command has `--help`, and most accept `--json`. Exit codes and JSON
shapes are versioned (`sandboxer version --json` reports the contract).

## Typical flows

**"Run this agent on my repo, safely":**
1. `sandboxer doctor`;
2. `sandboxer run --explain <app>`, and summarize it for the user;
3. `sandboxer run <app>`. For a repository you don't trust, suggest
   `--mode overlay`, then `sandboxer overlay diff` and `overlay apply`.

**"It was blocked":**
1. `sandboxer report --last`;
2. `sandboxer proxy logs <run>` or `sandboxer egress explain <run>`;
3. `sandboxer policy suggest --run <run>`;
4. propose the narrowest fix (a named service or one host), and let the
   user decide.

**"Run several agents":** read [orchestrate.md](references/orchestrate.md)
first. Pick the pattern that fits:
- a program drives agents (`--agent-api` and the client crate);
- an agent starts helpers (`--spawn`);
- a pinned orchestrator (`run --entry`).
