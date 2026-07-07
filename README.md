# Turtle Shell

A custom Unix shell written in C — supports real external command
execution, pipes, and I/O redirection like a real shell, plus a
built-in set of `custom_*` commands and an AI layer (via a local
[Ollama](https://ollama.com) model) for natural-language commands,
typo-tolerant suggestions, and a plain-English `explain` feature.

## Features

- **External command execution** — runs any real Linux program
  (`ls`, `grep`, `date`, etc.) via `fork()` / `execvp()` / `waitpid()`
- **Pipes** — chain commands together, e.g. `ls | grep cpp`
- **I/O redirection** — `>` (overwrite), `>>` (append), `<` (input)
- Custom implementations of common shell commands: `custom_ls`,
  `custom_ls_long`, `custom_cat`, `custom_cp`, `custom_mkdir`,
  `custom_rmdir`, `custom_rm`, `custom_echo`, `custom_touch`, `custom_cd`,
  `custom_pwd`, `custom_history`, `custom_alias`, `custom_unalias`,
  `custom_help`, `custom_exit`
- Command history and aliases (`ll` → `custom_ls_long`, `exit` → `custom_exit`)
- Raw-mode input handling: tab-completion and backspace editing
- **AI-assisted natural-language mode**: prefix any input with `!` (e.g.
  `!list the files`) to have it translated into a shell command, with
  an `[y/N]` confirmation before it runs
- **`explain <command>`** — get a plain-English explanation of any
  shell command from the local AI model, without running it
- **Typo correction** — mistyped commands (e.g. `mkdr`, `grpe`) are
  matched against known commands using Levenshtein edit distance and
  suggested with an `[y/N]` prompt
- **Command logging** — every command you run is timestamped and
  appended to `logs/shell.log`
- AI-assisted command validation for `custom_*` commands, with an
  explicit warning + `[y/N]` confirmation for destructive commands
  like `custom_rm` / `custom_rmdir`
- Graceful, rule-based fallback for AI features if the Ollama backend
  is unreachable

## Requirements

- `gcc`
- `make`
- `pkg-config`
- `libcurl` development headers
- `json-c` development headers
- (Optional, for AI features) [Ollama](https://ollama.com) running locally
  with the `phi` model pulled

### Installing dependencies (Debian/Ubuntu)

```bash
sudo apt-get update
sudo apt-get install -y build-essential pkg-config libcurl4-openssl-dev libjson-c-dev
```

### Installing dependencies (macOS, via Homebrew)

```bash
brew install curl json-c pkg-config
```

## Building

From the project root:

```bash
make
```

This produces a `custom_shell` binary in the project root. To rebuild
from scratch:

```bash
make clean
make
```

## Running

```bash
./custom_shell
```

You'll see a banner and a green prompt showing your current directory.
Try:

```
custom_help
custom_ls
custom_pwd
custom_echo hello world
ls | grep shell
ls > out.txt
cat < out.txt
mkdr test123
explain ls -la
```

Exit with `custom_exit` (or the `exit` alias).

### Enabling AI features (optional)

The natural-language (`!`) mode, `explain` command, and command
validation call a local Ollama server at `http://localhost:11434`. To
enable them:

1. [Install Ollama](https://ollama.com/download).
2. Pull the model used by this project:
```bash
   ollama pull phi
```
3. Make sure Ollama is running (it typically starts automatically, or
   run `ollama serve`).
4. Start the shell as usual — try:

   ```
   !show me the files in this directory
   !create a folder called notes
   explain grep -r "TODO"
   ```

**Without Ollama running**, the shell still works normally: command
validation falls back to a simple rule-based check, and
natural-language translation falls back to basic keyword matching.
Typo correction works independently of Ollama (pure edit-distance, no
AI call needed).

## Project layout

```
.
├── Makefile
├── README.md
├── shell.c / shell.h        # core shell engine: input loop, dispatch,
│                             # external exec, pipes, redirection,
│                             # typo correction, logging
├── include/
│   ├── ai_integration.h      # AI function declarations
│   └── shell_commands.h
├── logs/
│   └── shell.log             # generated at runtime, not committed
└── all-files/
├── custom_commands.c     # cd, pwd, history, alias, unalias, help
├── custom_ls.c / custom_ls_long.c
├── custom_cat.c
├── custom_cp.c
├── custom_mkdir.c / custom_rmdir.c / custom_rm.c
├── custom_echo.c
├── custom_touch.c
└── ai_integration.c      # talks to Ollama over libcurl + json-c
```

## Notes / known limitations

- Combined pipe + redirection (e.g. `cmd1 | cmd2 > file`) is not yet
  implemented.
- I/O redirection currently only works with external Linux commands
  (via `execvp`), not with `custom_*` built-ins.
- An AI-based "dangerous command" safety check is not yet implemented.
- Environment variable commands (`custom_setenv`, `custom_printenv`)
  are stubbed out and not yet implemented.
- The AI integration always talks to the `phi` model specifically; to
  use a different Ollama model, edit the `"model"` field in
  `all-files/ai_integration.c`.