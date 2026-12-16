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

When a file name collides with a command name, use the `--` escape:

```sh
ee -- doctor
```

Install or run shell completions:

```sh
ee completions bash
```

The 10 root commands are grouped into three areas:

- **Agent & AI**: `agent`, `ask`, `trust`, `secrets`
- **Editor & Workspace**: `config`, `runtime`, `plugins`, `file`
- **Diagnostics & Shell**: `doctor`, `completions`

## Agent & AI

### `ee agent [PROMPT...]`

`ee -a` or `ee agent` with no prompt opens the agents TUI. With prompt text or
piped stdin, `ee agent` runs one prompt and prints the response without opening
the TUI. Options: `--agent <ID>`, `--timeout <SECS>`, `--json`.

### `ee ask [PROMPT...]`

Explicit one-shot prompt form. Supports `--agent <ID>`, `--timeout <SECS>`, and
`--json`; piped stdin is appended to the prompt.

```sh
ee ask --agent openrouter "explain this diff"
```

### `ee agent setup [--local] [--advanced]`

Discover and configure an installed ACP agent server (or known ACP CLI). Writes
the user config layer by default; `--local` selects the workspace `.ee.toml`.
Advanced options and critic setup stay behind `--advanced`.

### `ee agent list|add|rm|test`

Inspect and manage configured agent server entries without the wizard. Writes
target the user config layer by default; `--local` selects the workspace layer.
`list` also accepts `ls`; `rm` accepts `delete`; `list` and `test` support
`--json`.

```sh
ee agent list --json
ee agent add demo --command opencode --arg acp --default
ee agent rm demo
ee agent test demo --json
```

### `ee agent serve [--mcp]`

Headless agent host without the editor. The default serves the remote JSON-RPC
protocol over stdio or WebSocket with `--listen`; `--mcp` serves agent control
tools to an MCP driver instead. Shared flags include `--allow-root` (repeatable),
`--permission-mode ask|rules|deny`, `--audit-log`, `--session-log-dir`, and
`--headless-elicitation decline|cancel|accept-defaults` (default `decline`).

### `ee agent mcp add|list|rm|setup|trust|revoke|inspect`

Scripted MCP server management. `add` and `rm` take the server id as a
positional argument and target the user layer by default (`--local` overrides).
`list` also accepts `ls`, honors `--user` or `--local` (otherwise the merged
effective config), and supports `--json`; `rm` also accepts `delete`; `setup`
runs the interactive wizard; `inspect` prints the tool surface;
`trust`/`revoke` pin or remove grants.

### `ee agent sessions list|inspect|export|delete|prune`

`list` (alias `ls`) shows durable sessions across workspaces (`--filter`,
`--json`), `inspect` prints one session's metadata, `export` writes its JSON
transcript to stdout or `--output <FILE>`, `delete` (alias `rm`) removes one
transcript after `--yes` or an interactive confirmation, and `prune` removes
archived transcripts and provider session logs with `--older-than-days`,
`--all`, and `--dry-run`.

### `ee agent harness improve|adopt|sweep|demo`

Recursive harness improvement loop. `improve` runs one task through
Propose -> Probe -> Compose -> Select, `adopt` applies a validated adopted
harness tree to the workspace `.agents` surface, `sweep` runs a JSON task
manifest through ordered per-domain streams, and `demo` runs the deterministic
no-model loop.

### `ee agent memory ...`

Inspect and manage durable workspace facts, session notes, curated memories,
and harness experience entries. Subcommands include `status`, `list`, `prune`,
`clear`, `show`, `forget`, `retract`, `export`, `import`, `notes`, `curated`, and
`experience`.

### `ee trust [status] [--json]`

One unified status across every host-local trust store: workspace decision,
terminal grants, safe-read profiles, MCP grants (with a stale-config flag),
sandbox backend and policy, approval classifier, and read-only modes — each
line followed by the exact command that changes it. `ee trust --json` prints the
structured report.

### `ee trust workspace|terminal`

Manage host-local workspace and terminal trust grants. `workspace status`
prints the recorded decision; `workspace grant` trusts the current workspace;
`workspace revoke` records it as untrusted. `terminal grant` enables prompt-free
simple terminal commands, `terminal grant --unrestricted` relaxes command-shape
checks, and `terminal revoke` removes either opt-in.

```sh
ee trust workspace status
ee trust workspace grant
ee trust workspace revoke

ee trust terminal grant
ee trust terminal grant --unrestricted
ee trust terminal revoke
```

### `ee secrets set|get|list|rm|reset|status`

Manage the host-bound encrypted secrets store backing `secret://` references.
`list` also accepts `ls`; `rm` accepts `delete`. `set <NAME>` prompts hidden for
the value or reads `--stdin`; `get <NAME>` requires `--force` to print to a
terminal.

```sh
ee secrets set exa-api-key
ee secrets list
ee secrets rm exa-api-key
ee secrets status
```

## Editor & Workspace

### `ee config init|show|get|set|validate|schema`

Inspect and edit ee config files. `init` creates a commented template (user
layer by default, `--local` for `./.ee.toml`); `show` prints the effective merged
config (`--json` for JSON).

`get <KEY>` reads `<KEY>` from the effective merged config by default; `--user`
(alias `--global`) or `--local` selects one layer strictly. `set <KEY> <VALUE>`
defaults to the user layer; `--local` writes `./.ee.toml` instead.

`validate [--config <FILE>]` validates TOML config syntax and values. Without
`--config`, every discovered config layer is validated.

`schema generate [--output <FILE>]` writes the generated config JSON Schema;
`schema check [--schema <FILE>]` fails when the checked-in schema is stale.

```sh
ee config init
ee config init --local
ee config get lsp.servers.rust.command
ee config get --user lsp.servers.rust.command
ee config set indent_size 4
ee config validate --config ~/.config/ee/config.toml
ee config schema check
```

### `ee runtime`

Inspect runtime grammar/query resolution and build or install runtime assets.

```sh
ee runtime --file path/to/file.rs
ee runtime --injection-language tsx
```

`ee runtime languages` (aliases `list`, `ls`) shows effective merged runtime
languages after layered config merge. It accepts `--dir <DIR>` or
`--file <FILE>` (mutually exclusive) to select the merge anchor. Listing
includes merged config plus fetch/build health: whether staged grammar sources
were fetched, whether grammar libraries load, and the query load summary for
each language.

`ee runtime fetch` and `ee runtime build` accept selected languages as
positional `<LANGUAGE>...` or repeated `--language <LANGUAGE>` (not combined with
`--all`). `fetch` and `build` also accept `--source-root <DIR>`; `build` accepts
`--output-root <DIR>`, `--skip-load`, `--strict`, and `--force`. Both accept
`--trust-workspace` to trust ancestor `.ee.toml` grammar overrides.

`ee runtime install` installs prebuilt grammar assets for selected languages
(positional or `--all`), optionally from a local `--pack <FILE>` with
`--sha256 <HEX>` and `--force`.

Typical runtime workflow:

```sh
# Default package (rust, toml, yaml)
scripts/build-runtime.sh --output-root target/runtime-package

# Full grammar set
ee runtime fetch --all
ee runtime build --all

# Install a prebuilt grammar from the release language pack
# (no compiler, cargo, or git required)
ee runtime install python
ee runtime install --all

EE_RUNTIME_DIR="$PWD/target/runtime-package" cargo run -p ee-cli -- path/to/file.rs
```

The default release runtime ships `rust`, `toml`, and `yaml` only; see
`scripts/runtime-default-languages.txt`. Other languages come from the
checksum-verified `ee-language-pack-<version>-<target>.tar.gz` release asset via
`ee runtime install <language>`, or build from source with
`ee runtime fetch/build --language <language>`.

Runtime language definitions come from merged `[languages.<id>]` config. Git
grammar sources support `branch`, `tag`, or `rev`; prefer `rev` for reproducible
runtime builds. Workspace runtime grammar config should only be trusted when the
workspace itself is trusted, because grammar builds execute native code.

### `ee plugins`

- `ee plugins list` (alias `ls`): list installed plugins discovered from bundled
  and user plugin directories
- `ee plugins validate [PATH]`: validate a v2 plugin manifest file or plugin
  directory; defaults to every configured root
- `ee plugins schema [--output FILE]`: write the generated plugin manifest JSON
  Schema

### `ee file`

File utilities for fast diagnostics and inspection.

- `ee file line-check <FILE>`: count line-feed bytes like `wc -l`
- `ee file head -n <LINES> <FILE>`: print first lines like `head`
- `ee file tail -n <LINES> <FILE>`: print last lines like `tail`

```sh
ee file line-check samples/sample.txt
ee file head -n 20 samples/sample.txt
ee file tail -n 20 samples/sample.txt
```

## Diagnostics & Shell

### `ee doctor [--json]`

Show config search precedence and environment diagnostics for the current
working directory. `--json` prints a machine-readable report and exits non-zero
when problems are found.

### `ee completions <SHELL> [--install]`

Generate a shell completion script for the selected shell, or install it into
the shell's userspace config location with `--install`.

```sh
ee completions bash
ee completions zsh
ee completions fish
ee completions powershell
ee completions elvish
```

Supported shells include `bash`, `zsh`, `fish`, `powershell`, and `elvish`.

## Commands inside the editor

Inside `ee`, use the command palette or typed commands for editor actions.

- `:complete` or `:completion` — request a completion list from the backend
- editor command aliases are available for many built-in edit actions
