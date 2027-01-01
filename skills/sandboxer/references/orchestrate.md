# Orchestrating agents

Five building blocks. Combine only what the task needs.

| Pattern | Who drives | Use for |
| --- | --- | --- |
| 1. Agent API | a program on the host | a script or service sends prompts to sandboxed agents |
| 2. Run specs | a program on the host | reproducible runs, described in one file |
| 3. Spawn service | an agent inside a sandbox | an orchestrator agent starts helper agents with pinned roles |
| 4. Entries | the operator | launch an orchestrator whose own spec the agent can't change |
| 5. Operator services | the operator | give runs disposable containers (databases, queues) |

Then **review** everything with `agent audit` (§6).

## 1. Drive an agent from a program: the agent API

```sh
sandboxer run opencode-ei --detach --run-id rev-1 --agent-api --mode overlay
sandboxer agent send rev-1 "Review the diff in src/ and list problems" --wait
sandboxer agent messages rev-1
sandboxer agent abort rev-1
sandboxer session stop rev-1
```

- **Adapters:** `--agent-api` works for OpenCode-compatible apps and for
  Claude Code (`sandboxer run claude --detach --agent-api`).
- **Prompts and sessions:**
  - `agent send … --new` starts a fresh session;
  - `--agent <name>` and `--model provider/model` pick an agent and model
    for a run;
  - `sandboxer app models <app>` lists the models.
- **Agent definitions:** while the API is on, the agent can't edit its own
  definitions (`.opencode/`, `opencode.json`, `.claude/`). Supply them
  read-only with `--agents-dir <dir>`.
- **The API from code:** responses are versioned JSON (`--json`), and a
  Rust client crate exists (`sandboxer-client`).

## 2. Describe a run in a file: run specs

```toml
# reviewer.toml
spec_version = 1
app = "opencode-ei"
mode = "overlay"
network = "proxy"
agent_api = true
model = "litellm/mini"
record_conversation = true
protect = [".git"]

[labels]
role = "reviewer"

[limits]
memory = "4G"
```

```sh
sandboxer plan explain --spec reviewer.toml       # check it
sandboxer run --spec reviewer.toml --detach       # run it; CLI flags extend the spec
```

- **A read-only role:** `mode = "ro"`. A role that edits a copy for you to
  review: `mode = "overlay"`.
- **`locked = ["network", …]`** stops command-line flags from widening the
  listed fields.

## 3. Let an agent start helpers: the spawn service

**The operator** (the user, on the host) pins roles into a catalogue:
```sh
sandboxer spawn catalogue add team reviewer reviewer.toml
sandboxer spawn catalogue add team worker worker.toml
sandboxer spawn catalogue show team
```

**Budgets and catalogue-wide settings** live in
`~/.config/sandboxer/spawn/team.toml`:
```toml
schema = 1
depth = 1
exec_surfaces_ro = ["roles/**"]   # files the agents must not change

[budget]
max_children = 8
max_concurrent = 2
max_wall = "2h"
max_tokens = 500000               # counts every token kind
spawn_rate = 6
```

**The orchestrator run gets the capability:**
```sh
sandboxer run opencode-ei --spawn team --detach --agent-api
```

**Inside it, the agent uses `sandboxer child`:**
```sh
sandboxer child spawn reviewer --workdir clones/r1 --prompt "Review clones/r1" --json
sandboxer child send <child> "Anything else?" --wait
sandboxer child usage <child>
sandboxer child stop <child>
```

**What's guaranteed:**
- **A child can only be narrower than its role and its parent:** network,
  writable paths, mounts, secrets and limits. Requests can only narrow
  further, with `--service`, `--allow`, `--writable-only`, `--mode overlay`
  and lower limits.
- **The workspace can't influence a child.** Children ignore the workspace's
  project config, and roles are pinned by hash; a changed source needs
  `catalogue add` again.
- **Lifetime:** children stop with their parent.
- **Isolated helpers:** a `git clone --shared` inside the workspace, passed
  as `--workdir` with `--git-alternates`, gives each helper its own clone
  cheaply.
- **Mixed agents:** OpenCode and Claude Code roles can be mixed in either
  direction. Claude roles need `agent_api = true`. A Claude orchestrator
  whose helpers need a provider the built-in `claude` app lacks uses a user
  app with `extends = "claude"` that adds the provider.
- **Unattended helpers:** an agent's own permission prompts (Claude Code
  asks for some tool calls) go to `sandboxer approve` by default. A role
  with `agent_permissions = "allow"` has sandboxer answer them with allow,
  recorded as `auto_allow`. The sandbox limits stay the same, and a request
  can't change the setting. Tell the user: the agent then uses every tool its
  app has, inside the sandbox.
- **Refusals** come back as JSON with `code: "forbidden"` and the rule
  name. Show those to the user; don't loosen the role yourself.

**Approvals:** a role with `--approve` asks the parent's approval channel
per spawn.

## 4. Launch an orchestrator the agent can't reconfigure: entries

```sh
sandboxer spawn catalogue add team lead lead.toml --kind entry --workspace /work/project
sandboxer run --entry team/lead                       # foreground, terminal attached
sandboxer run --entry team/lead --detach --message-file task.md --json
```

- **Pinning:** an entry is pinned like a role, and limited to the listed
  workspaces. It ignores project config.
- **Flags:** only narrowing flags (`--protect`, `--writable-only`,
  lifetime and limit flags, `--service`, `--allow`, `--mode overlay`),
  `--label`, `-d`, `--run-id`, `--idempotency-key`, `--json`, `--detach` and
  `--message-file` may be added.
- **Leaving:**
  - the detach key leaves a foreground entry running;
  - leaving the app ends it, with its children and services.

## 5. Containers for runs: operator services

User config only (`~/.config/sandboxer/config.toml`), pinned by digest:
```toml
[operator_services.db]
image = "docker.io/library/postgres@sha256:<64 hex>"
memory = "512M"
cpus = 1
pids = 256
ports = { pg = 5432 }
env_secrets = ["POSTGRES_PASSWORD"]   # names from [secrets], never values
```

**Starting one:**
- **with a run:** `sandboxer run --with-service db …`;
- **by a spawn parent:** `sandboxer child service start db`, if the
  catalogue lists it in `[services] allowed`.

**What a container can reach and how long it lives:**
- **Network:** containers have no network unless `egress = true`, and the
  run reaches them through a relay.
- **Lifetime:** they stop with the run.

**It needs rootless Podman** (`sandboxer doctor` checks it).

## 6. Review the team

```sh
sandboxer run … --record-conversation             # record prompts, answers, tool calls
sandboxer run opencode-ei … --record-model-traffic   # also the model calls at the proxy
sandboxer agent audit --summary                    # one row per run
sandboxer agent audit --label role=reviewer --with exec,fs,net
sandboxer agent audit --follow --format brief --label catalogue=team --wait --keep   # each line starts with the run's role or id
sandboxer agent audit <run> --html review.html
```

- **Agent-reported vs first-hand:**
  - **Conversation records** come from the agent's side. A hostile agent
    could stop or skew them, so `agent audit` marks them as agent-reported.
  - **The model-traffic log** is recorded at the proxy, so it's first-hand.
    `agent audit` flags token counts and turns that disagree with it.
- **Recording isn't free:** it costs disk, and it contains whatever the
  agent saw, with known secrets redacted. Use `sandboxer clean` and
  `session remove` for old runs.
