# File utilities

`ee` includes fast file inspection commands under `ee file`.

## `ee file line-check`

Count file lines by scanning for line-feed bytes. This is useful for very large files when you only need a line count.

```sh
ee file line-check /path/to/large.log
```

## `ee file head`

Print the first lines of a file.

```sh
ee file head -n 20 /path/to/large.log
```

If `-n` is omitted, the default is `10`.

## `ee file tail`

Print the last lines of a file.

```sh
ee file tail -n 20 /path/to/large.log
```

If `-n` is omitted, the default is `10`.

## `ee config validate`

Validate a TOML config file and catch syntax or semantic issues.

```sh
ee config validate --config ~/.config/ee/config.toml
```

If you omit `--config`, `ee` validates the config files it discovers using its normal search order.

## When to use these utilities

- `line-check` for quick line counts on large files
- `head` to inspect the start of a file without opening an editor
- `tail` to inspect the end of a file reliably
- `config validate` before you place config files into shared or repo-level locations
