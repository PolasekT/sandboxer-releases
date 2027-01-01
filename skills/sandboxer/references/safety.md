# What sandboxer protects, and what it doesn't

Use this to set the user's expectations correctly. Don't promise more.

## Protected by default

- **The rest of your home directory:** an app sees the workspace, its own
  profile and the paths its app definition names, not `~/.ssh`, other
  projects or your browser data.
- **The network:** the default `proxy` mode allows only named services. It
  blocks private and loopback addresses and the cloud metadata address.
- **Credentials for model providers:** they're injected at the proxy, so
  the key never enters the sandbox.
- **Secrets in the workspace:** they're found at start and reported. In
  `mask` mode they're hidden.
- **Host-executed files:** git hooks, editor tasks and agent configs are
  tracked (`tripwire`), or made read-only (`--exec-surfaces ro`), because
  they run on the host later.
- **Spawned helpers:** they can't be wider than their pinned role or their
  parent, and the workspace can't change them.

## Not protected, or only partly

- **The workspace itself.** In `rw` mode the agent can change or delete
  files there. Use git, `--protect`, or `overlay` mode for anything you
  can't lose.
- **Anything you allow.** A service, a host service, `--net internet` or a
  mount opens exactly that, and the agent can use it fully.
- **Same-user processes on the host.** sandboxer doesn't protect against
  other programs running as you.
- **Agent-reported records.** Conversation logs come from the agent's side;
  only the proxy's model-traffic log is first-hand.
- **Agent permission prompts.** They are advisory. The sandbox's mounts and
  network are the real limits.
- **Resource limits** need cgroup delegation; `doctor` says whether limits
  are enforced or only requested.
- **Experimental features:**
  - `--transparent-intercept mitm-all`, full TLS interception;
  - provider injection in transparent mode.

  Don't recommend them by default.

## Questions to ask before widening

1. What exactly does the task need: one host, one folder, one service?
2. Is it read-only enough?
3. Will the user review the result (overlay, report) before it reaches
   their real files or accounts?

If the honest answer is "the agent needs everything", say so. Then suggest
a separate machine or VM rather than weakening sandboxer.
