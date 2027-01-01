# Configuring sandboxer

Inspect first, then change one thing at a time, then validate:
```sh
sandboxer config path          # which files contributed
sandboxer config show          # the merged configuration
sandboxer config diff          # what differs from the generated defaults
sandboxer config validate      # after every edit
```

## 1. Where configuration lives

| File | Purpose |
| --- | --- |
| `~/.config/sandboxer/config.toml` | user config (the usual place to edit) |
| `~/.config/sandboxer/apps/*.toml` | user apps |
| `~/.config/sandboxer/services/*.toml` | user network services |
| `~/.config/sandboxer/layers/*.toml` | user tool layers |
| `~/.config/sandboxer/spawn/<catalogue>.toml` | spawn catalogues (managed with `sandboxer spawn catalogue …`) |
| `.sandboxer.toml` or `.sandboxer/config.toml` in a project | project config. **Ignored unless trusted** |

- **Another config folder:** `SANDBOXER_CONFIG_DIR` and
  `SANDBOXER_STATE_DIR` move all of these, catalogues included, for example
  to test with a scratch config. A config generated there points its `file:` secrets
  at its own `secrets/`, so copy in what the test needs or use `keyring:`.
- **Precedence:** built-in defaults, then user config, then *trusted*
  project config, then environment, then CLI flags.
- **Project config is untrusted by default.** It's used only with
  `--trust-project-config`, or after `sandboxer trust` pins it (and trust
  drops when the file changes). Don't trust a project's config without
  showing the user what it does.
- **`sandboxer init`** creates a project config and prints `.gitignore`
  guidance.
- **Defaults:** missing defaults are generated on first use.
  `sandboxer config migrate` merges new defaults without overwriting your
  values.

## 2. Network: services and rules

Prefer named services: `sandboxer service list`, and `sandboxer service show
<name>` for a service's endpoints. A service bundles endpoints, and optionally
providers, mounts and host services. Define your own in `config.toml` (as
below) or one per file in `services/*.toml`:

```toml
# ~/.config/sandboxer/config.toml
[services.internal-api]
description = "Our internal API"
endpoints = [{ host = "api.example.com", port = 443 }]

[network]
services = ["github"]                  # added to every run
allow = ["registry.example.com:443"]   # single hosts; host:port, *.domain matches subdomains only
deny = ["169.254.169.254"]             # deny always wins; keep the metadata IP denied
```

- **Per app:** use a network profile (`[apps.<app>.network.profiles.<name>]`
  with `services`, `allow` and `providers`), and select it with
  `network_profile`. Overriding an existing profile **adds** to its lists, so
  list only what's new:
  ```toml
  [apps.opencode.network.profiles.all]   # "all" is opencode's default profile
  services = ["internal-api"]
  ```
  `sandboxer proxy config --app opencode` shows the merged result.
- **Checking a rule:** `sandboxer proxy explain host:443` says why a host
  is allowed or denied. It resolves the name, so it needs DNS. Without DNS,
  use `sandboxer proxy test https://host/` (which reports the allow or deny
  decision) or `sandboxer proxy config --app <app>`.
- **`allow_private = true`** opens private and loopback addresses. Ask the
  user first, and prefer a host service.

## 3. Model providers and credentials

A provider injects a credential **at the proxy** into TLS requests to its
host, so the key never enters the sandbox:

```toml
[providers.example]
type = "bearer"                       # bearer | x-api-key | basic | custom-header
hosts = ["api.example.com"]
secret = "keyring:sandboxer/example"  # or file:/path, command:..., env:NAME
```

- **Attach it** through a service (`providers = [...]` in the service) and
  add that service to the app's profile, or list it in the profile's
  `providers`.
- **It needs** `--net proxy` or `--net internet`.
- **Never write or print the secret value.** Ask the user to store it, for
  example with `secret-tool store --label sandboxer service sandboxer key
  example`.

**Secrets an app must read itself** are delivered in memory, never written
to disk:
```toml
[secrets]
files = ["TOKEN=keyring:sandboxer/token"]   # appears at /run/secrets/TOKEN (read-only)
env = ["API_KEY=keyring:sandboxer/api"]
```
On the command line: `--secret-file NAME=SOURCE` and
`--secret-env NAME=SOURCE`.

## 4. Apps

```sh
sandboxer app list
sandboxer app show opencode-ei
sandboxer app models opencode-ei    # models declared in the app's config, offline
```

A minimal user app (`~/.config/sandboxer/apps/my-agent.toml`):
```toml
schema = 1
name = "my-agent"
description = "My coding agent"
command = "my-agent"
defaults = { mode = "rw", network = "proxy", network_profile = "secure", profile = "project" }
env = { pass = ["PATH", "TERM", "LANG"] }
```

- **Building on a built-in:** `extends = "<built-in>"` inherits everything
  from a built-in app. `[apps.<name>]` in `config.toml` overrides fields of
  an existing app. A user app is your own decision, so its paths and
  binary directories are accepted without `--mount-force`. Its `command`
  and profile paths keep the built-in's trust only while unchanged. Project
  apps never get that trust.
- **App paths** (`paths.data`, `paths.config`, `mounts`) are host paths.
  - **The workspace check:** a path inside the workspace that resolves
    outside it through a symlink is refused.
  - **Sensitive paths:** a path under a sensitive location such as
    `~/.config` or `~/.local/share` needs `--mount-force`, so review it
    with the user first.

## 5. Mounts, volumes and layers

```sh
sandboxer run --mount /srv/data:/data:ro opencode     # read-only bind
sandboxer volume list                                 # named persistent volumes
sandboxer layer show rust                             # what a tool layer mounts and masks
```

- **Mounts outside the workspace** are explicit and should be read-only
  unless the user wants writes.
- **Sensitive sources** need `--mount-force`: `/`, `$HOME`, `/etc`, `~/.ssh`
  and similar. Never add it without the user's review.

## 6. Hiding secrets in the project

```toml
[security]
secret_scan = "warn"                    # warn | mask | off
secret_scan_allow = [".env.test"]       # files the scan may ignore
```

- **What the scan does:** it looks for credential files in the workspace at
  start. `mask` replaces them with empty read-only files.
- **Whole folders:** `--secret-scan-mask-dir 'secrets/**'` replaces whole
  directories.
- **Hiding by name:** `.sandboxer/visibility.ignore` hides paths
  gitignore-style.
- **Without network** (`--net none`), the file scan is skipped, because
  nothing can leave.

## 7. Host services (reach something on the host)

```toml
[host_services.postgres]
host = "127.0.0.1"
port = 5432
transport = "tcp"    # tcp | udp | http | unix
```
Use it with `--host-service postgres`. The service is exposed inside the
sandbox under `/run/sandboxer/host/`.
- **The rule:** a host service is a hole on purpose. Declare only what the
  app needs, and never combine one with `--net internet`.
- **For a disposable database,** use an operator service (Podman,
  [orchestrate.md](orchestrate.md) §5) instead.

## 8. Confinement profiles

| Profile | Meaning |
| --- | --- |
| `normal` (default) | your config as written |
| `increased` | refuses weakening: host network, private addresses, GPUs, extra mounts, host services, operator services |
| `lower` | allows relaxed controls, with a warning. Only for trusted work, with the user's consent |

`sandboxer confinement effective <app>` shows the result.

## 9. GPUs, ports and the rest

- **GPUs:** `--gpu` passes NVIDIA devices through.
- **Ports:** `--publish` and `--host-port` map ports between the host and
  the guest.
- **Everything else:** `sandboxer run --help` is complete. For a key you
  don't know, check `sandboxer config show --json` and `config validate`
  rather than guessing.
