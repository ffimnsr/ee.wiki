# File utilities

`ee` includes fast file inspection commands under `ee do file`.

## `ee do file line-check`

Count file lines by scanning for line-feed bytes. This is useful for very large files when you only need a line count.

```sh
ee do file line-check /path/to/large.log
```

## `ee do file head`

Print the first lines of a file.

```sh
ee do file head -n 20 /path/to/large.log
```

If `-n` is omitted, the default is `10`.

## `ee do file tail`

Print the last lines of a file.

```sh
ee do file tail -n 20 /path/to/large.log
```

If `-n` is omitted, the default is `10`.

## `ee do validate`

Validate a TOML config file and catch syntax or semantic issues.

```sh
ee do validate --config ~/.config/ee/config.toml
```

If you omit `--config`, `ee` validates the config files it discovers using its normal search order.

## When to use these utilities

- `line-check` for quick line counts on large files
- `head` to inspect the start of a file without opening an editor
- `tail` to inspect the end of a file reliably
- `validate` before you place config files into shared or repo-level locations
