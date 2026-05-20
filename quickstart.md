# Get started in 5 minutes

## 1. Install `ee`

Release build:

```sh
curl -fsSL https://raw.githubusercontent.com/ffimnsr/ee/main/install.sh | sh
```

Local development build:

```sh
cargo install --path crates/ee-cli --locked
```

If you build from source, make sure `~/.local/bin` is on your `PATH` or call the binary directly.

## 2. Open a file

```sh
ee path/to/file.txt
```

Create a new file:

```sh
ee new-file.rs
```

## 3. Check your environment

Run the built-in doctor command to see how config files are discovered:

```sh
ee do doctor
```

If you want to validate a specific config file:

```sh
ee do validate --config ~/.config/ee/config.toml
```

## 4. Install shell completion

Generate completion for your shell, then source it:

```sh
ee do completions bash > ~/.local/share/ee/ee.bash
source ~/.local/share/ee/ee.bash
```

For `zsh`:

```sh
ee do completions zsh > ~/.local/share/ee/_ee
source ~/.local/share/ee/_ee
```

For `fish`:

```sh
ee do completions fish > ~/.local/share/ee/ee.fish
```

## 5. Use file utilities

Quick file inspection is built in.

```sh
ee do file line-check large.log
```

```sh
ee do file head -n 20 large.log
```

```sh
ee do file tail -n 20 large.log
```

## 5-minute checklist

- install `ee`
- open a file
- run `ee do doctor`
- verify shell completion
- validate config if needed
- inspect a file with `do file` utilities
