# Running and reviewing

## 1. Install, upgrade and check the host

```sh
# once: trust the release signing key, then install to ~/.local/bin
mkdir -p ~/.config/sandboxer
curl -fsSL https://raw.githubusercontent.com/PolasekT/sandboxer-releases/master/release_allowed_signers \
  -o ~/.config/sandboxer/release_allowed_signers
curl -fsSL https://raw.githubusercontent.com/PolasekT/sandboxer-releases/master/install.sh |
  SANDBOXER_STREAM=release \
  SANDBOXER_RELEASE_ALLOWED_SIGNERS=~/.config/sandboxer/release_allowed_signers \
  bash

sandboxer version            # installed version, contract version
sandboxer doctor             # host support and config problems (add --json for details)
sandboxer upgrade --check    # is there a newer release?
sandboxer upgrade            # verify and swap the binary; keeps the previous one
sandboxer upgrade --rollback # back to the previous binary and its config
```

- **What sandboxer needs:** Linux, Bubblewrap (`bwrap`; 0.13 or newer for
  overlay mode), and unprivileged user namespaces.
- **Optional:**
  - `pasta` and `nft` for `--net transparent`;
  - rootless `podman` for operator services;
  - `systemd --user` with cgroup delegation for enforced CPU and memory
    limits.

  `doctor` reports what's missing and what that disables.
- **Stable vs dev:** stable releases are signed. Development prereleases
  (`sandboxer upgrade --stream dev`) are only for testing.

## 2. Choosing a run

```sh
sandboxer run opencode                        # an app, in the current directory
sandboxer run -d ~/src/project opencode       # another workspace
sandboxer run --net none -- cargo test        # an ad-hoc command, no network
sandboxer run shell                           # an interactive shell in the sandbox
```

**Workspace mode (`--mode`):**

| Mode | What the agent can do | Use when |
| --- | --- | --- |
| `rw` (default for agents) | edit the project directly | you trust the task and use git |
| `overlay` | edit a private copy; you review and apply | an untrusted repo or a risky task |
| `ro` | read only | analysis, review |

- **Overlay mode:** inspect the changes with `sandboxer overlay diff <run>`,
  and apply them with `sandboxer overlay apply <run>`. Runs with
  `--store-patch` keep a patch for `sandboxer patch apply`.
- **Finer control in `rw`:**
  - `--protect .git` makes a path read-only;
  - `--writable-only src` makes only the listed paths writable;
  - `--exec-surfaces ro` blocks changes to git hooks, editor tasks and
    agent configs, which run on the host later.

**Network (`--net`):**

| Mode | Meaning |
| --- | --- |
| `none` | no network at all |
| `proxy` (default for agents) | only the app's named services and your `--allow` rules, through sandboxer's proxy |
| `internet` | public HTTP(S) through the proxy, private networks blocked. Ask the user first |
| `transparent` | raw public TCP/UDP for tools that ignore proxies (needs pasta) |
| `host` | no network isolation. Only on the user's explicit request |

Widen narrowly:
- `--service github` adds a named service, and `sandboxer service list`
  shows the catalog;
- `--allow api.example.com:443` adds one host.

**Profiles:** an agent's own data (sessions, auth) lives in a per-project
profile by default. Use `--profile fresh` for a throwaway one;
`sandboxer profile list` shows them.

**Tools from the host:** `--layer rust`, `--layer node`, `--layer python`
or `--layer chromium` mount a host toolchain read-only, with its credential
files masked. `sandboxer layer list` shows what's available.

## 3. Check a run before starting it

```sh
sandboxer run --explain opencode           # human-readable plan
sandboxer run --explain-json opencode      # the same as JSON
sandboxer plan explain --app opencode      # the effective plan for an app (or --spec run.toml)
sandboxer proxy config --app opencode      # services, providers and endpoints the app gets
```

Read the plan back to the user: the workspace path and mode, the network
mode and services, extra mounts, secrets (names only), the profile and
protections.

## 4. Background runs and sessions

```sh
sandboxer run --detach --run-id fix-1 opencode-ei -- run "Fix the failing test"
sandboxer status                 # live and recent runs
sandboxer session list --all     # history, including failed and lost runs
sandboxer session attach fix-1   # take over the terminal
sandboxer session logs fix-1
sandboxer session stop fix-1
sandboxer session remove fix-1   # remove a stopped run's records
```

Detached runs can have a lease (`--lease 2h`), an idle timeout
(`--idle-timeout 30m`) and a maximum duration (`--max-duration 4h`).

## 5. Review what a run did

```sh
sandboxer report --last                              # network, file changes, limits (redacted)
sandboxer report --last --format html --output report.html
sandboxer session replay --last                      # the terminal, via asciinema
sandboxer proxy logs <run>                           # network decisions
sandboxer session revert-exec <run> --dry-run        # host-executed files the run changed
```

**For agents with recorded conversations** (`--record-conversation`):
```sh
sandboxer agent audit --summary                      # one row per run
sandboxer agent audit <run> --with exec,fs,net       # one timeline
sandboxer agent audit <run> --html report.html       # shareable, read-only
```

- **What reports contain:** they never include credentials, request bodies
  or file contents.
- **The conversation log** redacts only the secrets sandboxer knows, so
  treat it like the workspace itself.

## 6. Interactive tools

- **`sandboxer dash`:** a dashboard of runs, network decisions and audits.
- **`sandboxer wizard`:** guided creation of apps, services and network
  profiles.
- **`sandboxer pair`:** a shared terminal with an MCP-only agent, in tmux.
