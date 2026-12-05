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

**Current stable release:** `v0.4.0`. It adds opt-in secret-aware egress
([what's new](#whats-new-in-v040)).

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
  SANDBOXER_VERSION=v0.4.0 bash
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
sandboxer overlay apply review --app opencode
```

`apply` refuses changes to git hooks, git config, editor settings and similar
host-executed files unless you pass `--force`.

### Run a command with no network

```sh
sandboxer run --net none -- pytest -q
```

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

### See what a run did

```sh
sandboxer report --last
sandboxer report --last --format html --output report.html
```

Reports cover network decisions, file changes and limits. They never include
request bodies, credentials or file contents.

### Undo hook or config changes an agent made *(v0.5.0-dev)*

After a read-write run, sandboxer lists changed files and flags edits to files
that host tools run automatically (git hooks and config, `.envrc`, editor
tasks). It reports them; it does not stop them unless you use `--exec-surfaces ro`.

```sh
sandboxer session revert-exec <run-id> --dry-run
sandboxer session revert-exec <run-id> --yes
```

### Let an agent clone from GitHub but never push *(v0.5.0-dev)*

Clone and fetch work; pushes and API writes are refused. The GitHub traffic is
decrypted on the host with a per-run certificate.

```sh
sandboxer run opencode --service github-read
```

### Cap how much a run can upload *(v0.5.0-dev)*

Once the budget is used up, later requests are refused. Downloads do not count.

```sh
sandboxer run opencode --egress-budget 200MB
```

### Trust a project's sandboxer config once *(v0.5.0-dev)*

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

## What's new in v0.4.0

**Secret-aware egress (opt-in).** The proxy inspects outbound traffic, redacts
known secrets sent to model APIs, blocks risky uploads elsewhere, and puts
the session in quarantine when secrets and untrusted content mix. You approve
or reset from the host:

```sh
sandboxer run --egress standard opencode
sandboxer egress status --last
sandboxer egress approve --last --scope request --host docs.example --method GET --path /page
sandboxer egress reset --last
```

Egress works with `proxy` and `internet` modes only. It can't be combined with
transparent networking, host services, `--allow` or `--detach`.

Full notes for every release are on the
[Releases page](https://github.com/PolasekT/sandboxer-releases/releases).

---

## Upgrade

```sh
sandboxer upgrade --check
sandboxer upgrade                     # follows the stream you installed from
sandboxer upgrade --version v0.3.1    # go to a specific version
sandboxer upgrade --stream dev        # switch to development prereleases
```

Upgrades verify checksums (and the signature, if a signing key is configured),
swap the binary atomically, and keep the previous binary for rollback.

### Verify a release by hand

```sh
tag=v0.4.0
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
