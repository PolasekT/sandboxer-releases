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

**Current stable release:** `v0.5.0`. It adds exec-surface tripwires and
revert, pinned project trust, secret scanning, egress budgets, read-only
GitHub, exec audit, and the earlier secret-aware egress broker
([what's new](#whats-new-in-v050)).

**Development prerelease:** `v0.6.0-dev.14` is the follow-up to
`v0.6.0-dev.13`. It adds offline toolchain layers for Rust, Node, and Python
(`--layer rust|node|python`, with `:cache` volumes), schema-2 `host-ro` layer
paths with credential masks, secret-file reporting with an allowlist, and
`upgrade --rollback`, with contract `1.3.0` (`secret_files`, `layer list
--json`). Built-in layers now load from the binary instead of generated user
copies, and migrations avoid keys older binaries reject. It also carries all
dev.13 headless orchestration features: the supervisor event stream, external
approvals, live/final usage, run outcomes with `--result-file`, split exec
streams, `overlay diff --json`, `GET /health`, the published tool contract,
bundled builds, egress under the supervisor, `patch --last`, explicit
`sandboxer pair start`, and `sandboxer pair`. Install it only with the dev
stream or an explicit version.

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
  SANDBOXER_VERSION=v0.5.0 bash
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

## Recipes

### Try an agent on a repo I don't fully trust

The agent works on a copy-on-write layer, and nothing touches your files until
you apply the changes:

```sh
sandboxer run opencode --mode overlay --overlay-persist review
sandboxer overlay diff review --app opencode
sandboxer overlay diff review --app opencode --json   # per-change data
sandboxer overlay apply review --app opencode
```

`apply` refuses changes to git hooks, git config, editor settings and similar
host-executed files unless you pass `--force`.

### Run a command with no network

```sh
sandboxer run --net none -- pytest -q
```

### Run tests offline with my Rust, Node or Python toolchain *(v0.6.0)*

```sh
sandboxer layer list
sandboxer run --net none --layer rust -- cargo test --offline
sandboxer run --net none --layer node -- npm ci --offline
sandboxer run --net none --layer python -- uv run --offline python main.py
```

Layers expose read-only host toolchains and keep credential files such as
`~/.cargo/credentials.toml`, `~/.npmrc`, and `~/.pypirc` masked. Add `:cache`
(for example `--layer rust:cache`) to persist a writable package cache for the
project.

### Allow one more service or host

```sh
sandboxer run opencode --service github
sandboxer run opencode --allow api.example.com
sandboxer service list
```

After a run with denied requests, `sandboxer policy suggest --last` prints the
rule to add.

### Reach a local database or dev server

```sh
sandboxer run opencode --host-service 127.0.0.1:5432         # agent → your DB
sandboxer run --publish 127.0.0.1:8080:3000 -- npm run dev   # you → agent's server
```

### Mount a folder or keep a cache

```sh
sandboxer run opencode --bind /srv/data:ro
sandboxer run opencode --volume npm:/home/me/.cache/npm
```

### Hide a file in the project from the agent

```sh
mkdir -p .sandboxer && echo '.env' >> .sandboxer/visibility.ignore
```

### Run in the background

```sh
sandboxer run opencode --detach
sandboxer session list
sandboxer session attach <run-id>
sandboxer session stop <run-id>
```

### Share one terminal with an agent *(v0.6.0)*

Start `term` with MCP. You get an interactive bash; the agent's commands are
typed into that same prompt, so you can watch and interrupt real work:

```sh
sandboxer run --mcp term
# in a second terminal, print a client snippet for the running session
sandboxer mcp config --last --client opencode
```

The run is supervised: `ctrl-] d` detaches and leaves the shell running
(`sandboxer session attach <id>` re-attaches, `sandboxer session stop <id>`
ends it). `term` asks before every agent command: `ctrl-] y` approves once,
`ctrl-] Y` approves the rest of the session, and `ctrl-] n` denies. Press
`ctrl-]` alone for the key menu. `ctrl-] p` pauses or resumes, `ctrl-] a`
toggles ask mode, `ctrl-] s` toggles the status line, `ctrl-] l` lists recent
agent actions, and `ctrl-] ctrl-]` sends a literal `ctrl-]`. `--prefix-key`
changes the prefix.
The MCP client itself is not sandboxed yet (pairing arrives in P8): use a
disposable directory and disable the client's own bash/edit/write tools.
For PNG views in OpenCode, the generated snippet uses native tools
(`"codemode": false`). Code Mode also delivers the image as a file part, but
returns `null` to the script and hides native tools from `tools.search`; native
calls are the predictable path for discovery and shared-terminal behavior.

### Drive sandboxer from a program *(v0.6.0)*

Start a detached MCP run and get one JSON object only when it is ready. Use
the owner control socket to give an agent a scoped token; observers can read
screens and files but cannot run commands, write files or cancel jobs. Events
and external approvals require `--detach` (foreground runs have no
`events.jsonl`).

```toml
# run.toml
spec_version = 1
app = "opencode"
network = "none"
[lifetime]
lease = "10m"
```

```sh
sandboxer run --spec run.toml --detach --mcp --json > start.json
sandboxer mcp token add --run <run-id> --scope observer --name audit \
  --out audit.token
sandboxer session renew <run-id>
sandboxer session stop <run-id>
```

`contract_version` is `1.3.0`; scripts should use the documented error object
and exit-code table (0 ok, 2 usage, 3 config, 5 policy, 7 not found,
8 conflict, 9 timeout). `--stop-with-pid` is repeatable (up to 64 pids; the
run stops when any exits), and run specs can use `lifetime.stop_with_pids`.
The initial token is in `runs/<run-id>/mcp-token` (0600) or
`--mcp-token-out-fd` so it never touches disk. `GET /health` on the HTTP
listener needs no token and returns only `ok` and `contract_version`; bundled
builds report `bundled` and refuse `upgrade` with a pointer to the host
program. A minimal three-line orchestrator loop can start a detached JSON run,
read events, approve an ask, and inspect the outcome:

```sh
sandboxer run --spec run.toml --detach --mcp --json > start.json
sandboxer session events <run-id> --json --follow
sandboxer approve <run-id> 1 allow
```

Add `--result-file out.json` when starting to receive the final
`payload_exit_code`, `signal`, `reason`, `duration_ms`, and usage object.

### Follow a detached run and answer approvals *(v0.6.0)*

Read resumable, value-free events from a `--detach` run, answer an ask
approval over the owner control socket, and inspect live or final usage:

```sh
sandboxer session events <run-id> --json --follow &
sandboxer approve <run-id> 7 allow
sandboxer session usage <run-id> --json
```

The first approval answer wins; `approval.resolved` reports
`by: "human" | "approver" | "timeout"`, and a timeout denies with
`denied_by_user`. No MCP tool can approve, and observer tokens cannot resolve
approvals.

### Get a run result and split streams *(v0.6.0)*

Write the final structured outcome to a 0600 file, and ask the MCP `run` tool
for separate stdout/stderr buffers when you need to read them independently:

```sh
sandboxer run --detach --mcp --json --run-id build-42 \
  --result-file build-42-result.json -- ...
```

The outcome includes `payload_exit_code`, `signal`, `reason`, `duration_ms`
and usage; `job_read` accepts `stream: "stdout"` or `"stderr"` for jobs
started with `streams: "separate"`.

### Pair a terminal with an agent *(v0.6.0)*

Open one tmux window with a shared shell and an MCP-only OpenCode agent. The
agent's native shell/edit/file tools and Code Mode are disabled; it works
through the sandboxer terminal tools, and ask mode lets you approve commands.
Panes start directly with the attach command as their argv, so nothing is
typed into a shell or host shell history.

```sh
sandboxer pair start
# or inspect without starting:
sandboxer pair start --dry-run
sandboxer pair list
sandboxer pair stop <pair-id>
```

Layouts live in `~/.config/sandboxer/layouts/*.toml`; the built-in `pair`
layout is `term` on the left and `opencode-ei` on the right. Agent file tools
are opt-in with `tools = "all"`. `--confinement increased` refuses pairing.
Closing only the agent pane stops the agent and removes its runtime token; the
human terminal keeps running. The agent gets a separate driver token and one
loopback host service for the MCP port; MCP auth failures are logged without
the token. Bare `sandboxer pair` prints help and starts nothing.

### See a terminal the way a vision model does *(v0.6.0)*

Ask for a PNG when color, charts or layout carry the meaning that text loses:

```json
{"terminal":"main","format":"png"}
```

`terminal_view` returns the image plus a text header. Images are 8×16 px per
cell and capped by `[mcp] max_image_bytes` (1 MB default). In OpenCode, the
generated MCP snippet sets `"codemode": false` so sandboxer tools are native.
Code Mode also attaches the image, but returns `null` to the script and does
not list native tools in `tools.search`; native is the predictable path:

```sh
sandboxer run --mcp term
sandboxer mcp config --last --client opencode
```

### Edit files inside the sandbox view *(v0.6.0)*

`file_read`, `file_write`, `file_edit`, `file_find` and `file_search` run in
the session host, so visibility masks and read-only mounts apply exactly as
they do for a sandboxed `cat`. Writes use a temp file and rename, and edits
fail whole if the old text is missing or ambiguous:

```json
{"path":"src/main.rs","edits":[{"old":"old_name","new":"new_name"}]}
```

`file_write` and `file_edit` can be paused or approved like other agent
actions. Prefer these tools to heredocs or host-side editors.

### Replay a captured terminal *(v0.6.0)*

Recordings are retained with the run and export to asciicast:

```sh
sandboxer run --detach --mcp term
# work, then stop the run and export its main terminal
sandboxer session stop <run-id>
sandboxer session replay --last --export joint.cast
asciinema play joint.cast
```

`session replay` with no id (or `--last`) picks the newest run that has a
recording and prints which one.

The export is mode 0600 and contains everything the terminal showed, including
secrets. `--speed` and `--idle-limit` adjust playback.

### Drive the sandbox from an MCP client *(v0.6.0)*

Start a private MCP run and print the Claude Code snippet. Stdio keeps the
socket `0600` under `$XDG_RUNTIME_DIR/sandboxer`:

```sh
sandboxer run --mcp --headless --net none -- sh -c 'sleep 3600'
sandboxer mcp config --last --client claude
```

Or use the opt-in streamable HTTP transport. The token is printed once and
stored only in the run's `mcp-http.json` (0600); use an SSH tunnel for remote
access and never commit the snippet:

```sh
sandboxer run --detach --mcp --mcp-transport http --net none -- sh -c 'sleep 3600'
sandboxer mcp config --last --client claude
```

Terminal-target runs are serialized per terminal, so parallel agent calls each
get their own output and exit code; a marker mismatch returns `[desync]`
instead of another command's output, and `job_read` can page a terminal
command's own range. The MCP instructions also summarize targets, limits and
tool choice, so `sandbox_guide` is optional.

This prerelease exposes `run` (exec, `tty=true`, and the shared terminal
target), `job_read`, `job_wait`, `job_kill`, `job_list`, `terminal_list`,
`terminal_open`, `terminal_view`, `terminal_send`, `terminal_wait`,
`terminal_history`, `terminal_resize`, `terminal_close`, `file_read`,
`file_write`, `file_edit`, `file_find`, `file_search`, `sandbox_info` and
`sandbox_guide`. The same key/line/paste input drives menus, vim and nested
tmux, and `terminal_view` works on the main terminal of any app; `format=png`
adds a vision image, and `format=styled` shows selections that plain text
loses. Prompt waits and terminal-target `run` are available.

### See what a run did

```sh
sandboxer report --last
sandboxer report --last --format html --output report.html
```

Reports cover network decisions, file changes and limits. They never include
request bodies, credentials or file contents.

### Undo hook or config changes an agent made *(v0.5.0)*

After a read-write run, sandboxer lists changed files and flags edits to files
that host tools run automatically (git hooks and config, `.envrc`, editor
tasks). It reports them; it does not stop them unless you use `--exec-surfaces ro`.

```sh
sandboxer session revert-exec <run-id> --dry-run
sandboxer session revert-exec <run-id> --yes
```

### Let an agent clone from GitHub but never push *(v0.5.0)*

Clone and fetch work; pushes and API writes are refused. The GitHub traffic is
decrypted on the host with a per-run certificate.

```sh
sandboxer run opencode --service github-read
```

### Cap how much a run can upload *(v0.5.0)*

Once the budget is used up, later requests are refused. Downloads do not count.

```sh
sandboxer run opencode --egress-budget 200MB
```

### Trust a project's sandboxer config once *(v0.5.0)*

Pins the project's `.sandboxer/` config by hash; any later edit drops trust
until you review and trust it again.

```sh
sandboxer trust
sandboxer trust --list
```

### Add rules for some projects only

```sh
mkdir -p ~/.config/sandboxer/overrides.d
cat > ~/.config/sandboxer/overrides.d/lab.toml <<'EOF'
schema = 1
name = "lab"

[when]
apps = ["opencode*"]
workspaces = ["/home/me/lab/**"]

[add]
network.allow = ["lab.internal:8443"]
EOF
sandboxer config explain --app opencode
```

### Browse everything interactively

```sh
sandboxer dash      # sessions, apps, network, profiles, snapshots, audit
sandboxer wizard    # create apps, services, mounts and network rules
```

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

**Give agents a sandboxed terminal.** `sandboxer run --mcp term` opens a shared
shell that you and an MCP agent drive together; native OpenCode/Claude clients,
headless agents, and TUIs all work through the same control plane:

```sh
sandboxer run --mcp term
sandboxer mcp connect --last --workspace .
sandboxer pair start
```

The MCP surface includes exec and terminal targets, `job_*` paging and
cancellation, terminal views (text, styled, and PNG for vision models),
`terminal_send` key/paste/mouse input, `terminal_history`, `file_read`/
`file_write`/`file_edit`/`file_find`/`file_search`, and `sandbox_info`/
`sandbox_guide`. Streamable HTTP is opt-in; `mcp config` prints ready client
snippets. `pair start` opens a tmux window with a shared `term` and an
MCP-only agent, uses a separate driver token, and stops both sides cleanly.

**Drive sandboxer from a program.** Contract `1.3.0` adds JSON starts
(`run --detach --mcp --json`), run specs, stable run IDs and idempotency keys,
labels, scoped driver/observer tokens, lifetime controls, a value-free event
stream (`session events`), external approvals (`sandboxer approve`), usage and
outcomes (`session usage`, `session show`, `--result-file`), split streams,
`GET /health`, `overlay diff --json`, `--state-dir`, and non-interactive exit
codes. Bundled builds report `bundled` and refuse `upgrade`.

**Toolchain layers and secret-aware workspace handling.** Built-in layers
(`rust`, `node`, `python`, `chromium`) load from the binary and add offline
toolchains without exposing `$HOME`; schema-2 layers support read-only host
paths, credential masks, per-run overlays, and opt-in `:cache` volumes:

```sh
sandboxer run --net none --layer rust -- cargo test --offline
```

Secret-looking workspace files are reported with actions (`warned`, `masked`,
`allowed`) in the record, report, JSON start, and events, with an allowlist
and a CLI override; known provider/file secrets and the pair token are
redacted from activity and reports.

**Release and platform work.** Push CI runs non-instrumented tests on every
branch, coverage is a separate master-only workflow, and the release workflow
builds both x86_64 and aarch64 musl binaries natively (the stable aarch64
smoke runs `version --json` and `config validate`). `upgrade --rollback`
restores the previous binary and matching config backup. Shell completions and
hierarchical man pages cover the MCP and pair subcommands. `/proc` metadata,
exec-surface tripwires, Landlock scoping, egress budgets, and the secret-aware
egress broker from v0.5.0 remain.

**Limits.** Foreground runs have no event stream; terminal markers are an
accident guard, not a security boundary; the human and agent share one PTY
size and history; same-UID processes can reach owner sockets; package caches
exposed by toolchain layers can contain private packages; `sandboxer cp` and
a Go layer are not built; push CI is about 7 minutes; the GitHub ARM runner has
no bwrap/userns for the sandbox smoke.

Full notes for every release are on the
[Releases page](https://github.com/PolasekT/sandboxer-releases/releases).
---

## Upgrade

```sh
sandboxer upgrade --check
sandboxer upgrade                     # follows the stream you installed from
sandboxer upgrade --version v0.5.0    # go to a specific version
sandboxer upgrade --stream dev        # switch to development prereleases
```

Upgrades verify checksums (and the signature, if a signing key is configured),
swap the binary atomically, and keep the previous binary for rollback.

### Verify a release by hand

```sh
tag=v0.5.0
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
