# sandboxer

Run coding agents on your real projects without handing them your whole machine.

```sh
cd ~/src/my-project
sandboxer run opencode
```

The agent sees your project at the same path as on the host. It does not see
the rest of your home directory, your SSH keys or other projects. Its network is
limited to the services it needs. sandboxer is a single static Linux binary: no
root, no daemon and no container images.

This repository hosts the release binaries and the installer. The source
repository is private.

**Current stable release:** `v0.7.0`. Keep agents running and talk to them
through a private API, delegate work to role agents, record and audit what
they said, edit together in vim, and drive it all from Rust
([what's new](#whats-new-in-v070)).

**Development prerelease:** `v0.7.1-dev.1` is the caller release candidate
for `v0.7.1`. It adds read-only `/run/sandboxer/policy.json` (`policy.v1`),
opt-in secret-scan directory masks, run-spec fields with result-enforced
locks and provenance, offline `sandboxer app models`, and explicit
`--git-alternates` read-only object-store mounts for shared-clone workflows
(contract `1.12.0`). It also fixes the Chromium profile usage line, the idle
timeout rule, and runtime fallback/socket-path checks, and hardens the
alternates parser, directory-mask walk, lock coverage, and symlink handling
after the focused audit and verifier gate. The nested-alternates walk skips
dependency/cache trees (V-6 limitation; it can only reach object stores
already visible in the sandbox). Install it with the dev stream or an
explicit version.

---

## Install

**1. Trust the release signing key** (once):

```sh
mkdir -p ~/.config/sandboxer
curl -fsSL https://raw.githubusercontent.com/PolasekT/sandboxer-releases/master/release_allowed_signers \
  -o ~/.config/sandboxer/release_allowed_signers
```

**2. Install the latest stable release:**

```sh
curl -fsSL https://raw.githubusercontent.com/PolasekT/sandboxer-releases/master/install.sh |
  SANDBOXER_STREAM=release \
  SANDBOXER_RELEASE_ALLOWED_SIGNERS=~/.config/sandboxer/release_allowed_signers \
  bash
```

**3. Check your host:**

```sh
sandboxer doctor
```

The installer puts `sandboxer` in `~/.local/bin`, verifies `SHA256SUMS` and its
signature, and never uses `sudo` or edits your shell rc files. Run from a
terminal, it offers to fetch the signing key for you.

<details>
<summary>Development prereleases and pinned versions</summary>

```sh
# Latest development prerelease (checksum-only when no signers file is set up)
curl -fsSL https://raw.githubusercontent.com/PolasekT/sandboxer-releases/master/install.sh |
  SANDBOXER_STREAM=dev bash

# A specific version
curl -fsSL https://raw.githubusercontent.com/PolasekT/sandboxer-releases/master/install.sh |
  SANDBOXER_VERSION=v0.7.0 bash
```

</details>

### Requirements

- Linux (x86_64 or aarch64) with unprivileged user namespaces
- [Bubblewrap](https://github.com/containers/bubblewrap) 0.13 or newer
- `systemd --user` for CPU/memory limits (recommended)
- `curl` and `tar` for install and upgrade
- Optional: `pasta`/`passt` + `nft` + `/dev/net/tun` for `--net transparent`,
  and `secret-tool` for keyring secrets

`sandboxer doctor` reports anything missing.

---

## First run

```sh
cd ~/src/my-project
sandboxer run opencode          # or: claude, agy, opencode-ei, lumen
```

Inside, the agent gets:

- your project, **read-write**, at the same absolute path;
- its own per-project profile (sessions and settings), stored under
  `~/.local/state/sandboxer`, never in your repo;
- network access to its model provider only;
- a short instructions file that explains the boundaries. When it hits one, it
  asks you for the rule it needs instead of probing.

Pass arguments to the app after `--`:

```sh
sandboxer run claude -- --model haiku
```

To see exactly what a run will allow before starting it:

```sh
sandboxer plan explain --app opencode
```

---

## Cookbook

### Everyday

#### Try an agent on a repo I don't fully trust

The agent works on a copy-on-write layer. Nothing touches your files until you
apply the changes:

```sh
sandboxer run opencode --mode overlay --overlay-persist review
sandboxer overlay diff review --app opencode
sandboxer overlay apply review --app opencode
```

`apply` refuses changes to git hooks, git config, editor settings and other
files your tools run on the host, unless you pass `--force`.

#### Run the tests with no network

```sh
sandboxer run --net none -- pytest -q
sandboxer run --net none --layer rust -- cargo test --offline
sandboxer layer list            # rust, node, python, chromium
```

Layers mount your host toolchain read-only and keep credential files such as
`~/.cargo/credentials.toml` or `~/.npmrc` hidden. `--layer node:cache` keeps a
writable package cache for the project.

#### Allow one more service or host

```sh
sandboxer run opencode --service github
sandboxer run opencode --allow api.example.com
sandboxer policy suggest --last     # the rule for what was just denied
```

#### Reach a local database or dev server

```sh
sandboxer run opencode --host-service 127.0.0.1:5432         # agent → your DB
sandboxer run --publish 127.0.0.1:8080:3000 -- npm run dev   # you → agent's server
```

`--host-service` forwards exactly that one port; the rest of your host stays
unreachable.

#### Mount a folder or keep a cache

```sh
sandboxer run opencode --bind /srv/data:ro
sandboxer run opencode --volume npm:/home/me/.cache/npm
```

#### Hide a file in the project from the agent

```sh
mkdir -p .sandboxer && echo '.env' >> .sandboxer/visibility.ignore
```

#### Run in the background

```sh
sandboxer run opencode --detach
sandboxer session list                 # active runs
sandboxer session list --all           # include finished/failed/lost history
sandboxer session attach <run-id>      # ctrl-] d detaches again
sandboxer session stop <run-id>
sandboxer session remove --finished --older-than 30d
```

### Working with agents

#### Run an agent on my local model

`opencode-local` points OpenCode at an OpenAI-compatible server on your
loopback (llama.cpp, vLLM, Ollama) and forwards only that port. It has no
internet, and its config stays in the environment, not on disk. The model is
auto-selected when the server serves exactly one; otherwise pass `--local-model`.

```sh
sandboxer run opencode-local --local-url http://127.0.0.1:11434/v1
sandboxer run opencode-local --local-model qwen3-coder --local-context 32768 --local-output 8192
```

#### Pair my shell with an agent

One tmux window: your sandboxed shell on the left, an OpenCode agent on the
right that can act only through that shell. It asks before each command.

```sh
sandboxer pair start
sandboxer pair stop <pair-id>
```

In the shell, `ctrl-] y` approves a command, `ctrl-] Y` approves the rest of
the session and `ctrl-] n` denies. `ctrl-]` alone shows all keys. Closing the
agent pane stops only the agent.

#### Let the agent edit the file I have open in vim

Open the file in vim or Neovim in the term pane and ask the agent to change
it; it edits the live buffer with `editor_edit` instead of the file on disk.
The change appears immediately, one `u` in the editor undoes it, and nothing
is saved until you `:w`. Set `SANDBOXER_EDITOR_SYNC=0` to disable the bridge.

```sh
sandboxer pair start
# term pane:  vim src/main.rs
# agent pane: Use editor_edit to change "let value = 1;" to "let value = 2;"
```

Approve the edit with `ctrl-] y` in the term pane.

#### Keep an agent running and talk to it

A detached OpenCode agent with a private, host-only API: send prompts, wait
for answers, and keep one session so follow-ups share context.

```sh
sandboxer run opencode-ei --detach --agent-api --run-id rev --json
sandboxer agent send rev "Run the tests and summarize failures" --wait --timeout 10m
sandboxer agent send rev "Now fix the first one" --wait
sandboxer agent abort rev
```

Without `--detach` you get the TUI on the same session. The agent's permission
requests come to you as approvals (`sandboxer approve rev <id> allow`); they
are advisory, while the sandbox's mounts and network policy stay enforced.

#### Hand work to role agents

Give each role (reviewer, tester) its own agent definition and model. Roles
come from a read-only folder, and the agents can't rewrite them.

```sh
sandboxer run opencode-ei --detach --agent-api --agents-dir ~/roles --run-id team
sandboxer agent send team --new --agent reviewer --model litellm/mini \
  --message-file task.md --id task-17 --output answer.md --wait
sandboxer agent wait team --message task-17     # after a restart
sandboxer agent sessions team --json            # agent, model, token usage
```

#### Give each agent its own clone

Each role gets its own writable repository, while the main repository's object
store stays read-only through `--git-alternates`:

```sh
git clone --shared --no-checkout /work/main /work/runs/review-1
sandboxer run opencode -d /work/runs/review-1 \
  --git-alternates /work/main/.git/objects --service github
git -C /work/main fetch /work/runs/review-1 result:refs/heads/result
```

The clone's refs, config and hooks are its own; the main repository is not
writable. Before fetching back, check the clone's
`.git/objects/info/alternates` still matches what you wrote—a changed file is
refused by sandboxer's allowlist on the next run and must not be fetched.

#### See what your agents said to each other

An opt-in log of prompts, answers, tool calls and permission decisions,
recorded outside the sandbox. Only secrets sandboxer knows are redacted, so
treat the log like the workspace.

```sh
sandboxer run opencode-ei --record-conversation --label task=review -- run "Review the diff"
sandboxer agent audit                                  # list recorded conversations
sandboxer agent audit --label task=review --expand     # one timeline across runs
sandboxer agent audit <run-id> --follow                # live
```

#### Give my own MCP client a sandboxed terminal

```sh
sandboxer run --mcp term
sandboxer mcp config --last --client opencode     # or: --client claude
```

The agent gets terminal, job and file tools inside the sandbox. It can read
the screen as text or as a PNG, type into TUIs such as vim, and run commands
in the background. The client itself runs outside the sandbox, so turn off its
own shell and edit tools (`pair` does that for you).

#### Connect a headless agent

```sh
claude mcp add sandboxer -- sandboxer run --mcp --headless --net none -- sh -c 'sleep 3600'
```

The sandbox lives as long as the client. For a remote client, use
`--mcp-transport http` (token-protected; tunnel it over SSH). A local process
can deny the HTTP transport by flooding it with connections, so on one machine
prefer `sandboxer mcp connect`.

### Automation

#### Drive sandboxer from a program

```toml
# run.toml
spec_version = 1
app = "opencode"
network = "none"
[lifetime]
lease = "10m"
```

```sh
sandboxer run --spec run.toml --detach --mcp --json --result-file out.json > start.json
sandboxer session events <run-id> --json --follow     # resumable, no secrets
sandboxer approve <run-id> 1 allow                    # answer an ask
sandboxer session renew <run-id>                      # extend the lease
sandboxer session stop <run-id>
```

`start.json` arrives once the run is ready, and `out.json` holds the final
outcome (exit code, reason, duration, usage). Errors use documented exit
codes; `sandboxer schema run-spec` prints the spec schema. Give other clients
scoped tokens with `sandboxer mcp token add --scope observer|driver`.

#### Drive sandboxer from Rust

The `sandboxer-client` crate wraps the same contract (`1.12.0`) with typed run
specs, sync and `tokio` drivers, the agent API and conversation readers. It is
a git dependency of the private source repository, at tag `v0.7.1-dev.1`.

```rust
let client = sandboxer_client::Sandboxer::new("sandboxer");
let run = client.start(&spec)?;                   // a RunSpec with agent_api = true
let answer = run.agent()?.send("Run the tests").id("t1").wait(timeout)?;
println!("{:?} {:?}", answer.reason, answer.usage);
```

### Review and safety

#### See what a run did

```sh
sandboxer report --last
sandboxer report --last --format html --output report.html
sandboxer session replay --last          # the terminal, via asciinema
```

Reports cover network decisions, file changes and limits, never request
bodies, credentials or file contents.

#### Undo hook or config changes an agent made

```sh
sandboxer session revert-exec <run-id> --dry-run
sandboxer session revert-exec <run-id> --yes
```

#### Let an agent clone from GitHub but never push

```sh
sandboxer run opencode --service github-read
```

#### Cap how much a run can upload

```sh
sandboxer run opencode --egress-budget 200MB
```

#### Trust a project's sandboxer config once

```sh
sandboxer trust          # any later edit drops trust until you review it
```

#### Add rules for some projects only

```sh
mkdir -p ~/.config/sandboxer/overrides.d
cat > ~/.config/sandboxer/overrides.d/lab.toml <<'TOML'
schema = 1
name = "lab"

[when]
apps = ["opencode*"]
workspaces = ["/home/me/lab/**"]

[add]
network.allow = ["lab.internal:8443"]
TOML
sandboxer config explain --app opencode
```

#### Browse everything interactively

```sh
sandboxer dash      # sessions, apps, network, profiles, snapshots, audit
sandboxer wizard    # create apps, services, mounts and network rules
```

Every command has more examples in `sandboxer <command> --help`.

---

## Agents and credentials

| App | Network | Credentials |
|---|---|---|
| `opencode` | E-Infra, OpenCode, major LLM APIs | Copied into the sandbox profile |
| `opencode-ei` | E-Infra | **Brokered**: the host proxy injects the key |
| `opencode-go` | OpenCode Go | Copied into the sandbox profile |
| `lumen` | E-Infra, Alexandria MCP | **Brokered** |
| `claude` | Anthropic | Your Claude login is copied into the profile |
| `agy` | Antigravity | Your Google login is copied into the profile |

When credentials are brokered, the agent never sees the key. Copied credentials
are readable by the agent but can only reach the allowed hosts. Add
`--egress standard` to also redact them from outbound traffic.

For API keys, pass them at run time instead of writing them to config:

```sh
sandboxer run agy --env-from GEMINI_API_KEY
```

`lumen` reads its Alexandria token from `~/.config/sandboxer/secrets/alexandria`.
An interactive run prompts for it, hidden, when the file is empty.

---

## Network modes

| Mode | What gets through |
|---|---|
| `--net proxy` *(default)* | Only the selected services and hosts |
| `--net none` | Nothing |
| `--net internet` | Any public HTTP(S) host; your LAN and host stay blocked |
| `--net transparent` | Raw public TCP/UDP/DNS/ICMP, for tools that ignore proxies; LAN and host blocked |
| `--net host` | Everything. Only use it when you mean it |

---

## What's new in v0.7.0

- **Agents you can talk to:** `--agent-api` keeps an OpenCode agent running;
  `agent send/wait` delegates prompts to role agents with a chosen model and
  reports token usage.
- **A record of what agents said:** `--record-conversation` and
  `agent audit`, across runs and by label.
- **Working next to an agent:** it edits the file open in your vim buffer as
  one undo step, and sees what each terminal is doing.
- **For programs:** the `sandboxer-client` Rust crate, secrets that never
  touch disk, protected paths, `session list`/`remove` that keep up with many
  runs, and contract `1.11.0`.
- **Safer at the edges:** more host-executed files are watched (git hook
  indirection, agent configs), `--egress` enforces the network policy, and
  host-side writes refuse symlinks. Three audits and a cross-feature sweep
  went into this release.

Full notes: the [v0.7.0 release](https://github.com/PolasekT/sandboxer-releases/releases/tag/v0.7.0).

---

## Upgrade

```sh
sandboxer upgrade --check
sandboxer upgrade                     # follows the stream you installed from
sandboxer upgrade --version v0.7.0    # go to a specific version
sandboxer upgrade --stream dev        # switch to development prereleases
sandboxer upgrade --rollback          # back to the previous binary and its config
```

Upgrades verify checksums (and the signature, if a signing key is configured),
swap the binary atomically, and keep the previous binary for rollback.
Rollback saves your current config first and lists what it would delete; add
`--yes` in scripts.

### Verify a release by hand

```sh
tag=v0.7.0
base="https://github.com/PolasekT/sandboxer-releases/releases/download/$tag"
curl -fsSLO "$base/SHA256SUMS"
curl -fsSLO "$base/SHA256SUMS.sig"
curl -fsSLO https://raw.githubusercontent.com/PolasekT/sandboxer-releases/master/release_allowed_signers

ssh-keygen -Y verify -f release_allowed_signers -I sandboxer-release \
  -n sandboxer -s SHA256SUMS.sig < SHA256SUMS
```

Each release ships static musl tarballs for x86_64 and aarch64, `SHA256SUMS`,
`SHA256SUMS.sig` (stable releases) and `install.sh`.

---

## Security

sandboxer protects against **buggy, over-eager or prompt-injected agents**. It
is not a VM, because the sandbox shares your kernel. For hostile code, use a
VM.

Keep in mind:

- In the default read-write mode the agent can edit any project file, including
  files your tools later run on the host (git hooks, editor tasks, agent
  configs). sandboxer warns about those changes after the run;
  `--exec-surfaces ro` blocks them, and overlay mode keeps every change until
  you apply it.
- Agent permission approvals over the agent API are advisory; the sandbox's
  mounts and network policy are the enforced limits.
- `--net host`, host services, extra mounts and GPU access each open a hole on
  purpose.
- Without `systemd --user`, CPU and memory limits are not enforced. Add
  `--require-limits` to refuse to start in that case.
- `--transparent-intercept mitm-all` is experimental.

To report a vulnerability, see [SECURITY.md](SECURITY.md). Please don't file
details in public issues.

## License

Apache-2.0 or MIT, at your option.
