# Shell completions

`ee` can generate shell completion scripts on demand.

## Generate completions

```sh
ee do completions bash > ~/.local/share/ee/ee.bash
```

```sh
ee do completions zsh > ~/.local/share/ee/_ee
```

```sh
ee do completions fish > ~/.local/share/ee/ee.fish
```

```sh
ee do completions powershell > ~/.local/share/ee/ee.ps1
```

```sh
ee do completions elvish > ~/.local/share/ee/ee.elv
```

## Load completions

### bash

Add this to `~/.bashrc`:

```sh
source ~/.local/share/ee/ee.bash
```

### zsh

Add this to `~/.zshrc`:

```sh
fpath=(~/.local/share/ee $fpath)
autoload -Uz compinit
compinit
```

If you wrote the file to `_ee`, use `source ~/.local/share/ee/_ee`.

### fish

Add this to `~/.config/fish/config.fish`:

```fish
source ~/.local/share/ee/ee.fish
```

## Installer note

The official installer also supports `bash`, `zsh`, and `fish` completions when it installs `ee`.

## Verify completion

Restart your shell or source the generated file, then type:

```sh
ee --<TAB>
```

You should see `--config` and other top-level completions.
