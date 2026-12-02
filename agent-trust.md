# Agent trust model

This is the one page for ee agent-mode trust: what the decisions mean, which
grant lives in which host-local store, and which runtime checks always win.
Command syntax lives in [commands.md](commands.md); configuration for agents
and MCP servers lives in [config.md](config.md).

ee is fail-closed: an undecided or untrusted workspace grants nothing, and
every grant below is inert until the workspace decision is `trusted`.

Trust is layered, and each layer only narrows what the next layer re-checks:

1. **Workspace trust** — the one decision you make about a repository.
2. **Authority grants** — optional, host-local, per-workspace pins that skip
   prompts for bounded, exactly-pinned operations.
3. **Runtime checks** — modes, permission rules, safeguards, and the sandbox,
   which outrank every grant.

`ee do trust` prints the whole picture at once: every layer, every store, the
sandbox backend, and the exact command that changes each line.

## 1. Workspace trust decision

A `secret://` reference written in a workspace `.ee.toml` (agent env, or MCP
env/headers) resolves only after you explicitly trust that workspace. On the
first open of a workspace whose merged config carries workspace-layer
references, ee asks once (VS Code-style) and records the answer host-locally,
never inside the repository. The decision is keyed to the workspace of the
file you open (its git root, otherwise its directory), so trust never bleeds
between repositories. User-config references resolve without a workspace
decision.

```sh
ee do agent trust workspace status   # prints trusted / untrusted / undecided
ee do agent trust workspace grant     # trust the current workspace
ee do agent trust workspace revoke    # record untrusted; keep refs blocked
```

- A missing or unreadable decision denies workspace references: the affected
  agent launch or MCP server fails closed before any secret value is read,
  and refused MCP servers show up as failed in the pane.
- Non-interactive runs never prompt; run
  `ee do agent trust workspace grant` to record a decision first.
- The decision is the outer gate for every grant in layer 2: withdrawing
  trust makes all grants inert on the next session.

## 2. Authority grants

All grants are host-local, owner-only, and bound to the canonical workspace
identity. Repository files never create authority; profile names, tier
names, and the built-in manifest are application-owned.

| Grant | Command | Store |
|---|---|---|
| Safe-read profiles (`mcp_safe_read`, `git_readonly`, `terminal_readonly`) | auto-follows the `trusted` decision — no command | effective only, never persisted |
| Simple terminal execution | `ee do agent trust workspace grant --execute` or the first-use prompt's `Always: terminal commands in this workspace` | `$state/ee/workspace-trust/<hex>.toml` |
| Unrestricted terminal execution | `ee do agent trust workspace grant --unrestricted` | same document |
| Built-in `ee` MCP manifest | auto-follows the `trusted` decision; `ee do agent trust mcp grant --server ee [--execute\|--unrestricted]` adds terminal pins | `$state/ee/mcp-trust/<hex>.toml` |
| External server tool pins | `ee do agent trust mcp grant --server <id> ...` | same document |

`$state` is the platform state directory; see
[Host-local stores](#host-local-stores) for the exact resolution chain.

### Auto-followed safe-read authority

A `trusted` decision carries the application-owned safe-read bundles
automatically — no grant command, nothing persisted, and everything
withdraws with the decision:

- `mcp_safe_read` — `ee_*` safe-read tools on both stdio and ACP routes.
- `git_readonly` — exact workspace-root Git invocations: `git status`,
  `git diff`, `git log`, `git show`, and `git branch --show-current`.
- `terminal_readonly` — direct `pwd`, `ls`, `ls -a`, `ls -l`, `ls -la`,
  `ls -al`, and `cat <one workspace file>`. `cat` accepts only one relative
  regular file outside protected paths; flags, multiple paths, secret-like
  files, external paths, and symlink escapes still prompt.
- the built-in `ee` MCP manifest — reads in every mode, writes only when
  the session is not read-only (see below).

Shell wrappers, other Git arguments, writes, and VCS mutations still
prompt. Agents should prefer `ee_list_directory`, `ee_read_text_file`, and
`ee_search_*` when available. A `trusted` workspace decision also
auto-allows the application-owned `safe_read` allowlist on the built-in ACP
terminal: bounded read-only inspection commands (listing, reading,
hashing, searching, read-only Git, and language toolchain version probes).
The list includes the exact `mk lf` task only; `mk run`, `mk secrets`,
`mk watch`, `-c` config overrides, and forwarded trailing arguments still
prompt.

### Terminal execution

Plain workspace trust never authorizes arbitrary command execution. The
separate opt-in applies only to native ACP v1 `terminal/create`:

- `--execute` auto-spawns only commands that normalize to a simple
  executable + argv (no shell syntax, shell wrappers, or leading environment
  assignments), where the executable is a bare `PATH` name, the canonical
  cwd stays inside the primary workspace root, every path-like argv operand
  resolves inside it, the agent mode is not in `agents.read_only_modes`
  (default `ask`/`plan`), and no loader/path environment override is
  requested. Extra workspace roots, external directories, external or
  traversal operands, explicit-path executables, ambiguous option-embedded
  paths (`--out=/tmp/x`, `-I/usr/include`), protected paths, built-in
  safeguards, persistent command denies, and mandatory-confirm rules still
  prompt or deny. A leading `cd <absolute workspace directory> &&` is
  normalized for eligibility; the host still executes the original command
  line.
- `--unrestricted` relaxes only the command-shape checks: any native ACP v1 terminal
  command text, including pipes, redirects, globs, and shell wrappers,
  auto-runs when the workspace is trusted, the agent mode is not read-only,
  and the request does not originate from MCP. Auto-run commands still go
  through the OS terminal sandbox whenever
  `[agents.terminal_sandbox].mode` is not `off`; with `mode = "off"` they run
  unsandboxed, so do not combine the two unless you accept arbitrary command
  execution with your account. `--unrestricted` never covers MCP
  `ee_terminal_create` or ACP v2 agent-owned command permissions.

The first native terminal request in a trusted, non-read-only session
prompts once with `Always: terminal commands in this workspace`; answering
it persists the simple terminal opt-in on the workspace trust document, and
revoking the opt-in restores both the prompt and the offer.

Neither grant is a sandbox by itself: accepted commands run with your user
account and can reach anything that account can reach. Operand containment
is best-effort lexical/canonical validation of path-like argv tokens; it
cannot constrain what an accepted program (an interpreter, build tool, or
network client) does internally.

### Built-in `ee` MCP server grant

A `trusted` workspace already covers the pinned tool surface of the
built-in `ee` server: reads dispatch in every mode and writes when the
session is not read-only, with no stored grant. An explicit
`ee do agent trust mcp grant --server ee [--execute\|--unrestricted]`
still adds terminal pins on the selected transport
(`--transport stdio|acp|all`, default `all`) the grant covers every pinned
read tool plus every workspace write tool in the stable `ee` manifest:
edit tools, content-bearing file writes, filesystem create/copy/move/delete,
and workspace-memory mutations. Content writes keep the workspace write
safety maxima, and built-in safeguards still deny protected paths, path
escapes, secret-store writes, and catastrophic deletion. External-network
tools are never included. New tools or schema changes require a new grant;
cross-transport and cross-workspace calls still prompt.

`--execute` adds `ee_terminal_create` for validated argv commands only;
`--unrestricted` additionally accepts arbitrary `ee_terminal_create`
command text (it implies `--execute`) and is the MCP equivalent of the
workspace unrestricted grant. Execute flags add terminal authority only: MCP writes come from the
pinned server grant and keep their workspace write maxima. The built-in tool
inventory is documented in [`docs/MCP_TOOLS.md`](../docs/MCP_TOOLS.md) and
is listed per session by the `ee_tools_manifest` tool.

### External MCP server pins

Configured external `[mcp.servers]` entries (stdio or Streamable HTTP) are
discovered first and pinned by exact advertised tool name, input-schema
digest, category, and transport fingerprint at grant time:

```sh
ee do agent trust mcp tools --server <id>          # discovery; never required later
ee do agent trust mcp grant --server <id> --read a --create b   # exact tiers
ee do agent trust mcp grant --server <id> --all-tools  # every advertised tool as `any`
ee do agent trust mcp revoke --server <id>
```

- Tiers: `read` runs whenever reads are allowed (Ask/Plan/Write after scope
  checks); `write_create`, `write_modify`, and `delete` need Write mode;
  `execute` needs an explicit `--execute-tool` pin plus Write mode.
- `--all-tools` pins the exact advertised list as `any` (Write mode only)
  and cannot combine with `--create`/`--write`/`--delete`/`--execute-tool`;
  repeatable `--read` overrides selected tools for Ask/Plan.
- `tools/list` annotations (`readOnlyHint`, `destructiveHint`, ...) are
  display-only and never authorize a category.
- New tools, schema drift, command/URL/header-name changes, config repoint,
  revoking the grant, or withdrawing workspace trust all remove the
  forwarded trust. Grants never follow runtime advertisement changes.
- Streamable HTTP is supported with the existing header/secret resolver;
  deprecated HTTP+SSE and OAuth are not. MCP resources are not covered.

## 3. Runtime checks that always win

- **Session modes** `ask` / `plan` / `write` (ACP `session/set_mode`): Ask
  and Plan are read-only (`agents.read_only_modes`, default `ask`/`plan`);
  only Write admits trusted writes, executes, and delegates.
- **Permission rules, persistent and session denies, and mandatory
  confirms** outrank every grant.
- **Session modes gate every grant.** Server grants (stored or
  auto-followed) are consumed only in non-read-only sessions, and
  content-bearing writes must canonicalize inside the primary workspace,
  so ask/plan keep writes, executes, protected paths, and oversized
  content on the explicit approval path.
- **Built-in safeguards** run before any allowlist: shell-parse failures and
  special-file mutations stay denied even on a trusted workspace.
- **Protected paths** (`policy/paths.rs`): hidden entries, `.env`, `.git`,
  `.ssh`, credential/secret-store directories, and private-key suffixes
  never match a persistent read rule.
- **Terminal sandbox** (`[agents.terminal_sandbox]`, default `granted`)
  wraps prompt-free commands; see the next section.
- **ACP v2 agent-process containment** is the separate opt-in
  `[agents.sandbox] mode = "workspace-write"`; without it, v2 command
  permissions stay on the curated `safe_read`/ask path.
- **Approval classifier** (`EE_APPROVAL_CLASSIFIER=auto`, default `off`): a
  `low`-risk verdict auto-dispatches one call without a prompt only for
  built-in orchestrator binaries (`ee-agent-opencode`,
  `ee-agent-openrouter`) on a trusted workspace in a non-read-only mode.
  Classifier-approved terminal commands are forced through the OS sandbox.
  The classifier never overrides safeguards, persistent denies, or
  mandatory confirms.

## Terminal sandbox detail

Prompt-free terminal commands can additionally run inside an OS sandbox.
Linux uses a non-setuid `bwrap`; macOS uses Seatbelt through
`sandbox-exec`. The default mode is `granted`: commands auto-allowed by the
workspace terminal execution grant are sandboxed, user-approved commands
stay on their explicit path, and `mode = "all"` sandboxes every native
terminal request.

```toml
[agents.terminal_sandbox]
mode = "granted"          # off | granted | all
read = "broad"            # broad | workspace
network = "deny"          # deny | allow
on_unavailable = "prompt" # prompt | deny
write_paths = []

[agents.terminal_sandbox.limits]
wall_seconds = 1800
```

The baseline profile reads broadly, writes only inside the workspace plus
granted paths and a per-command temp directory, keeps workspace `.git`
read-only, masks host `/run` and IPC sockets, and denies network unless
`network = "allow"`. Sandbox `HOME` points at the per-command temp directory
so tools cannot write host config; host `CARGO_HOME` and `RUSTUP_HOME` are
forwarded read-only when present so Rust toolchains stay usable. Sandboxed
commands use a fresh per-command process (not the reusable persistent shell)
so mounts and temp state cannot leak across calls. Missing, setuid, or
unusable `bwrap` and missing `sandbox-exec` fall back to the approval
prompt, or deny with `on_unavailable = "deny"`; there is no silent
unsandboxed run. `ee do agent trust workspace status` and `ee do doctor`
report backend capability and effective policy, including the Ubuntu 23.10+
AppArmor guidance when unprivileged user namespaces are blocked.

ACP v2 agent-process containment is separate: `[agents.sandbox]
mode = "workspace-write"` confines the agent subprocess itself (writes
limited to the workspace, granted agent state/cache directories, and its
temp directory; network remains available for model calls). ACP v2 commands
the agent runs itself inherit that filesystem containment but are not
network-contained. If the backend probe fails, the agent starts without
containment with a warning and v2 permissions remain on the curated
`safe_read`/ask path; no containment claim is made.

The sandbox is terminal/agent-process scoped, not an account boundary. It
does not cover language servers, proc macros, tasks, plugins, the regular
terminal, or commands you run later. Kernel/OS bugs and over-broad grants
remain; use narrow write paths and deny network by default.

## Host-local stores

Three owner-only documents, one per canonical workspace identity:

| Store | Path | Schema |
|---|---|---|
| Rules (written by in-editor "Allow always" / "Deny for this workspace") | `$state/ee/trust/<hex>.toml` | v2 |
| Workspace decision + terminal grants | `$state/ee/workspace-trust/<hex>.toml` | v3 |
| MCP server grants (written by `trust mcp grant` and by in-editor "Trust MCP server (pinned tools)") | `$state/ee/mcp-trust/<hex>.toml` | v3 |

`$state` resolves as `XDG_STATE_HOME`, else `dirs::state_dir()`, else
`dirs::data_local_dir()`, else `dirs::data_dir()`, joined with `ee/`
(`crates/xi-core-lib/src/paths.rs::user_state_dir`). The in-editor approval
prompts write the same stores the CLI writes; there is no second trust
vocabulary in the UI.

## What trust is not

- **Not a sandbox.** A grant only skips a prompt; the process still runs with
  your user account. The OS sandbox is the only containment, and it is
  terminal/agent-process scoped, not an account boundary.
- **External ACP agents are out of scope.** Agents such as opencode spawn
  and own their own MCP servers and tool calls; no ee grant is enforced
  there. An ee MCP gateway is future work.
- **Repository configuration cannot create authority.** Profile names,
  tiers, and the built-in manifest are application-owned; a checked-in
  `.ee.toml` can never add commands or tools to a grant.
