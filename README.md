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

**Current stable release:** `v0.6.0`. It adds a shared terminal and MCP
control plane, `sandboxer pair`, offline toolchain layers, secret-file
reporting, and orchestration contract `1.3.0`
([what's new](#whats-new-in-v060)).

**Development prerelease:** `v0.7.0-dev.10` is the stable candidate for
`v0.7.0`. It closes the V6 boundary, host-state, control-plane, and network
sweep: project-local state cannot be redirected mid-run, `--egress` applies the
full network policy before egress classes, git indirection and agent configs
are tracked as host-executed surfaces, `systemd-run` paths do not expand
variables, provider credentials are TLS-only on configured ports, hostnames
are canonicalized before matching, host output writes are symlink-safe, and
the terminal filter handles UTF-8 and C1 controls. It also fixes rollback, repeat
upgrades, runtime cleanup, unreadable runs, preview-only patches, plain-HTTP
headers, and egress forwarding, and adds contract `1.11.0`. The accepted N-08
MCP HTTP local-flood admission limitation is documented; the stdio transport
through `sandboxer mcp connect` or the run's Unix socket is the robust local
choice. Install it with the dev stream or an explicit version.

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
  SANDBOXER_VERSION=v0.6.0 bash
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

Start a detached OpenCode agent that exposes a narrow, host-only API on a 0600
socket. Send prompts from the CLI or code, wait for the answer, read messages,
and keep one session so follow-ups share context. Prompt text and responses
never enter events or activity.

```sh
sandboxer run opencode-ei --detach --agent-api --agent reviewer --model litellm/mini --json
sandboxer agent send <run-id> "Run the tests and summarize failures" --wait --timeout 10m --id review-1
sandboxer agent wait <run-id> --message msg_review-1 --json
sandboxer agent send <run-id> --message-file prompt.md --wait --output answer.md
sandboxer agent messages <run-id> --json
sandboxer agent sessions <run-id> --json      # includes agent, model, parent, usage, cost
sandboxer agent abort <run-id>
```

Add `--agent-api` without `--detach` to start the TUI attached to the same
session. The socket path, session id and a send example are printed on stderr.
Workspace and profile OpenCode agent/config paths are protected read-only by
default (`--writable-agent-config` opts out); `--agents-dir` supplies read-only
role definitions. Permission prompts appear as `agent.permission` /
`approval.pending` events and answer with `sandboxer approve <run-id> <id>
allow|deny` or the attach hotkeys; they are advisory (the agent can read its
loopback password and answer its own requests), while mounts, network policy
and the MCP ask gate remain enforced.

#### See what your agents said to each other

Turn on the opt-in conversation log for a run (or label a set of runs) and read
the ordered prompts, assistant text, tool calls/results, permissions and errors
with a read-only audit command. The log is 0600 and never visible in the
sandbox; only known sandboxer secrets are redacted, so treat it like the
workspace.

```sh
sandboxer run opencode --record-conversation --label task=review -- run "Review the diff"
sandboxer agent audit                                  # list recorded conversations
sandboxer agent audit --label task=review --expand     # one timeline, full tool calls/results
sandboxer agent audit <run-id> --grep error --json     # search, versioned JSON schema
sandboxer agent audit <run-id> --follow                # live tail until the run stops
```

One-shot OpenCode runs keep the same stdout, exit code and outcome; logs live in
the run directory (`conversation.jsonl`), are capped at 256 MiB by default
(configurable with `[agent] conversation_cap`), and are removed only with the
run directory.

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
`--mcp-transport http` (token-protected; tunnel it over SSH).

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

The `sandboxer-client` crate (distributed from the private source repository at
tag `v0.7.0-dev.10`) wraps contract `1.11.0` with typed run specs, synchronous
and `tokio` drivers, the versioned agent API, typed run status, and read-only
conversation/audit readers. Start a detached MCP run and read its final
outcome:

```rust
use sandboxer_client::{NetworkMode, RunSpec, Sandboxer};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = Sandboxer::new("sandboxer");
    let mut spec = RunSpec::new("opencode-ei");
    spec.workspace = Some("/home/me/src/project".into());
    spec.network = Some(NetworkMode::None);

    let run = client.start(&spec)?;
    println!("started {}", run.id());
    run.stop()?;
    println!("{:?}", run.outcome()?);
    Ok(())
}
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

## What's new in v0.6.0

- **Agents in a shared terminal:** `sandboxer pair start`, and terminal, job
  and file tools over MCP for OpenCode, Claude Code or your own client.
- **Driving sandboxer from a program:** JSON starts, run specs, scoped tokens,
  leases, an event stream, external approvals and a final outcome record.
- **Offline toolchains:** `--layer rust|node|python|chromium` without exposing
  your home directory; secret-looking project files are reported.

Full notes: the [v0.6.0 release](https://github.com/PolasekT/sandboxer-releases/releases/tag/v0.6.0).

---

## Upgrade

```sh
sandboxer upgrade --check
sandboxer upgrade                     # follows the stream you installed from
sandboxer upgrade --version v0.6.0    # go to a specific version
sandboxer upgrade --stream dev        # switch to development prereleases
sandboxer upgrade --rollback          # back to the previous binary and config
```

Upgrades verify checksums (and the signature, if a signing key is configured),
swap the binary atomically, and keep the previous binary for rollback.

### Verify a release by hand

```sh
tag=v0.6.0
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
  files your tools later run on the host (git hooks, editor tasks). Use overlay
  mode for untrusted repos.
- `--net host`, host services, extra mounts and GPU access each open a hole on
  purpose.
- Without `systemd --user`, CPU and memory limits are not enforced. Add
  `--require-limits` to refuse to start in that case.
- `--transparent-intercept mitm-all` is experimental.

To report a vulnerability, see [SECURITY.md](SECURITY.md). Please don't file
details in public issues.

## License

Apache-2.0 or MIT, at your option.
