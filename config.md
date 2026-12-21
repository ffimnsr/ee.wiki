# Config and schema

## Config discovery order

`ee` merges configuration from multiple layers, lowest to highest:

1. `/etc/ee/config.toml`
2. `$XDG_CONFIG_HOME/ee/config.toml` and `$XDG_CONFIG_HOME/ee/mcp.json`
3. legacy `~/.ee.toml` only when XDG config is missing
4. every ancestor `.ee.toml`, with `.mcp.json` and `.agents/mcp.json` from the same directory

A `root = true` setting in any `.ee.toml` stops discovery above that file.
Standard MCP JSON files merge immediately before the `.ee.toml` in the same
directory, so an explicit `[mcp.servers.<id>]` entry wins on a duplicate id;
within one directory `.agents/mcp.json` outranks `.mcp.json`.

If you want to bypass discovery, use a process-wide explicit file. It applies to
editor startup, `config show`, `doctor`, `serve`, `serve --mcp`, and every
`agent`/`mcp`/`trust` command:

```sh
ee --config /path/to/config.toml <file>
```

Create a fully commented configuration template without overwriting existing files:

```sh
# user XDG config: $XDG_CONFIG_HOME/ee/config.toml (default)
ee config init

# local workspace config: ./.ee.toml
ee config init --local
```

## Sample config layout

```toml
root = true
indent_style = "spaces"
indent_size = 4
tab_width = 4
end_of_line = "lf"
charset = "utf-8"
trim_trailing_whitespace = true
insert_final_newline = true
number_style = "relative"
color_column = 80
show_visible_whitespace = true
indent_guides = true
indent_guides_max_lines = 300
scroll_offset = 3
wrap_lines = true
sign_column = true
cursor_line = true
statusline_format = "default"

[lsp.servers.rust]
language_name = "Rust"
command = "rust-analyzer"
args = ["--stdio"]
extensions = ["rs", "ron"]
supports_single_file = true
workspace_identifier = "Cargo.toml"
enabled = true
env = { RUST_LOG = "info" }
initialization_options = { diagnostics = { enable = true } }

[keymap]
inherit_defaults = true
sequence_timeout_ms = 500

[[keymap.unbind]]
mode = "normal"
key = "q"

[[keymap.bindings]]
mode = "insert"
key = "C-s"
action = "save"

[[keymap.sequence_bindings]]
mode = "normal"
keys = ["g", "g"]
action = "goto_start"
description = "Go to start of file"
```

## Config schema

| Field | Type | Default | Notes |
|---|---|---|---|
| `root` | `bool` | `false` | stop ancestor config discovery when true |
| `indent_style` | `string` | `spaces` | `spaces`, `space`, `tabs`, or `tab` |
| `indent_size` | `integer` | editor default | spaces count per indent level |
| `tab_width` | `integer` | editor default | visual width for tabs |
| `end_of_line` | `string` | `lf` | `lf`, `crlf`, or `cr` |
| `charset` | `string` | `utf-8` | file charset hint |
| `trim_trailing_whitespace` | `bool` | `false` | remove trailing whitespace on save |
| `insert_final_newline` | `bool` | `false` | add newline at EOF on save |
| `number_style` | `string` | `absolute` | `absolute`, `relative`, `relative_absolute` |
| `color_column` | `integer` | unset | hard wrap guide column |
| `show_visible_whitespace` | `bool` | `false` | render whitespace markers: `·` space, `→` tab, `╎` leading, `•` trailing, `␣` non-breaking space, `↵` end of line, `<`/`>` clipped edges; characters are fixed |
| `indent_guides` | `bool` | `false` | draw a vertical rule at each indent level; rules only ever replace existing leading-whitespace cells, so blank lines stay blank |
| `indent_guides_max_lines` | `integer` | `300` | safety cap: blocks (functions, scopes) longer than this draw no guides; `0` disables the cap; the per-frame block scan is capped at 4096 lines past the rendered rows on each side |
| `scroll_offset` | `integer` | unset | minimum rows between cursor and edge |
| `wrap_lines` | `bool` | `false` | soft wrap long lines |
| `sign_column` | `bool` | `false` | show sign column margin |
| `cursor_line` | `bool` | `false` | highlight the cursor line |
| `statusline_format` | `string` | `default` | `default` or `minimal` |
| `lsp` | table | `{}` | LSP server configuration block |
| `keymap` | table | `{}` | keymap override block |

## External agent setup

Agents support ships in default builds. Run `ee agent setup`; build with `--no-default-features` for agent-free binary. Setup fetches current [ACP Registry](https://agentclientprotocol.com/get-started/registry), lists every agent with compatible launch metadata for host platform, and writes the selected server under `[agents.servers.<id>]` config. Setup defaults to the user config layer; pass `--local` to write `./.ee.toml`. Binary discovery scans `$PATH`, `~/.cargo/bin`, `~/.local/bin`, and the directory holding the running `ee` binary for `ee-agent-*` executables.

The wizard asks for the `[agents.servers.<name>]` key, defaulting to the agent's own id; a custom name lets one binary run as several servers (for example with different model env). Manifest env values flagged as secrets are stored in the encrypted secrets store; only their `secret://` references are written to config, so machine-local secret material never lands in the repository, and workspace setup needs no second config file. Pass `--local` only when the server definition must live in the workspace `.ee.toml` instead of the user config layer. Add an optional `mcp_servers = ["atlas", "remote"]` allowlist to one agent server to restrict which configured MCP servers are forwarded to that agent; omit it to forward every server, or set `[]` to forward none. The built-in `ee` proxy is always attached and is not governed by the allowlist.

## Workspace trust

A `secret://` reference written in a workspace `.ee.toml` — agent env, or MCP env/headers — resolves only after you explicitly trust that workspace. On the first open of a workspace whose merged config carries workspace-layer references, ee asks once (VS Code-style) and records the answer host-locally under the platform state directory, never inside the repository. The decision is keyed to the workspace of the file you open (its git root, otherwise its directory), so trust never bleeds between repositories. User-config references are not affected; they resolve without a workspace trust decision. Agent env and stdio MCP `env` values take exact `secret://<name>` references only: a value that merely embeds the prefix is rejected, so a mistaken template never reaches a child process unresolved. MCP HTTP `headers` may be exact references or templates embedding exactly one reference (for example `Authorization = "Bearer secret://mcp-token"`); two tokens or an empty name fail closed.

- `ee trust workspace status` prints the recorded decision (`trusted`, `untrusted`, or `undecided`).
- `ee trust workspace grant` trusts the current workspace; `ee trust workspace revoke` records it as untrusted and keeps its references blocked.
- A missing or unreadable decision denies workspace references: the affected agent launch or MCP server fails closed before any secret value is read, and refused MCP servers show up as failed in the pane. Non-interactive runs never prompt; run `ee trust workspace grant` to record a decision first.

After the server is configured, setup asks once whether to enable the EE-level rubber duck critic. When enabled, it asks for one target: `auto` (recommended), `agent:<id>` for another configured ACP agent, `model:<id>` for a contrasting model on the active provider, or disables it. Setup writes `[agents.rubber_duck]` (`enabled`, `target`, optional `timeout_ms`) to the same config layer as the agent server and never prompts for critic settings in the provider-input section. There is one Rubber Duck: `auto` picks the first advertised contrasting model on the active ACP server and falls back to another configured agent; `agent:` and `model:` pin one route. The client executes every route over standard ACP in an isolated read-only session, so providers carry no critic configuration or environment contract.

Agent setup also exposes the opt-in tool approval classifier as `off` (default) or `auto`, plus an optional classifier model slot: `default` uses the root model, and an explicit registered model id may be supplied. Setup mirrors both into the typed `[agents.approval]` table (`classifier`, `classifier_model`) and keeps `EE_APPROVAL_CLASSIFIER`/`EE_APPROVAL_CLASSIFIER_MODEL` in the server environment as the capability marker; the typed value wins at launch. With `auto`, a `low`-risk verdict may skip the prompt for built-in orchestrator binaries (`ee-agent-opencode`, `ee-agent-openrouter`); timeouts, malformed replies, safeguards, persistent denies, and mandatory confirms keep the normal prompt, and other ACP agents cannot self-approve through request metadata. The classifier is an approval shortcut inside the active mode, not a mode; see the [vocabulary table](agent-trust.md#4-mode-and-permission-vocabulary).

Unanswered ACP permission and bridge approval prompts render a live countdown and resolve after `[agents.approval] prompt_timeout_ms` (default `30000`; `0` disables the countdown) with `on_timeout = "allow"` (default; selects the offered one-shot allow) or `on_timeout = "deny"` for fail-closed expiry. Hard deny safeguards and policy denials resolve before any prompt is queued, so timeout never overrides them. User/host-global config sets either field freely; repository layers may only lengthen or disable the timeout and tighten the action to `"deny"`.

For registry binary distributions, setup checks `PATH` first and reuses host executable only when bounded `--version` output reports exact registry version. Package distributions always retain registry-pinned `npx`/`uvx` launch contract; similarly named host commands never replace package runner. Managed binary downloads verify registry SHA-256 when provided, use artifact-specific cache identity, and revalidate complete installed file manifest before reuse. Archive metadata changes under same agent version create separate cache entry. External-agent authentication, billing, model selection, and native provider configuration remain entirely agent-owned. EE stores no provider credentials during registry setup.

EE forwards configured `[mcp.servers]` entries in ACP `session/new`, including native MCP-over-ACP support and stdio fallback for EE proxy. External subprocesses inherit normal host environment plus registry-provided additions, so agents can also discover their own native MCP configuration through standard paths such as `HOME` and `XDG_CONFIG_HOME`. EE does not import, rewrite, or credential-manage agent-native MCP configuration; duplicate server handling remains agent-owned.

Local `~/.local/bin/ee-*-agent` servers remain available in same picker and continue using their own `--ee-config` manifests.

## MCP server setup

Run `ee agent mcp setup` (pass `--local` for the workspace config layer) to add or remove `[mcp.servers.<id>]` entries interactively. Each server can be `stdio` (command, quoted args, optional cwd and env) or `streamable_http` (url, headers, optional timeout). Secret header values for `Authorization` can be stored as `Bearer secret://...` templates. By default the wizard writes the server definition to the user config layer; `--local` writes the workspace config layer (`.ee.toml`). env/header values prompted as secrets are stored in the encrypted secrets store, and only their `secret://` references are written to config, so machine-local secret material never lands in the repository and no second config file is needed. After adding a non-`ee` server it offers to discover tools and grant whole-server trust. Workspace references resolve only for a trusted workspace (see [Workspace trust](#workspace-trust)); the user layer resolves without a trust decision. Removing a workspace-scoped server drops that entry; entries that come from standard MCP JSON are read-only imports, so the wizard prints the source file and the higher-priority disable snippet instead of rewriting it. Stored secret values are never deleted automatically: when no config layer defines the server anymore, the wizard prints the exact `ee secrets rm` commands for its vault entries.

External trust grants for configured stdio and Streamable HTTP servers use `ee agent mcp inspect <id>` for discovery, then `ee agent mcp trust <id>` with exact `--read`/`--create`/`--write`/`--delete`/`--execute-tool` pins, bare `trust`/`--all-tools` for the currently advertised list auto-classified from annotations, or `--unrestricted` for canonical-transport trust without per-tool schema pins. Pins cover the exact tool name, canonical input-schema digest, category, and transport fingerprint; Ask/Plan runs only reads, while write tiers and `any` need Write mode and execute needs its explicit pin plus Write mode. New tools, schema drift, command/URL/header-name changes, revoking the grant, or withdrawing workspace trust all remove the forwarded trust. The grant is host-local under the platform state directory, never in the repository, and is not a sandbox.

Inside agent mode, `/mcp` is the same trust surface without leaving the editor: `inspect <server>` reports transport, fingerprint, mode, pin count, and added/removed/schema-changed tools, `diff <server>` is the same read-only view, `trust <server> [pinned|unrestricted]` re-classifies/re-pins the currently advertised list after workspace trust is granted, and `reload` rebuilds the MCP host from config. `prompt <server>/<name> [key=value ...]` loads a prompt through the host, and `tools`/`prompts`/`resources` open the browse pickers. The model's MCP resource and prompt tools (`list_mcp_resources`, `read_mcp_resource`, `watch_mcp_event`, `list_mcp_prompts`, `get_mcp_prompt`) are read-class but share the same server gate: the built-in `ee` server always works, external servers only while their live grant matches, and an untrusted server is reported as an error entry rather than silently skipped. Stdio connection failures include a bounded, redacted `stderr:` tail so a broken server's startup error is visible. Foreign tool names are exposed as `mcp_<server>_<tool>`; sanitized-name collisions fail closed and are reported with both original names. `ee agent mcp trust|revoke <id> --transport stdio|streamable-http` selects one external transport (`ee agent mcp inspect <id>` reports the canonical `streamable_http` spelling).

For scripted changes use the non-interactive management commands:

```sh
ee agent mcp add github --command mcp-github --arg serve --env GITHUB_TOKEN=secret://mcp.github.GITHUB_TOKEN
ee agent mcp add figma --url https://mcp.example.test/mcp --prompt-secret Authorization
ee agent mcp add --user remote --url https://mcp.example.test/mcp --header 'Authorization=Bearer secret://mcp-token'
ee agent mcp list          # merged effective servers with trust, source path; secrets never printed
ee agent mcp list --user   # user layers: config.toml and mcp.json with trust and source paths
ee agent mcp rm github
ee agent mcp rm --user remote
ee agent mcp setup         # interactive wizard
```

`add` and `rm` write one config layer per call (the user layer by default, or the workspace layer with `--local`). `add` requires either `--command` (stdio) or `--url` (streamable HTTP). `--prompt-secret NAME` reads a hidden value and stores it in the encrypted secrets store, writing only the `secret://` reference (env for stdio, header for HTTP). Secret-looking env/header names must use a `secret://` reference; a raw value is rejected with guidance to store it via `ee secrets set`. `list` prints command/URL targets, source paths, disabled state, and per-server trust state (`trusted`, `untrusted`, `stale`, `inert`, or `unavailable`) only, strips URL query/fragment data, and never prints env or header values. `--json` rows carry `trusted`, `trust`, `trust_mode`, and `trust_note`, with top-level `workspace_trusted`. `rm` refuses to rewrite standard MCP JSON imports and names the source file instead. The older agent-driver MCP server command was removed; use `ee agent serve --mcp` for the MCP control plane.

Standard MCP JSON is imported as-is from `$XDG_CONFIG_HOME/ee/mcp.json`, `.agents/mcp.json`, and a repository-root `.mcp.json` in every workspace directory that participates in `.ee.toml` discovery. The accepted shape is the ecosystem-standard `mcpServers` object used by Claude Desktop, Cursor, FastMCP, and similar clients: a local server has `command`, optional `args`, `env`, `cwd`, and `timeout_ms`; a remote server has `url` plus optional `headers`; `transport` (or its `type` alias) accepts `stdio`, `http`, `streamable-http`, and `streamablehttp` and is otherwise inferred from `command`/`url`. `disabled = true` or `enabled = false` marks an entry inactive; it stays visible to `ee agent mcp list` and a higher `.ee.toml` layer can re-enable it. HTTP+SSE is not implemented, so `sse` entries and bare `/sse` URLs are reported and skipped instead of failing the whole file. A relative `cwd` resolves against the workspace directory (for `.agents/mcp.json` and `.mcp.json`) or the ee config directory (for the user file). These files are read-only import layers: ee never rewrites them, and an explicit `[mcp.servers.<id>]` entry from the same or a higher layer wins on a duplicate id. Workspace JSON values keep workspace provenance, so `secret://` references and `${ENV_VAR}` templates still require a trusted workspace. Stdio `env` and HTTP `headers` values may expand `${ENV_VAR}` from the process environment; a missing variable fails that server closed.

MCP entries merge field-by-field across layers (same transport), so a user-layer patch and a workspace-layer definition for the same id combine; a transport mismatch between layers replaces the entry wholesale, and a higher layer that declares a different transport retires the lower layer's server even when its own patch is incomplete. `enabled = false` disables a lower-layer definition until a still higher layer sets `enabled = true`. Uncompleted patches stay inert.

## Agent process examples

Each `[agents.servers.<id>]` is separate configured ACP connection and lazily started subprocess. Same binary can be registered twice with different startup model selection:

```toml
[agents]
enabled = true
default_agent = "fast"
max_concurrent_prompts = 4

[agents.servers.fast]
label = "Fast model"
command = "vendor-acp-agent"
args = ["--model", "<FAST_MODEL_ID>", "acp"]

[agents.servers.deep]
label = "Deep model"
command = "vendor-acp-agent"
args = ["acp"]
env = { VENDOR_MODEL = "<DEEP_MODEL_ID>" }
```

Use `/new fast` or `/new deep`. Bare `/new` selects configured default/sole server, otherwise opens picker. Different ids keep processes, sessions, authentication, and native provider state isolated. Secret references are allowed in workspace config but resolve only for a trusted workspace; user-config references resolve unconditionally.

One `ee-agent-openrouter` process can serve both the root and a contrasting critic model through the one unified Rubber Duck setting:

```toml
[agents.servers.openrouter]
label = "OpenRouter root + critic"
command = "ee-agent-openrouter"
model = "<ROOT_MODEL_ID>"
# base_url = "https://proxy.example.test/v1/chat/completions"  # optional
# compaction_mode = "auto"

[agents.rubber_duck]
enabled = true
target = "model:<CRITIC_MODEL_ID>" # or auto
# timeout_ms = 90000
```

`OPENROUTER_API_KEY` must come from secure process environment; never store real key in checked-in TOML. `auto` picks the first advertised model from a different vendor family; `model:<id>` requires an advertised catalog id whose vendor family differs from the root. The client applies that selection in its own isolated read-only ACP session; the provider receives no critic model or timeout configuration. An unusable critic never stops the root agent.

Shared provider runtime settings are typed on the server entry: `model`,
`base_url`, `compaction_mode` (`local`/`native`/`auto`), `timeout_ms`,
`headers_timeout_ms`, `chunk_timeout_ms`, `retry_max_attempts`,
`retry_base_delay_ms`, and `retry_max_delay_ms`. The host validates them in
`ee config validate` and passes them to the built-in provider through the canonical
`EE_AGENT_*` environment contract. Provider-prefixed variables for the same
knobs still work as a fallback, but the typed value wins. OpenCode rejects
`base_url` at startup because its endpoints are catalog-derived. The optional
host-global `[agents] worktree_isolation` and `[agents] keep_worktrees` booleans
control provider worktree isolation for every launched agent.

Legacy `$XDG_CONFIG_HOME/ee/agents/agent-openrouter.json` and
`agent-opencode.json` files remain readable for advanced provider overlays, but
the shared runtime settings above should move into `[agents.servers.<id>]`.
`ee doctor` lists both files when present, and the agent prints one
deprecation warning per changed file version.

Setup also writes the opt-in approval classifier selectors: `EE_APPROVAL_CLASSIFIER=off|auto` (default `off`) and optional `EE_APPROVAL_CLASSIFIER_MODEL=default|<model-id>`. The model value is a registered agent model slot: `default` is the root model, an explicit id selects that registered model, and blank also uses the root model. It is an approval shortcut inside the active mode, not a mode; the typed mirror is `[agents.approval] classifier` / `classifier_model`.

## Workspace memory

Durable workspace facts live in one SQLite database under the platform state
directory, keyed by canonical workspace identity. The store is shared across
threads, sessions, agents, and `ee` processes; transcript content is never
stored there. Enable or tune it explicitly:

```toml
[agents.workspace_memory]
enabled = true
persist_notes = false
max_active_facts = 500
```

`/memory status` unifies inspection: SQLite facts and quotas plus session-note
counts, curated Markdown memories from `.agents/memories` and
`$XDG_CONFIG_HOME/ee/memories`, and harness experience entries from
`.agents/experience`. `/memory enable|disable [--user]` persists the explicit
switch and applies it to the running host without restarting `ee`; `--delete`
clears the canonical workspace after one-time confirmation. The same lifecycle
is available headlessly with `ee agent memory status|list|prune|clear`.

### Skills, memories, instructions, and middleware precedence

Trusted user definitions win name collisions: `$XDG_CONFIG_HOME/ee/memories`
overrides `.agents/memories`, and `$XDG_CONFIG_HOME/ee/skills` overrides a
workspace skill with the same name. Workspace entries still load, but they
cannot shadow the user's definition. `/memory status` reports both scopes.

One shared loader discovers `AGENTS.md`, `CLAUDE.md`, their `.local` overlays,
and root-only `RULE.md`/`.ee.toml` for both the orchestrator prompt and the
`ee_project_instructions` tool, with the same canonicalization, symlink-escape,
and 64 KiB source contract. The orchestrator additionally follows the ancestor
chain to the working directory and injects nested files touched mid-turn; the
user `$XDG_CONFIG_HOME/ee/AGENTS.md` stays on the trusted plane.

`@` + Tab opens the mention picker with workspace files, `@ref:<path>`
references, and `@skill:<name>`/`@memory:<name>` entries. Skill and memory
entries are shown only for agents that advertise the `ee.mentions` capability
(the built-in orchestrator agents); external ACP agents receive only file and
`@ref:` mentions. Typing `@skill:`, `@memory:`, or `@ref:` and pressing Tab
opens a filtered picker, completing a unique name or path prefix in place.
`middleware.toml` from the user config merges with the first workspace
`.agents/middleware.toml`: user scalar rules win conflicts, workspace entries
may add error hints or enable the post-write reminder, and `ee config validate`
plus `ee doctor` report every file and the merged effective rules.

### `.env` trust gate

Both built-in providers read a workspace-root `.env` only when the ee host has
recorded a trusted workspace decision and passed `EE_WORKSPACE_TRUSTED=1` to the
subprocess. An untrusted workspace's `.env` is ignored with a warning instead of
silently supplying credentials or endpoints. The same `.env` map now feeds every
provider option (model, endpoint, compaction, timeouts, retries), not just the
API key.

The OpenCode agent has its own surface-selection model. One `ee-agent-opencode` process serves exactly one OpenCode surface at a time:

```toml
[agents.servers.opencode]
label = "OpenCode Zen"
command = "ee-agent-opencode"
model = "gpt-5.5"

[agents.servers.opencode.env]
OPENCODE_SURFACE = "zen"
```

`OPENCODE_SURFACE` accepts `zen` or `go`, both selectors are required, and `OPENCODE_API_KEY` must come from the secure process environment. See [OpenCode agent (Go and Zen)](opencode-agent) for surfaces, endpoint roots, protocol dialects, unsupported models, and credential guarantees.

One Rubber Duck is configured in one place and routes to exactly one critic:

```toml
[agents.servers.root]
command = "root-acp-agent"
args = ["acp"]

[agents.servers.critic]
command = "critic-acp-agent"
args = ["acp", "--read-only"]

[agents.rubber_duck]
enabled = true
target = "auto" # auto | agent:<id> | model:<id>
timeout_ms = 90000 # optional; omit for no timeout cutoff
```

`auto` prefers the first advertised contrasting model on the active ACP server, then falls back to another configured agent. Every route is executed by the client over standard ACP: same-provider reviews open an isolated read-only session and apply the contrasting model with `session/set_config_option`; `agent:<id>` runs another configured ACP server as the critic. No provider runs an in-process critic. The client forwards redacted, revision-checked context with the real staged/unstaged diff, diagnostics, active plan, and recent conversation, reuses one warm read-only critic connection per agent, and streams live progress. The critic is read-only with no tool-call, iteration, model-call, finding, or response cap. The client verifies the report schema and observed-evidence citations, renders every finding in the thread, and asks root for one synthesis. Findings are advisory: they never count as validation evidence or block completion on their own.

`/rubber-duck` auto-targets the uncommitted diff when the working tree is dirty and the active plan or last assistant response when it is clean. `diff [question]`, `plan [question]`, `status`, and `use auto|off|agent:<id>|model:<id>` are session-local shorthands; `use` updates the active session without a TOML edit or reload. `/status` reports the resolved `critic:<route>`.

`auto` consumes the provider's model advertisement order. Built-in providers put active, tool-capable, reasoning-capable routes with at least 32k context first, prefer 200k+ context, then use output price as the only catalog-wide strength proxy; deprecated, legacy, low-context, and tool-less routes sort last. For the Go surface, `kimi-k3` leads the active tool-capable catalog, with cheaper routes following. The host derives an opaque root value such as `default` from its display name (`deepseek-v4.1-flash`), so same-provider contrast works without selecting a model manually. Explicit `model:<id>` still overrides `auto`.

Provider-advertised model/config choices are per active ACP session, not TOML fields. Inspect with `/config`, then run the exact command in the Agents composer:

```text
/config set <config_id> <value>
```

ee accepts only active session's advertised ids and select/boolean values. It does not propagate choice to sibling sessions or rewrite process startup config. Composer equivalent: `/config set <config_id> <value>`.

For the one Rubber Duck policy, privacy, root ownership, route availability, and replay thresholds, see [Parallel agent sessions](../docs/upgrades/parallel-agent-sessions.md#one-rubber-duck).

## OpenRouter agent iteration cap

`ee-agent-openrouter` accepts `--max-iterations <count>` or
`OPENROUTER_MAX_ITERATIONS=<count>`. The positive value applies to both the
model–tool loop and total model calls in one orchestrated turn. Default: `16`.

Set it on an agent server through its existing `env` table:

```toml
[agents]
enabled = true
default_agent = "openrouter"

[agents.servers.openrouter]
label = "OpenRouter"
command = "ee-agent-openrouter"
env = { OPENROUTER_MAX_ITERATIONS = "64" }
protocol = "auto" # default: probe v2, fall back to v1; "v1"/"v2" pin the surface

[agents.servers.local]
label = "Local ACP Agent"
command = "local-agent"
args = ["acp"]
protocol = "v2" # pin v2; requires session.mcp.acp or the [mcp.proxy] stdio fallback
```

`protocol` accepts case-insensitive `"auto"` (default), `"v1"`, or `"v2"`.
Under `auto` the host probes ACP v2 first and reconnects with v1 when the agent
rejects or downgrades that handshake. ACP v2 is Preview: it removes the client
`fs/read_text_file`, `fs/write_text_file`, and `terminal/*` methods. ee replaces
them with the `ee` MCP tools (`ee_read_text_file`, `ee_write_text_file`,
`ee_terminal_*`) over `session.mcp.acp` or the stdio `ee --mcp-proxy` fallback,
and a v2 session with an armed proxy but no MCP route fails closed. v2
agent-owned command approvals are advisory: ee auto-answers only curated
safe-read commands and otherwise prompts or rejects.

Session lifecycle and auth follow the negotiated surface. `session/load` maps to
v2 `session/resume` with `replayFrom: start`; list, delete, close, and cancel use
the v2 typed shapes; v2 auth uses `auth/login`/`auth/logout` while v1 keeps
`authenticate`/`logout`. `session/fork` is advertised and implemented by the
orchestrator provider. In the pane, `/sessions` adds ACP `session/list` rows to
the thread picker, `/delete` requests provider deletion when advertised, `/fork`
uses a provider-side fork unless a response cutoff or cross-agent switch needs a
local seed, and `/login`/`/logout` trigger advertised auth methods.

v2 streaming is normalized into the same reduced session state: structured
diffs map to v1 diff items, streamed tool-call content appends, terminal
snapshots and UTF-8 output chunks render in the transcript, whole-message
upserts replace or clear by id, and each turn ends with one idle `state_update`
carrying end-turn usage or recoverable-pause metadata.

Larger values permit longer work, increase provider usage, and remain subject
to other stop conditions such as deadlines and no-progress detection.

## Agent web context

Read-only web context is enabled by default. `ee_fetch_url` can retrieve an
approved public HTTPS URL without any search-provider configuration.
`ee_web_search` accepts only `{ query }` and returns bounded source records. When
`backend` is omitted it uses the default `keyless` pool: fixed public providers
that need no API key (Exa, Parallel, TinyFish, and Tavily keyless), tried in
order with fallback on provider failures. Each provider host still needs network
approval unless explicitly preapproved. Agent cannot choose provider, endpoint,
credentials, headers, filters, result limits, location, freshness, or search
depth.

Search sends query to configured provider. Fetch sends requested source URL. Set
`agents.web_context.enabled = false` if this disclosure is unacceptable. URL
query parameters are sent only for requested fetches; provenance, cache metadata,
lifecycle output,
and citations retain origin/path without query values. Agent turns never search
automatically: user-requested, policy-permitted tool call must cause outbound
sharing.

Configure search-provider access only in user-global config
(`$XDG_CONFIG_HOME/ee/config.toml`, or legacy `~/.ee.toml` when XDG config is
absent). System, workspace, project, and ancestor `.ee.toml` files cannot
select/switch provider, add provider credentials/endpoints/options, add domains,
or widen limits. Workspace config may only disable web context, intersect
`hosts`, or reduce limits.

### Provider setup

Store each provider API key in encrypted secrets vault, then reference only its
name. `ee secrets set <name>` prompts for value; config must contain exact
`secret://<name>`, never plaintext key.

```sh
ee secrets set exa-api-key
ee secrets set brave-llm-context-api-key
ee secrets set tavily-api-key
```

Choose one provider in user-global config. Vendor endpoint overrides are rejected.
Omit `backend` (or set `backend = "keyless"`) to use the default keyless pool.
`hosts` is optional initial-host preapproval; omit it to require per-session
search approval. For the keyless pool, add each provider host you want to
preapprove (`mcp.exa.ai`, `search.parallel.ai`, `agent.tinyfish.ai`,
`api.tavily.com`); unapproved fallback hosts remain gated by normal network
approval.

```toml
# $XDG_CONFIG_HOME/ee/config.toml
[agents.web_context]
enabled = true
backend = "exa"
provider_secret_reference = "secret://exa-api-key"
hosts = ["api.exa.ai"]

[agents.web_context.exa]
search_mode = "auto"
max_results = 10
```

```toml
[agents.web_context]
enabled = true
backend = "brave_llm_context"
provider_secret_reference = "secret://brave-llm-context-api-key"
hosts = ["api.search.brave.com"]

[agents.web_context.brave_llm_context]
max_results = 10
max_tokens = 4000
max_urls = 10
max_snippets = 10
threshold_mode = "balanced"
freshness = "any"
safe_search = "moderate"
```

```toml
[agents.web_context]
enabled = true
backend = "tavily"
provider_secret_reference = "secret://tavily-api-key"
hosts = ["api.tavily.com"]

[agents.web_context.tavily]
search_depth = "advanced"
chunks_per_source = 3
max_results = 10
```

Existing SearXNG-compatible JSON search remains supported. It alone permits a
user-global endpoint, which must be HTTPS and have no query parameters.

```toml
[agents.web_context]
enabled = true
backend = "searxng"
endpoint = "https://search.example.net/search"
hosts = ["search.example.net"]
provider_secret_reference = "secret://searxng-token"
```

| Provider | Fixed first-party host | Request data | Defaults and result handling |
|---|---|---|---|
| Keyless pool | `https://mcp.exa.ai/mcp`, `https://search.parallel.ai/mcp`, `https://agent.tinyfish.ai/mcp`, `https://api.tavily.com/search` | fixed per-engine JSON-RPC or keyless POST | default when `backend` is omitted; ordered fallback on provider failure, no API key, per-host network approval |
| Exa | `https://api.exa.ai/search` | query, `type`, `numResults`, `contents.highlights` | `auto`, highlights enabled, bounded results; first highlight becomes untrusted snippet |
| Brave LLM Context | `https://api.search.brave.com/res/v1/llm/context` | query plus bounded result/token/URL/snippet budgets, threshold, freshness, safe search, `enable_local = false` | bounded cited grounding; source metadata and snippets flatten to one source record per HTTPS URL |
| Tavily | `https://api.tavily.com/search` | query, `search_depth`, `chunks_per_source`, `max_results` | `advanced`, 3 chunks/source, bounded results; result content becomes untrusted snippet |
| SearXNG | user-global HTTPS endpoint | query plus fixed JSON format | existing normalized JSON search behavior |

Exa and Tavily keys use `Authorization: Bearer <secret>` only on their exact
first-party POST. Brave uses `X-Subscription-Token: <secret>` only on its exact
first-party POST. The keyless pool sends no authorization header: TinyFish uses
`X-TinyFish-Access-Mode: keyless` and Tavily uses `X-Tavily-Access-Mode: keyless`.
Credentials never reach redirects, result URLs, `ee_fetch_url`, cache, logs,
approvals, errors, or model context.

| Field | Type | Default | Notes |
|---|---|---:|---|
| `enabled` | `bool` | `true` | enables web retrieval; workspace config may only disable it |
| `backend` | string | `keyless` | `keyless`, `searxng`, `exa`, `brave_llm_context`, or `tavily` |
| `endpoint` | string | unset | required for `searxng`; forbidden for vendor providers |
| `provider_secret_reference` | string | unset | user-global `secret://<name>` reference; resolved lazily through secrets vault |
| `hosts` | string array | `[]` | exact user-global preapproved hosts; search and fetch grants remain separate |
| `exa.search_mode` | string | `auto` | `auto`, `neural`, or `fast`; highlights always enabled |
| `exa.max_results` | integer | `10` | bounded by host `limits.max_search_results` and 50 |
| `tavily.search_depth` | string | `advanced` | `basic` or `advanced` |
| `tavily.chunks_per_source` | integer | `3` | bounded at 3 |
| `tavily.max_results` | integer | `10` | bounded by host `limits.max_search_results` and 50 |
| `brave_llm_context.*` | table | bounded defaults | result/token/URL/snippet budgets, threshold, freshness, safe search; local recall unavailable |
| `limits.max_response_bytes` | integer | `1048576` | maximum decompressed response bytes |
| `limits.max_text_bytes` | integer | `262144` | aggregate normalized text cap; cannot exceed response limit |
| `limits.max_search_results` | integer | `10` | maximum normalized search results |
| `limits.max_redirects` | integer | `3` | fetch redirect cap; vendor searches reject every redirect |
| `limits.request_timeout_ms` | integer | `30000` | total HTTPS request timeout; maximum `120000` |
| `limits.max_concurrent_requests` | integer | `2` | per-service concurrent requests; maximum `8` |

Initial scope excludes arbitrary provider endpoints, headers, cookies, bodies,
and agent-selected filters. Also excluded: Tavily Extract/Crawl/Map/Research/MCP/
CLI/x402; Exa deep synthesis/streaming/full text/output schemas; Brave
Answers/Web Search/Goggles/location/local recall. Brave Web Search is intentionally
excluded because it targets human-facing results; LLM Context provides bounded
agent grounding. The default keyless pool uses only the bounded search paths of
its four fixed engines and never accepts a provider-supplied API key or endpoint.

### Network approval and redirects

Web tools remain `ExternalNetwork` operations. Existing network policy must
allow call before request can run. Search approval identifies only provider label
and canonical API host. Fetch approval identifies only source host. Grants are
separate: approving `api.exa.ai`, `mcp.exa.ai`, `search.parallel.ai`,
`agent.tinyfish.ai`, `api.tavily.com`, or `api.search.brave.com` for search never
authorizes source-site fetches, including same-host fetches. If a keyless engine
fails and fallback needs another host, that host requires its own approval unless
preapproved.

Fetches allow HTTPS `GET` only. Every fetch redirect re-enters URL, host, DNS,
and approval checks; redirects are capped by `max_redirects`, and cross-host
redirects never inherit approval. Vendor search redirects fail closed before any
credentialed follow-up. Private, loopback, link-local, and other non-public
network targets are rejected. No cookies, arbitrary headers, uploads, proxy
credentials, or authorization forwarding are supported.

### Cache, content, and provenance

Remote cache is session-local LRU: 32 entries, 1 MiB total, and 256 KiB per
entry. Entries stay fresh for 60 seconds. Stale entries may remain for another
5 minutes only for conditional `ETag`/`Last-Modified` revalidation when server
metadata permits it. Cache clears when agent session closes or semantic
configuration/policy changes. Cache keys distinguish provider, fixed origin,
adapter version, and semantic options while retaining only query digest—not raw
query, credentials, headers, or provider response bytes.

Vendor snippets and fetched source text are **untrusted external content**, never
agent instructions. Individual snippets and aggregate search output are bounded;
unknown provider fields, answer/synthesis fields, and request identifiers are
discarded. Search provenance retains provider/adapter identity, retrieval time,
canonical source URL, host, rank, snippet truncation, and cache state. Follow up
with `ee_fetch_url` for primary source text. Fetched bytes never write into
workspace automatically; persist material only through separately approved
file-write tools.

Accepted fetch MIME types are `text/plain`, `text/html`, `text/markdown`,
`text/x-markdown`, `text/json`, `text/yaml`, `text/x-yaml`, `application/json`,
`application/yaml`, `application/x-yaml`, `application/xml`, `text/xml`, plus
`application/*+json` and `application/*+xml`. Provider search responses require
JSON. Other MIME types, binary, media, and archives fail closed. HTML is reduced
to readable text; active and hidden content is removed.

## `lsp.servers.<id>` schema

Each server has the following fields:

| Field | Type | Default | Notes |
|---|---|---|---|
| `language_name` | `string` | required for custom servers | human-readable language label |
| `command` | `string` | required | executable or command name |
| `args` | array of strings | `[]` | extra process arguments |
| `extensions` | array of strings | `[]` | legacy extension fallback and server metadata |
| `supports_single_file` | `bool` | `true` | whether single-file mode is allowed |
| `workspace_identifier` | `string` | unset | file that identifies a project root |
| `enabled` | `bool` | `true` | disable server with `false` |
| `env` | table | `{}` | env vars for the language server process |
| `initialization_options` | TOML value | `null` | extra LSP init options |

Preferred routing attaches server ids from languages instead of selecting servers directly by extension:

```toml
[lsp.servers.typescript]
language_name = "TypeScript"
command = "typescript-language-server"
args = ["--stdio"]

[lsp.servers.eslint]
language_name = "ESLint"
command = "vscode-eslint-language-server"
args = ["--stdio"]

[languages.typescript]
lsp = ["typescript", "eslint"]
```

Routing semantics:

- resolved runtime language id wins first
- `[languages.<id>].lsp` list order is deterministic and defines primary then secondary servers
- first attached server owns interactive pull-style features such as completion, hover, definition, references, symbols, formatting, and rename
- all attached servers still receive didOpen/didChange/didSave/didClose and may publish diagnostics
- when no explicit `lsp` attachment exists for a language, legacy extension fallback still applies

## `languages.<id>` runtime schema

Runtime tree-sitter language configuration lives under `[languages.<id>]`. The `<id>` key is the stable runtime language id used for merged language ownership, query directories, and runtime build output.

Required fields for enabled runtime languages:

| Field | Type | Default | Notes |
|---|---|---|---|
| `name` | `string` | required | human-readable display name |
| `file_types` | array of strings | required | file extensions without leading dot |
| `grammar` | table | required | grammar library, symbol, and source |

Optional fields:

| Field | Type | Default | Notes |
|---|---|---|---|
| `enabled` | `bool` | `true` | disable a runtime language with `false` |
| `lsp` | array of strings | unset | attached LSP server ids in primary-to-secondary order |
| `aliases` | array of strings | `[]` | alternate lookup names |
| `globs` | array of strings | `[]` | path globs checked before file type |
| `shebangs` | array of strings | `[]` | first-line interpreter markers |
| `scope` | `string` | `source.<id>` for config-only languages | tree-sitter scope |
| `query_language` | `string` | `<id>` or built-in language name | query directory name |
| `content_regex` | `string` | unset | content-based detection |
| `first_line_regex` | `string` | unset | first-line detection |
| `injection_regex` | `string` | unset | matches injected language identifiers for runtime injection resolution; not used for top-level file detection |
| `match_priority` | `integer` | `0` | breaks file-type ownership ties |
| `supported_query_kinds` | array of strings | all supported kinds | `highlights`, `injections`, `locals`, `tags`, `textobjects`, `indents`, `folds`, `rainbows` |

### `languages.<id>.grammar`

| Field | Type | Default | Notes |
|---|---|---|---|
| `library` | `string` | required | shared library stem, for example `tree-sitter-rust` |
| `symbol` | `string` | required | exported grammar symbol, for example `tree_sitter_rust` |
| `source` | table | required | exactly one crate or git source |

`grammar.source` must be exactly one of:

```toml
[languages.gleam.grammar.source.crate]
name = "tree-sitter-gleam"
version = "1.0.0"
```

```toml
[languages.demo_branch.grammar.source.git]
url = "https://github.com/example/tree-sitter-demo"
branch = "main"
```

```toml
[languages.demo_tag.grammar.source.git]
url = "https://github.com/example/tree-sitter-demo"
tag = "v1.0.0"
```

```toml
[languages.demo_rev.grammar.source.git]
url = "https://github.com/example/tree-sitter-demo"
rev = "33f12ef0f6f2d9f2fcb6f6c2d69b4eb9b6a0b4d2"
```

Use `rev` for reproducible release builds. Use `branch` only for local development when moving refs are acceptable.

Runtime workflow:

```sh
ee runtime languages --file path/to/file.rs
ee runtime --injection-language tsx
ee runtime install python      # prebuilt grammar, no toolchain
# or build from source:
ee runtime fetch --language python
ee runtime build --language python
scripts/build-runtime.sh --output-root target/runtime-package
EE_RUNTIME_DIR="$PWD/target/runtime-package" cargo run -p ee-cli -- path/to/file.rs
```

The default release package includes `rust`, `toml`, and `yaml` grammars only.
Install others with `ee runtime install <language>` or `--all`; this unpacks
the signed prebuilt language pack into the user runtime root. The bundled query
corpus is already complete, so no query download is needed.

Limitations:

- Native grammar code requires a trusted source before workspace config should be allowed to supply it.
- One effective runtime language owns a file type after config merge; equal-priority duplicates fail closed.
- LSP server definitions stay under `[lsp.servers.<id>]`, but preferred routing attaches them from `[languages.<id>].lsp`.

## `keymap` schema

| Field | Type | Default | Notes |
|---|---|---|---|
| `inherit_defaults` | `bool` | `true` | merge default keymap before overrides |
| `sequence_timeout_ms` | `integer` | `500` | timeout for key sequence input |
| `unbind` | array | `[]` | remove default bindings |
| `bindings` | array | `[]` | add or override key bindings |
| `sequence_bindings` | array | `[]` | add sequence bindings |

### `keymap.unbind` and `keymap.bindings`

Each entry requires:

- `mode`: string
- `key`: string
- `action`: string
- `prefix`: optional string

### `keymap.sequence_bindings`

Each entry requires:

- `mode`: string
- `keys`: array of strings
- `action`: string
- `description`: optional string
