# tty

Natural language to shell commands. Describe what you want, get a command instantly, confirm, run.

> [!IMPORTANT]
> This is a proof of concept.

## Setup

```bash
cargo install --path .
```

Then either set an API key:

```bash
export GROQ_API_KEY="your-key-here"
```

or generate a config file:

```bash
tty init
# edit ~/.config/tty/config.toml with your API key
```

Supports Groq and Ollama backends. It detects your OS, shell and installed tools (fd, rg, jq, etc.) to tailor suggestions. It also sends your last 10 shell history entries as context; set `shell_history = false` under `[behavior]` in the config to turn that off.

## Usage

```
tty "find all rust files over 1MB"
> find . -name '*.rs' -size +1M  [enter] run  [esc] cancel
```

If the command fails, tty reads the error and suggests a corrected one, up to 3 times.

```bash
tty "undo my last commit but keep the changes"
tty "what's using port 3000"
tty "rename all .jpeg files to .jpg"
tty "convert data.csv to json"
tty "check if example.com is responding"
```

### Research mode

For tasks that need context from your system, `-r` lets the model run a few inspection commands (ls, find, git, etc.) before suggesting one:

```bash
tty -r "open my most recent pdf"
tty -r "which python package is biggest"
tty -r "what branch has the most recent commit"
```

### Pipe mode

When piped, it outputs just the raw command with no UI:

```bash
tty "list files" | sh
tty "find todo comments" | pbcopy
```

### Flags

| Flag | Description |
|---|---|
| `--think` | Extended reasoning before suggesting a command |
| `-r` / `--research` | Multi-turn mode: inspects your system first |
| `--show-reasoning` | Display the model's explanation |
| `--debug` | Show timing diagnostics |

### Zsh integration

Add this to your `.zshrc` to translate natural language inline with Ctrl+G:

```zsh
tty-widget() {
  [[ -z "$BUFFER" ]] && return
  local result=$(tty "$BUFFER" 2>/dev/null)
  if [[ -n "$result" ]]; then
    BUFFER="$result"
    CURSOR=${#BUFFER}
  fi
  zle redisplay
}
zle -N tty-widget
bindkey '^G' tty-widget
```

Type `find all rust files` on your command line, press Ctrl+G, and your input gets replaced with the actual command ready to review and run.
