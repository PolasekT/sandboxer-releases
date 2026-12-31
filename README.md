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

**Current stable release:** `v0.8.0`, the agent platform. Agents can
safely start helper agents, runs can bring their own containers, Claude Code
joins OpenCode as a first-class agent, and you can review what every agent
did and what went to the model ([what's new](#whats-new-in-v080)).
`v0.7.1` added per-run rules readable from inside and one cheap git clone
per agent.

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
  SANDBOXER_VERSION=v0.8.0 bash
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

A folder full of secret-looking files becomes one empty, private scratch
folder for the run:

```sh
sandboxer run opencode --secret-scan-mask-dir 'fixtures/**'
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

Claude Code works the same way (`sandboxer run claude --detach --agent-api
--model anthropic/haiku`), with one long-lived session per run. Without
`--detach`, OpenCode gives you its TUI on the same session. The agent's permission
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

A `git clone --shared` costs almost nothing and has its own branches, config
and hooks. `--git-alternates` mounts the main repository's history read-only,
so the agent can't touch the main repository.

```sh
git clone --shared /work/main /work/runs/review-1
sandboxer run opencode -d /work/runs/review-1 --git-alternates /work/main/.git/objects
git -C /work/main fetch /work/runs/review-1 result:refs/heads/review-1
```

Any other alternates entry in the clone stops the run. Fetch only; don't run
the clone's hooks.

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

#### Give an agent a database it can't break out of

Define a digest-pinned, resource-limited rootless Podman container in your user
config and relay only its port:

```toml
[operator_services.db]
image = "docker.io/library/postgres@sha256:<64 lowercase hex>"
memory = "512M"
cpus = 1.0
pids = 128
[operator_services.db.ports]
db = 5432
[operator_services.db.ready]
tcp = 5432
```

```sh
sandboxer service show db
sandboxer run --net none --with-service db --agent-api opencode-ei
```

The container has no host LAN, internet or host-loopback egress by default, no
host bind mounts, and stops with the run. For a spawn parent, allow it in the
catalogue (`[services] allowed = ["db"]`), start it from inside the parent with
`sandboxer child service start db`, and list `with_services = ["db"]` in the
child role.

#### Launch an orchestrator the agent can't reconfigure

Register the orchestrator's launch options as a pinned catalogue entry instead
of keeping them in a workspace file the agent can edit. The entry is SHA-pinned,
pinned to one canonical workspace, and protects the launcher, scripts and role
files read-only even in a writable run; a foreground entry attaches to your
terminal and leaving it ends the run.

```toml
# orchestrator.toml (registered once)
spec_version = 1
app = "opencode-ei"
agent_api = true
mode = "rw"
network = "none"
profile = "fresh"
spawn = "prism"
```

```sh
# ~/.config/sandboxer/spawn/prism.toml may also set catalogue-wide
# exec_surfaces_ro = ["manage.py", "scripts/**", "roles/**"]
sandboxer spawn catalogue add prism orchestrator ~/orchestrator.toml \
  --kind entry --workspace /work/prism --exec-surfaces-ro launcher.py
sandboxer run --entry prism/orchestrator -d /work/prism --message-file kickoff.md
```

Inside the parent, give a child its own clone as its working directory; the
clone copies of protected paths stay writable, while the parent's launcher and
`scripts/**` stay read-only:

```sh
sandboxer child spawn worker --workdir tmp/clones/worker-1 \
  --writable-only tmp/clones/worker-1 \
  --git-alternates /work/prism/.git/objects
```

`sandboxer spawn catalogue diff prism` shows source changes before you
re-register. A moved project or changed source is refused until re-added.

#### Let an agent start its own helpers

Give a detached parent run a spawn catalogue so its sandboxed agent can start
narrower child runs through its supervisor. Requests are untrusted and may only
narrow; the child is checked against both the role and the parent. Children
stop with the parent and carry `parent=<run>` labels.

```sh
sandboxer spawn catalogue add team worker ~/worker.toml
sandboxer run --detach --spawn team --agent-api opencode-ei
# inside the parent sandbox:
sandboxer child spawn worker --protect secrets --max-duration 10m --json
sandboxer child send <child> "Review the diff" --wait --timeout 10m
sandboxer child usage <child> --json
sandboxer child stop <child>
```

Give each role its own profile in the spec (`profile = "fresh"` or a
dedicated one), so it doesn't collide with the parent's profile. Roles may
use a different agent than the parent: an OpenCode orchestrator can run
Claude Code helpers, and the reverse. A role with `agent_permissions =
"allow"` runs unattended: sandboxer answers the agent's own permission
prompts and records each one. `child usage` is live while a child
runs, and `max_tokens` counts each prompt as it completes.

Catalogues live only in operator config (`~/.config/sandboxer/spawn/`) with
pinned role copies; a changed source or tampered copy is refused until
re-added. Budgets (`max_children`, `max_concurrent`, `max_wall`,
`max_tokens`, `spawn_rate`) and per-role `approve = true` are in the catalogue.
Every request is in `runs/<parent>/spawn.jsonl` and value-free `spawn.*`
events; children cannot spawn further children.

#### Review what a team of agents did

Get a one-line-per-run digest, inspect one run with its executed commands,
file changes and network denials, share a safe HTML report, or stream a live
run as JSON Lines. Claude Code runs are recorded through its hooks and
transcript, marked as agent-reported.

```sh
sandboxer run claude --record-conversation --label task=review
sandboxer agent audit --summary --label task=review --json
sandboxer agent audit <run-id> --with exec,fs,net
sandboxer agent audit <run-id> --html report.html
sandboxer agent audit --label task=review --follow --wait --keep   # next runs too
sandboxer agent audit <run-id> --format brief
```

Known-secret highlights show the pattern name only, never the value. The HTML
view is self-contained, escaped and read-only, and `--follow --json` emits the
versioned `agent-audit-stream.v1` stream with `--since` resume.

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
locked = ["network"]        # no flag can change it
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
codes; `sandboxer schema run-spec` prints the spec schema, and
`plan explain --spec run.toml --json` shows where each value came from. Give
other clients scoped tokens with `sandboxer mcp token add --scope
observer|driver`. Inside the run, `/run/sandboxer/policy.json` tells the
agent its own network rules, protections and limits.

#### Drive sandboxer from Rust

The `sandboxer-client` crate wraps the same contract (`1.20.0`) with typed run
specs, sync and `tokio` drivers, the agent API and conversation readers. It is
a git dependency of the private source repository, at tag `v0.8.0`.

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

#### Check what your agent actually sent to the model

`--record-model-traffic` makes the host proxy log model provider calls it
terminates (injected providers today; other providers only in the experimental
`--transparent-intercept mitm-all` mode) to `runs/<id>/model-traffic.jsonl`,
with credentials and known secrets redacted. Review it against the agent's own
conversation log:

```sh
sandboxer run opencode-ei --record-conversation --record-model-traffic -- run "Review the diff"
sandboxer agent audit <run> --with proxy --summary
sandboxer agent audit <run> --with proxy --html report.html
```

Recording isn't available with `--egress` yet. `usage_mismatch` highlights when proxy and agent-reported token totals differ
beyond the documented tolerance; `unrecorded_turn` when one side saw a turn
the other did not.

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

## What's new in v0.8.0-dev.4 (development prerelease)

Not yet stable; install with `SANDBOXER_STREAM=dev`. This is the updated
stable candidate for `v0.8.0`, following the P4–P6.1 audits and verifier
rounds.

- **Claude orchestrators with OpenCode helpers:** a Claude orchestrator using
  an extended `claude` app can spawn an `opencode-ei` role; inherited
  built-in app trust covers unchanged command and host-profile paths.
- **Unattended roles:** `agent_permissions = "allow"` auto-answers OpenCode
  and Claude permission prompts and records accepted/failed outcomes
  truthfully; the default `ask` still waits for approval.
- **Agent skill in the binary:** `sandboxer skill show|install` installs the
  matching skill for Claude Code or OpenCode, `upgrade` refreshes unmodified
  copies, and `doctor` warns about stale ones.
- **Hardened planning and fixes:** in-workspace app and agent-definition
  reads are pinned against symlink swaps and FIFO hangs; `proxy explain`
  works without DNS; brief audit lines carry short run labels; refusals
  inside a sandbox return usage; and `config diff` and scratch-config secret
  paths are fixed.
- **Contract `1.20.0`:** adds `agent_permissions`, `auto_allow` and
  `auto_allow_failed` event/conversation decisions, and features
  `agent-permissions` and `skill-install`. A config generated into a
  non-default directory points its `file:` secret references there.
- **Accepted limits remain:** approvals are advisory; `~/.claude.json` stays
  writable in a shared Claude profile; agent-reported records can be stopped
  by a hostile agent.

Full notes: the [v0.8.0-dev.4 release](https://github.com/PolasekT/sandboxer-releases/releases/tag/v0.8.0-dev.4).

---

## What's new in v0.8.0

- **Agents that start agents:** `--spawn` lets a sandboxed orchestrator
  start helpers from a catalogue only you can change. Each child is narrower
  than its role and its parent, stops with the parent, and shares the
  tree's budgets. OpenCode and Claude Code can be mixed.
- **Orchestrators the agent can't reconfigure:** `run --entry` launches a
  pinned entry. `exec_surfaces_ro` keeps launcher and role files read-only
  for the whole tree, and each child can work in its own clone.
- **Containers for a run:** digest-pinned rootless Podman services with no
  network by default, removed when the run ends.
- **Review:** `agent audit` gives summaries, one timeline with commands,
  files and network, highlights, HTML reports and a live JSON stream.
- **Claude Code:** conversation recording and the same `--agent-api` as
  OpenCode.
- **What went to the model:** `--record-model-traffic` records provider
  calls first-hand at the proxy, and the audit flags differences from what
  the agent reported.
- **Local MCP over a Unix socket** that only your user can connect to.

Full notes: the [v0.8.0 release](https://github.com/PolasekT/sandboxer-releases/releases/tag/v0.8.0).

---

## Upgrade

```sh
sandboxer upgrade --check
sandboxer upgrade                     # follows the stream you installed from
sandboxer upgrade --version v0.8.0    # go to a specific version
sandboxer upgrade --stream dev        # switch to development prereleases
sandboxer upgrade --rollback          # back to the previous binary and its config
```

Upgrades verify checksums (and the signature, if a signing key is configured),
swap the binary atomically, and keep the previous binary for rollback.
Rollback saves your current config first and lists what it would delete; add
`--yes` in scripts.

### Verify a release by hand

```sh
tag=v0.8.0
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
- A spawned helper is never wider than its role or its parent. Agent
  conversation records come from the agent itself, so a hostile agent can
  stop them; `--record-model-traffic` is the first-hand cross-check.
- Claude Code rewrites `~/.claude.json` on every start, so it stays
  writable in a shared profile; give Claude roles a fresh or separate
  profile.
- `--net host`, host services, extra mounts and GPU access each open a hole on
  purpose.
- Without `systemd --user`, CPU and memory limits are not enforced. Add
  `--require-limits` to refuse to start in that case.
- `--transparent-intercept mitm-all` is experimental.

To report a vulnerability, see [SECURITY.md](SECURITY.md). Please don't file
details in public issues.

## License

Apache-2.0 or MIT, at your option.
