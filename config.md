# Config and schema

## Config discovery order

`ee` merges configuration from multiple layers, lowest to highest:

1. `/etc/ee/config.toml`
2. `$XDG_CONFIG_HOME/ee/config.toml`
3. legacy `~/.ee.toml` only when XDG config is missing
4. every ancestor `.ee.toml` from outermost to innermost

A `root = true` setting in any `.ee.toml` stops discovery above that file.

If you want to bypass discovery, use:

```sh
ee --config /path/to/config.toml <file>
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
| `show_visible_whitespace` | `bool` | `false` | render whitespace markers |
| `scroll_offset` | `integer` | unset | minimum rows between cursor and edge |
| `wrap_lines` | `bool` | `false` | soft wrap long lines |
| `sign_column` | `bool` | `false` | show sign column margin |
| `cursor_line` | `bool` | `false` | highlight the cursor line |
| `statusline_format` | `string` | `default` | `default` or `minimal` |
| `lsp` | table | `{}` | LSP server configuration block |
| `keymap` | table | `{}` | keymap override block |

## `lsp.servers.<id>` schema

Each server has the following fields:

| Field | Type | Default | Notes |
|---|---|---|---|
| `language_name` | `string` | required for custom servers | human-readable language label |
| `command` | `string` | required | executable or command name |
| `args` | array of strings | `[]` | extra process arguments |
| `extensions` | array of strings | required | file extensions without dot |
| `supports_single_file` | `bool` | `true` | whether single-file mode is allowed |
| `workspace_identifier` | `string` | unset | file that identifies a project root |
| `enabled` | `bool` | `true` | disable server with `false` |
| `env` | table | `{}` | env vars for the language server process |
| `initialization_options` | TOML value | `null` | extra LSP init options |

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
