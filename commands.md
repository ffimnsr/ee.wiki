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

### `ee -a` / `ee agent [PROMPT...]`

`ee -a` opens the editor directly in the agents TUI. `ee agent` with no prompt
does the same; with prompt text or piped stdin it runs one prompt and prints the
response, so `git diff | ee agent explain this` works without opening the TUI.
`ee ask [--agent ID] "..."` is the explicit one-shot form and supports
`--json` and `--timeout`.

### `ee agent setup [--local] [--advanced]`

Discover and configure an installed ACP agent server (or a known ACP CLI). The
wizard writes the user config layer by default; `--local` selects the workspace
`.ee.toml`. Advanced knobs and the EE rubber-duck critic stay behind
`--advanced`, and the workspace trust decision is offered inline. With no
configured servers, the TUI opens the same detected-agent + ACP registry picker
from Ctrl-K.

### `ee trust [--json]`

One unified status across every host-local trust store: workspace decision,
terminal grants, safe-read profiles, MCP grants (with a stale-config flag),
sandbox backend and policy, approval classifier, and read-only modes — each
line followed by the exact command that changes it. `ee trust --json` prints
the structured report.

### `ee trust workspace|terminal|mcp`

Manage host-local workspace, terminal, and MCP trust grants. Semantics per
grant live in [agent-trust.md](agent-trust.md). `.ee agent mcp trust|revoke|inspect`
covers the same MCP grants with a positional id; `ee do trust mcp ...` remains a
compatibility spelling.

```sh
ee trust workspace status
ee trust workspace grant
ee trust workspace revoke

ee trust terminal grant               # prompt-free simple commands
ee trust terminal grant --unrestricted
ee trust terminal revoke

ee agent mcp inspect <id>
ee agent mcp trust <id> --read a --create b
ee agent mcp trust <id> --all-tools
ee agent mcp revoke <id>
```

### `ee agent serve [--mcp]`

Headless agent host without the editor. The default serves the remote JSON-RPC
protocol over stdio or WebSocket with `--listen`; `--mcp` serves agent control
tools to an MCP driver instead. `ee agent serve-mcp` is a hidden compatibility
alias of `serve --mcp`. Shared flags: `--allow-root` (repeatable),
`--permission-mode ask|rules|deny`, `--audit-log`, `--session-log-dir`, and
`--headless-elicitation decline|cancel|accept-defaults` (default `decline`).
Both surfaces honor the process-wide `--config <FILE>` override and load the
same layered agent, MCP, protocol, sandbox, approval, and reference settings as
the editor.

### `ee agent list|add|rm|test`

Inspect and manage agent server entries without the wizard. Writes target the
user config layer by default; `--local` selects the workspace layer. `list`
and `test` support `--json`; `test` opens one ACP session and reports the
negotiated protocol and capabilities.

```sh
ee agent list --json
ee agent add demo --command opencode --arg acp --default
ee agent rm demo
ee agent test demo --json
```

### `ee agent mcp add|list|rm|setup|trust|revoke|inspect`

Scripted MCP server management. `add` and `rm` now take the server id as a
positional argument and target the user layer by default (`--local` overrides).
`list` honors `--user` or `--local` (otherwise the merged effective config) and
supports `--json`; `setup` runs the interactive wizard; `inspect` prints the
tool surface; `trust`/`revoke` pin or remove grants.

### `ee agent sessions list|inspect|export|delete|prune`

`list` shows durable sessions across workspaces (`--filter`, `--json`), `inspect`
prints one session's metadata, `export` writes its JSON transcript to stdout or
`--output <FILE>`, `delete` removes one transcript after `--yes` or an
interactive confirmation, and `prune` removes archived transcripts and provider
session logs with `--older-than-days`, `--all`, and `--dry-run`.

### `ee agent harness`

Recursive harness improvement loop (`improve`, `adopt`, `sweep`, `demo`).

### `ee do secrets set|get|list|delete|reset|status`

Manage the host-bound encrypted secrets store backing `secret://`
references.

## Commands inside the editor

Inside `ee`, use the command palette or typed commands for editor actions.

- `:complete` or `:completion` — request a completion list from the backend
- editor command aliases are available for many built-in edit actions
