# Agent trust model

This is the contract for ee agent-mode trust: what each decision means, which
authority path answers a prompt, which store holds each permit, and which
runtime checks always win. Command syntax lives in [commands.md](commands.md);
configuration for agents and MCP servers lives in [config.md](config.md).

ee is fail-closed: an undecided or untrusted workspace makes every ee-owned
grant inert, and a missing or unreadable decision mints no authority.

Trust is layered, and each layer only narrows what the next layer re-checks:

1. **Workspace trust** — the one decision you make about a repository.
2. **Authority permits** — optional host-local pins plus ACP permission rules
   that can skip a prompt for a bounded identity.
3. **Runtime checks** — modes, permission rules, safeguards, and the sandbox,
   which outrank every permit.

## Permit mechanisms at a glance

Two prompt paths meet in agent mode. Saved permits from both paths live in
the same workspace trust document; configured ACP rules stay in config:

- **Host bridge authority** — ee validates an ee-owned operation and asks you.
  Bridge "Allow always" and `/trust rules` write the workspace trust
  document.
- **Agent-owned ACP permission authority** — the external agent asks whether it
  may run its own tool call. `[agents.permissions]` answers from config, and a
  saved ACP "Always" decision writes a workspace- and agent-scoped rule into
  the same trust document.

| Mechanism | Answers | Scope | Store | Revoke | Workspace trust gates it? |
|---|---|---|---|---|---|
| Workspace decision | every ee-owned grant | workspace | `$state/ee/trust/<hex>.toml` `[decision]` | `ee trust workspace revoke` | — |
| Bridge "Allow always" / `/trust rules` rule | ee-owned host bridge prompts | workspace | same document `[rules]` | `/trust rules revoke <id>`, `/trust rules reset confirm` | yes |
| Terminal execution grant | native ACP v1 terminal requests, built-in `ee_terminal_create`, and ACP v2 command permissions | workspace | same document `[decision]` | `ee trust terminal revoke`, `/trust terminal revoke` | yes |
| MCP server grant | exact pinned MCP tools; never terminal authority | workspace + server + schema digest | same document `[mcp]` | `ee agent mcp revoke <id>` | yes |
| In-editor `/trust approval` | ee-owned host bridge prompts only | one session | memory only | `/trust approval default` or a new session | no; it is a session switch, not a durable permit |
| `[agents.permissions]` allow/ask/deny | agent-owned `session/request_permission` | host-global config | `ee.toml` | edit config | no; evaluated before the pane prompt |
| ACP permission "Always" | agent-owned `session/request_permission` | workspace + agent | same trust document `[rules]` (`acp_permission_rules`) | `/trust rules revoke <id>`, `/trust rules reset confirm` | yes |

`$state` is the platform state directory; see
[Host-local stores](#host-local-stores) for the exact resolution chain.

`ee trust` and `/trust rules` both build the same effective-authority
report: the workspace decision, terminal grants, effective MCP grants (stored
and auto-followed), configured and saved ACP permission rows with their scope,
alignment, classifier state per configured agent, remote permission mode, and
the sandbox policy plus backend readiness. Status redacts ACP rule resources:
it never prints command arguments, paths, URLs, or secret values from saved
permits. The in-editor report additionally names the active session-local
`/trust approval` value and marks it `session-only, not persisted`.

## 1. Workspace trust decision

When agents are enabled and the workspace actually needs a decision (repo-defined agent servers, MCP servers, agent references, workspace secret references, or workspace plugins), ee no longer blocks startup on stdin. Opening the agents pane asks inline with `[y]es` (persist trusted), `[n]o` (persist untrusted), or `[s]ession` (trust this process only). A plain `ee <file>` with none of those inputs loads without prompting; the trust gate still fails closed. The answer is recorded host-locally, never inside the repository. The prompt explains both effects: secret references resolve only when trusted, and trust enables the application-owned safe-read profiles and Always options. The decision is keyed to one canonical root — the nearest git root, otherwise the canonical directory — resolved identically by the CLI, TUI, `serve`, rules, MCP, ACP, plugin, and grammar lookups, so launching from a subdirectory shares the same `<hex>.toml`. User-config references resolve without a workspace decision.

`/trust [workspace [status|grant|revoke]|terminal ...|rules ...|approval ...]`
in the agent pane mirrors the CLI (legacy `/permissions` and `/approval` remain
hidden aliases): grant and revoke apply live (plugins,
grammars, MCP, saved rules, terminal authority) without restarting, and a
mid-session repository switch re-evaluates trust and posts a one-time banner.

```sh
ee trust workspace status   # prints trusted / untrusted / undecided
ee trust workspace grant     # trust the current workspace
ee trust workspace revoke    # record untrusted; keep refs blocked
```

- A missing or unreadable decision denies workspace references and every
ee-owned grant: the affected agent launch or MCP server fails closed before
any secret value is read, and refused MCP servers show up as failed in the
pane.
- Non-interactive runs never prompt. With workspace inputs they fail
  closed with the CLI guidance; without inputs they keep the fail-closed
  defaults and the pane shows the undecided state as a one-time notice.
- The decision is the outer gate for every grant in layer 2: withdrawing
  trust makes all grants inert on the next session. `/trust revoke` and
  `ee trust workspace revoke` are symmetric: decision → untrusted,
  terminal authority cleared, persistent rules reset, MCP grants cleared, and
  in-editor session trust choices dropped. `/trust rules reset confirm` clears
  the same durable and session state.

### Repository-defined inputs

Repo `.ee.toml` `[agents.servers]`, `[mcp.servers]`, `[agents.references]`,
workspace secret references, and `.ee/plugins` are tracked by config-layer
provenance and stay blocked until the workspace decision is `trusted`. On an
untrusted workspace the agent launch fails with an actionable status, refused
MCP servers show as failed, references are omitted from the prompt, and
plugins plus runtime grammar overrides are not loaded. Runtime grammar
`fetch`/`build` keep `--trust-workspace` as the explicit non-interactive
override.

## 2. Authority grants

All ee-owned grants in this section are host-local, owner-only, and bound to
the canonical workspace identity. Repository files never create authority;
profile names, tier names, and the built-in manifest are application-owned.

| Grant | Command | Store |
|---|---|---|
| Safe-read profiles (`mcp_safe_read`, `git_readonly`, `terminal_readonly`) | auto-follows the `trusted` decision — no command | effective only, never persisted |
| Simple terminal execution | `ee trust terminal grant` or the first-use prompt's `Always: terminal commands in this workspace` | `[decision]` section |
| Unrestricted terminal execution | `ee trust terminal grant --unrestricted` | same section |
| Built-in `ee` MCP manifest | auto-follows the `trusted` decision; terminal authority is a separate workspace grant | `[mcp]` section only when pinned explicitly |
| External server tool pins | `ee agent mcp trust <id> ...` | same document |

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
separate opt-in is one authority across native ACP v1 `terminal/create`, the
built-in MCP `ee_terminal_create` tool, and ACP v2 agent-owned command
permissions. External MCP servers never inherit it.

- `ee trust terminal grant` auto-spawns only commands that normalize to a simple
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
- `ee trust terminal grant --unrestricted` relaxes only the command-shape checks: any terminal
  command text, including pipes, redirects, globs, and shell wrappers,
  auto-runs when the workspace is trusted, the agent mode is not read-only,
  and the request does not originate from an external MCP server. Auto-run
  commands still go through the OS terminal sandbox whenever
  `[agents.sandbox.terminal].mode` is not `off`; with `mode = "off"` they run
  unsandboxed, so do not combine the two unless you accept arbitrary command
  execution with your account.

The first native terminal request in a trusted, non-read-only session
prompts once with `Always: terminal commands in this workspace`; answering
it persists the simple terminal opt-in on the workspace trust document, and
`ee trust terminal revoke` restores both the prompt and the offer.

Neither grant is a sandbox by itself: accepted commands run with your user
account and can reach anything that account can reach. Operand containment
is best-effort lexical/canonical validation of path-like argv tokens; it
cannot constrain what an accepted program (an interpreter, build tool, or
network client) does internally.

### Built-in `ee` MCP server grant

A `trusted` workspace already covers the pinned tool surface of the
built-in `ee` server: reads dispatch in every mode and writes when the
session is not read-only, with no stored grant. The grant never carries
terminal authority: built-in `ee_terminal_create` consumes the separate
workspace terminal grant above, and external MCP servers can never consume
it. An explicit `ee agent mcp trust ee` pins the same manifest
on the selected transport (`--transport stdio|acp|all`, default `all`); the
grant covers every pinned read tool plus every workspace write tool in the
stable `ee` manifest: edit tools, content-bearing file writes, filesystem
create/copy/move/delete, and workspace-memory mutations. Content writes keep
the workspace write safety maxima, and built-in safeguards still deny
protected paths, path escapes, secret-store writes, and catastrophic
deletion. External-network tools are never included. New tools or schema
changes require a new grant; cross-transport and cross-workspace calls still
prompt.

The built-in tool inventory is documented in
[`docs/MCP_TOOLS.md`](../docs/MCP_TOOLS.md) and is listed per session by the
`ee_tools_manifest` tool.

### External MCP server pins

Configured external `[mcp.servers]` entries (stdio or Streamable HTTP) are
discovered first and pinned by exact advertised tool name, input-schema
digest, category, and transport fingerprint at grant time. A bare `trust`
auto-classifies each tool from its MCP annotations; explicit tier flags
override named tools:

```sh
ee agent mcp inspect <id>                       # discovery + annotation classes
ee agent mcp trust <id>                         # pin all, auto-classified
ee agent mcp trust <id> --all-tools --read a    # all tools, with a read override
ee agent mcp trust <id> --read a --create b    # exact tiers (pins only named tools)
ee agent mcp trust <id> --unrestricted         # canonical transport, no schema pins
ee agent mcp revoke <id>
```

In the TUI, `/mcp trust <id> [pinned|unrestricted]` grants the same modes; extra
trailing arguments are rejected.

Annotation classes are deterministic: destructive wins over readOnly, a
readOnly hint is `read`, explicit non-destructive create prompts are
`write_create`, other non-destructive writes are `write_modify`, and unset or
ambiguous hints stay `any` (Write mode only). Untrusted servers never gain
hints, and Ask/Plan read-only modes plus `[agents.permissions]` deny/ask
rules still win. `unrestricted` is bound to the canonical transport and
workspace trust; a config repoint or revoke drops it.

- Tiers: `read` runs whenever reads are allowed (Ask/Plan/Write after scope
  checks); `write_create`, `write_modify`, and `delete` need Write mode;
  `execute` needs an explicit `--execute-tool` pin plus Write mode.
- `--all-tools` pins the exact advertised list, auto-classifying each tool
  from its annotations; repeatable `--read`/`--create`/`--write`/`--delete`/
  `--execute-tool` flags override selected tools. Bare `trust` auto-classifies
  every advertised tool. Explicit tier flags without `--all-tools` pin only
  the named tools.
- `tools/list` annotations (`readOnlyHint`, `destructiveHint`, ...) feed only
  the deterministic classifier above; they never trust an un-granted server
  and never imply `execute`.
- Pinned grants never follow runtime advertisement changes: new tools, schema
  drift, command/URL/header-name changes, config repoint, revoking the grant,
  or withdrawing workspace trust all remove the forwarded trust.
  `--unrestricted` grants admit the live tool surface for the canonical
  transport, but an explicit per-tool override pin still requires its exact
  schema digest, and execute/network categories still need an explicit pin.
- Streamable HTTP is supported with the existing header/secret resolver;
  deprecated HTTP+SSE and OAuth are not. External MCP resources and prompts
  are available only when the server carries the same trusted grant.

## 3. Runtime checks that always win

- **ACP session modes** are the only axis that decides which tool classes
  exist; the vocabulary table below maps every axis to its effect on reads,
  writes, execute, and delegates.
- **ACP permission rules** (`[agents.permissions]` plus saved "Always" rules)
  answer agent-owned `session/request_permission` requests before the pane
  sees them: explicit deny always wins, a configured ask (mandatory confirm)
  next, then a configured allow, then a saved workspace allow. Saved rules are
  workspace- and agent-scoped and inert unless the workspace is trusted.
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
- **Terminal sandbox** (`[agents.sandbox.terminal]`, default `granted`)
  wraps prompt-free commands; see the next section.
- **ACP v2 agent-process containment** is the opt-in
  `[agents.sandbox.agent_process] mode = "workspace-write"`; it also covers
  stdio external MCP servers and is inherited by `/harness` children. Without
  it, v2 command permissions stay on the curated `safe_read`/ask path.
- **Approval classifier** (`EE_APPROVAL_CLASSIFIER`) is an approval shortcut
  inside the active mode, never a mode of its own; its row in the vocabulary
  table states the limits. It never overrides safeguards, persistent denies,
  or mandatory confirms.
- **Approval prompt countdown**: unanswered ACP permission and host bridge
  approval prompts resolve after `[agents.approval] prompt_timeout_ms`
  (default `30000`; `0` disables) with `on_timeout = "allow"` (default,
  Allow once) or `"deny"` for a fail-closed posture. The prompt shows the
  remaining countdown. Hard deny safeguards and policy denials never reach
  the prompt queue, so timeout cannot override them.

## 4. Mode and permission vocabulary

Six configuration axes and the in-editor switch meet in agent mode; only the
first decides which tool classes exist. The rest narrow that decision, shortcut
a prompt inside it, or answer remote approvals. "Delegates" means the agent's
own subagent-delegation class, not the approval UI.

| Axis | Values (default) | Reads | Writes | Execute | Delegates | Set by |
|---|---|---|---|---|---|---|
| **ACP session mode** | `ask`, `plan`, `write` (agent's current mode) | allowed in every mode | only `write`; ask and plan share the read-only tool policy (plan only adds planning); trusted grants stay inert in read-only or unclassified modes | only `write` | only `write` | `/mode` or ACP `session/set_mode` |
| **`agents.read_only_modes`** | mode ids, default `["ask", "plan"]` | unaffected | built-in `ask`/`plan` are always read-only; listed custom ids are read-only; any other advertised id is unclassified and fails closed for trusted writes and server-grant write consumption | same classification; unclassified ids never auto-run trusted terminal commands | not changed by this axis; the session mode owns it | user config `[agents] read_only_modes`; repository layers may add modes, never remove; an explicit empty list opts every advertised mode into trusted auto-approval |
| **Headless `--permission-mode`** | `ask` (default), `rules`, `deny` | unaffected | `ask` surfaces the request to the client (timeout denies); `rules` lets only stored rules/profiles answer, unmatched waits then denies; `deny` refuses immediately | same as writes | unchanged; session mode still decides | `serve`/`serve --mcp` `--permission-mode` or `[agents] remote_permission_mode` |
| **Orchestrator `ApprovalMode`** | `Ask`, `Never` (derived) | unaffected | `Ask` lets host-approved side effects reach the editor bridge; `Never` denies them before any client request | same as writes | unaffected | derived from `ToolPolicy.allow_host_approved_side_effects`; ask/plan set it false, not a user setting |
| **`EE_APPROVAL_CLASSIFIER`** | `off` (default), `auto` | a `low` verdict may skip the prompt | only in a trusted writable-mode session (unclassified ids fail closed); medium/high still prompt | `low` execute is forced through the OS sandbox | not classified; delegation keeps its normal gate | `ee agent setup`, or the server env var; built-in orchestrator binaries only |
| **`[agents.permissions]`** | `allow`, `ask`, `deny` (unset asks) | a configured allow answers the agent's own request; deny blocks it | a configured allow answers the agent's own write request | a configured allow answers the agent's own execute request; ee does not inspect the command effect | unchanged; the session mode still decides what the agent attempts | `ee.toml` `[agents.permissions]`; repository layers may add deny rules only |
| **In-editor `/trust approval`** | `default`, `autopilot`, `bypass` | unaffected | host bridge prompts only: `autopilot` auto-answers validated workspace create/modify writes; `bypass` auto-answers every normalized pending host bridge operation after its confirmation | host bridge prompt only: `autopilot` auto-answers terminal requests that match a known profile; `bypass` as above; agent-owned ACP permissions are unaffected | unaffected | `/trust approval` in the agent pane, per session |

Every row leaves the following unchanged: workspace trust as the outer gate,
protected paths, built-in safeguards, mandatory confirms, persistent and
session denies, and the terminal sandbox. A deny rule or
`--permission-mode deny` always wins over a mode, grant, classifier verdict,
or `/trust approval` setting.

`ask` and `plan` are intentionally one read-only tool policy; `plan` only adds
planning behavior. ee classifies each active mode id from that capability
contract: built-in `ask`/`plan` are read-only, `write` is writable, ids listed
in `agents.read_only_modes` are read-only, and every other advertised id is
unclassified and fails closed for trusted writes and terminal until it is
classified. An explicit empty `read_only_modes` is the documented opt-out:
every advertised mode then permits trusted auto-approval. Status prints these
axes as `agent session mode`, `host tool approvals`, `approval alignment`,
`approval classifier`, `remote permission mode`, and `acp configured rules`;
each line names only the axis it controls.

`/trust approval` never answers an agent-owned `session/request_permission` prompt;
`[agents.permissions]` and saved ACP "Always" rules do. The ACP session mode
still decides which tools the agent may attempt.

## Terminal sandbox detail

Prompt-free terminal commands can additionally run inside an OS sandbox.
Linux uses a non-setuid `bwrap`; macOS uses Seatbelt through
`sandbox-exec`. The default mode is `granted`: commands auto-allowed by the
workspace terminal execution grant are sandboxed, user-approved commands
stay on their explicit path, and `mode = "all"` sandboxes every native
terminal request.

```toml
[agents.sandbox]
read = "broad"            # broad | workspace
network = "allow"         # allow | deny
on_unavailable = "prompt" # prompt | deny | warn
write_paths = []

[agents.sandbox.limits]
wall_seconds = 1800

[agents.sandbox.terminal]
mode = "granted"          # off | granted | all
```

The baseline profile reads broadly, writes only inside the workspace plus
granted paths and a per-command temp directory, keeps workspace `.git`
read-only, masks host `/run` and IPC sockets, and allows network by default;
set `network = "deny"` to isolate commands from the network. Sandbox `HOME`,
temp, `GNUPGHOME`, and XDG cache/config/data/state directories point at the
per-command temp tree so tools cannot write host config or read host dotfiles;
host `CARGO_HOME` and `RUSTUP_HOME` are forwarded read-only when present so Rust
toolchains stay usable. Sandboxed
commands use a fresh per-command process (not the reusable persistent shell)
so mounts and temp state cannot leak across calls. Missing, setuid, or
unusable `bwrap` and missing `sandbox-exec` fall back to the approval
prompt by default, deny with `on_unavailable = "deny"`, or run with an
explicit warning when `on_unavailable = "warn"`; there is no silent
unsandboxed run. Remote `serve` headless terminals use the same terminal
policy and fail closed when the backend is unavailable. `ee trust
workspace status` and `ee doctor`
report backend capability and effective policy, including the Ubuntu 23.10+
AppArmor guidance when unprivileged user namespaces are blocked.

ACP v2 agent-process containment lives in the same table:
`[agents.sandbox.agent_process] mode = "workspace-write"` confines the
agent subprocess itself, host-spawned helper processes, and stdio external
MCP servers (writes limited to the workspace, granted agent state/cache
directories, and its temp directory; network remains available for model
calls). ACP v2 commands the agent runs itself inherit that filesystem
containment but are not network-contained. A configured sandbox fails
closed when the backend probe fails: agent launches abort with the probe
detail, and only `on_unavailable = "warn"` starts without containment after
printing a warning. No containment claim is made on that fallback.

The sandbox is terminal/agent-process scoped, not an account boundary. It
does not cover language servers, proc macros, tasks, plugins, the regular
terminal, or commands you run later. Kernel/OS bugs and over-broad grants
remain; use narrow write paths and deny network by default.

## Host-local stores

There is one durable permit store in agent mode: the per-workspace trust
document. Configured `[agents.permissions]` rules are ordinary config, and the
legacy global saved-permission file is imported into the document once.

### Workspace trust document

One owner-only document per canonical workspace identity holds three clearly
separated sections behind a single `schema_version = 1` line:

| Section | Holds | Written by |
|---|---|---|
| `[decision]` | workspace decision + terminal grants | `trust workspace grant/revoke` (decision), `trust terminal grant/revoke` (terminal authority), the first-open prompt, and the in-editor "Always: terminal commands in this workspace" option |
| `[rules]` | persistent rules | in-editor "Allow always" / "Deny for this workspace" |
| `[mcp]` | MCP server grants | `ee agent mcp trust <id>` and the in-editor "Trust MCP server (pinned tools)" option |

Path: `$state/ee/trust/<hex>.toml`. Every read and write goes through one
locked store: an advisory lock file next to the document plus atomic rename,
so concurrent CLI/TUI mutation cannot lose a section. The first access
migrates any pre-unification documents (`workspace-trust/<hex>.toml`,
`mcp-trust/<hex>.toml`, and older rules versions) into the unified file and
removes the legacy paths; a section write never disturbs the other sections,
and corrupt or wrong-identity documents fail closed. The `[rules]` section no
longer stores `workspace_enabled`; the effective gate is derived from
`[decision]`, so revoking the decision withdraws every rule without a second
flag. The document is keyed by the canonical git root, so a subdirectory
launch resolves to the same file.

`$state` resolves as `XDG_STATE_HOME`, else `dirs::state_dir()`, else
`dirs::data_local_dir()`, else `dirs::data_dir()`, joined with `ee/`
(`crates/xi-core-lib/src/paths.rs::user_state_dir`). The in-editor bridge
approval prompts ("Allow always" and "Deny for this workspace") write the
`[rules]` section of the same document the CLI writes, and the terminal
first-use "Always" option writes `[decision]`. There is no second bridge
vocabulary in the UI.

### ACP saved permissions

Agent-owned ACP permission prompts can offer an "Always" option. Selecting it
on a trusted workspace writes a workspace- and agent-scoped allow rule to the
unified trust document under `acp_permission_rules`; the rule is keyed by
workspace identity, agent id, normalized action/resource, and the ACP target
identity version.

- `/trust rules list` shows the rule with `matcher:acp-permission` and its
  agent; `/trust rules revoke <id>` removes it and `/trust rules reset confirm`
  clears it with every other workspace rule.
- Revoking workspace trust makes saved ACP rules inert immediately; ee reloads
  the host permission rules on trust change.
- An undecided or untrusted workspace never offers the "Always" option. Only
  once/session/deny remain.
- Status redacts the rule resource; it never prints command arguments, paths,
  URLs, or secret values.

Earlier ee versions persisted these rules in a global
`$XDG_CONFIG_HOME/ee/agent-permissions.json`. The first load imports that file
once as **disabled** rows with source `legacy-import`, removes the file, and
shows `acp legacy import: N disabled row(s)` in status. A disabled legacy row
grants nothing until the user re-approves it in the workspace.

## What trust is not

- **Not a sandbox.** A grant only skips a prompt; the process still runs with
  your user account. The OS sandbox is the only containment, and it is
  terminal/agent-process scoped, not an account boundary.
- **External ACP agents own their tool execution.** ee brokers their
  `session/request_permission` calls: host-global `[agents.permissions]` rules
  and saved workspace-scoped "Always" decisions are evaluated before the pane
  shows a prompt. ee does not spawn or control the agent's own MCP servers,
  cannot inspect what an agent-owned command does after it runs, and cannot
  enforce a grant on a tool call the agent performs without asking. An ee MCP
  gateway that enforces grants for external agents' MCP servers is future work.
- **Repository configuration cannot create authority.** Profile names, tiers,
  and the built-in manifest are application-owned; a checked-in `.ee.toml` can
  never add commands or tools to a grant. Repository layers may add
  `[agents.permissions]` deny rules only; allow or ask rules from a repository
  layer are ignored with a warning.
