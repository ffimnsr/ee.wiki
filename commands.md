# Commands

## Basic usage

Open files:

```sh
ee path/to/file.txt
```

Open or create a file:

```sh
ee new-file.rs
```

## Utility commands

`ee` also exposes non-editor utility commands under `do`.

### `ee do doctor`

Show config search precedence and diagnostics for the current working directory.

```sh
ee do doctor
```

### `ee do runtime`

Inspect runtime grammar/query resolution and build runtime assets.

```sh
ee do runtime --file path/to/file.rs
```

Inspect effective merged runtime languages after layered config merge:

```sh
ee do runtime languages --file path/to/file.rs
```

Alias for same merged language listing:

```sh
ee do language list --dir path/to/project
```

Listing includes merged config plus fetch/build health. It reports whether staged grammar sources were fetched, whether grammar library loads successfully, and query load summary for each language.

Resolve injected language identifiers through `injection_regex`:

```sh
ee do runtime --injection-language tsx
```

Build runtime assets:

```sh
ee do runtime build --all
```

Fetch runtime grammar sources:

```sh
ee do runtime fetch --all
```

Typical runtime workflow:

```sh
# Default package (rust, toml, yaml)
scripts/build-runtime.sh --output-root target/runtime-package

# Full grammar set
ee do runtime fetch --all
ee do runtime build --all

# Install a prebuilt grammar from the release language pack
# (no compiler, cargo, or git required)
ee do runtime install python
ee do runtime install --all

EE_RUNTIME_DIR="$PWD/target/runtime-package" cargo run -p ee-cli -- path/to/file.rs
```

The default release runtime ships `rust`, `toml`, and `yaml` only; see
`scripts/runtime-default-languages.txt`. Other languages come from the
checksum-verified `ee-language-pack-<version>-<target>.tar.gz` release asset via
`ee do runtime install <language>`, or build from source with
`ee do runtime fetch/build --language <language>`.

Runtime language definitions come from merged `[languages.<id>]` config. Git grammar sources support `branch`, `tag`, or `rev`; prefer `rev` for reproducible runtime builds. Workspace runtime grammar config should only be trusted when the workspace itself is trusted, because grammar builds execute native code.

### `ee do file`

File utilities for fast diagnostics and inspection.

- `ee do file line-check <FILE>`: count line-feed bytes like `wc -l`
- `ee do file head -n <LINES> <FILE>`: print first lines like `head`
- `ee do file tail -n <LINES> <FILE>`: print last lines like `tail`

Example:

```sh
ee do file line-check samples/sample.txt

ee do file head -n 20 samples/sample.txt

ee do file tail -n 20 samples/sample.txt
```

### `ee do validate`

Validate TOML config syntax and values.

```sh
ee do validate --config ~/.config/ee/config.toml
```

Without `--config`, `ee` validates all discovered config layers.

### `ee do completions`

Generate a shell completion script for the selected shell.

```sh
ee do completions bash
```

Supported shells include `bash`, `zsh`, `fish`, `powershell`, and `elvish`.

## Agent mode

Agents ship in default builds. The full trust story — workspace trust, authority
grants, runtime checks, and host-local stores — is documented once in
[agent-trust.md](agent-trust.md); agent and MCP configuration lives in
[config.md](config.md).

### `ee do agent shell`

Launch the editor directly into the agents TUI.

### `ee do agent setup`

Discover and configure an installed ACP agent server. Same wizard as
`ee do config setup agent`; `--user` writes the user config layer instead of
the workspace layer.

### `ee do trust`

One unified status across every host-local trust store: workspace decision,
terminal grants, safe-read profiles, MCP grants (with a stale-config flag),
sandbox backend and policy, approval classifier, and read-only modes — each
line followed by the exact command that changes it. Bare `ee do trust` and
`ee do trust status` are the same command.

```sh
ee do trust
```

### `ee do trust workspace|terminal|mcp`

Manage host-local workspace, terminal, and MCP trust grants. Semantics per
grant live in [agent-trust.md](agent-trust.md).

```sh
ee do trust workspace status
# trust the workspace; --execute/--unrestricted add terminal opt-ins
ee do trust workspace grant
ee do trust workspace revoke            # --execute removes only terminal

ee do trust terminal grant               # prompt-free simple commands
ee do trust terminal grant --unrestricted
ee do trust terminal revoke

# built-in ee MCP server manifest grant; --execute/--unrestricted add terminal
ee do trust mcp grant --server ee

# external servers: discover, then pin exact tools or the whole advertised list
ee do trust mcp tools --server <id>
ee do trust mcp grant --server <id> --read a --create b
ee do trust mcp grant --server <id> --all-tools
ee do trust mcp status
ee do trust mcp revoke --server <id>
```

### `ee do agent serve` / `ee do agent serve-mcp`

Headless agent host without the editor: `serve` speaks the remote JSON-RPC
protocol over stdio (default) or WebSocket with `--listen`; `serve-mcp`
serves agent control tools to an MCP driver over stdio. Shared flags:
`--allow-root` (repeatable), `--permission-mode ask|rules|deny`,
`--audit-log`, `--session-log-dir`, and
`--headless-elicitation decline|cancel|accept-defaults` (default `decline`).
Both surfaces honor the process-wide `--config <FILE>` override and load the
same layered agent, MCP, protocol, sandbox, approval, and reference settings as
the editor. `serve-mcp` exposes the same session lifecycle as JSON-RPC
`serve`: list, new, resume, close, set-mode, set-model, set-config-option,
task send/interrupt, approvals, history, and status. WebSocket mode also takes
`--token-file` and one static source: `--static-dir <DIR>` for the four-file
web build, or `--static-file <FILE>` for the self-contained
`crates/ee-web-frontend/dist/ee_web_bundle.html` bundle.

### `ee do agent mcp add|list|rm`

Scripted MCP server entry management (one config layer per call; `--user`
selects the user layer). Interactive twin: `ee do config setup mcp`.

### `ee do agent sessions list|inspect|export|delete|prune`

`list` shows durable sessions across workspaces (`--filter`, `--json`), `inspect`
prints one session's metadata, `export` writes its JSON transcript to stdout or
`--output <FILE>`, `delete` removes one transcript and requires `--yes`, and
`prune` removes archived transcripts and provider session logs with
`--older-than-days`, `--all`, and `--dry-run`.

### `ee do agent harness`

Recursive harness improvement loop (`improve`, `adopt`, `sweep`, `demo`).

### `ee do secrets set|get|list|delete|reset|status`

Manage the host-bound encrypted secrets store backing `secret://`
references.

## Commands inside the editor

Inside `ee`, use the command palette or typed commands for editor actions.

- `:complete` or `:completion` — request a completion list from the backend
- editor command aliases are available for many built-in edit actions
