# Command Syntax

A command is a tool that does a specific job, often more than one. What it actually does depends on what you ask it for, and every command follows the same format:

```
command [options] [arguments]
```

| Part | Role | Example |
|---|---|---|
| `command` | The tool | `ls` |
| `options` | **How**: which of its functions you want | `-l` |
| `arguments` | **On what**: the target (destination) | `/etc` |

## Options

A command can take no options, one option, or several.

There are two ways to write an option:

| Form | How | Example |
|---|---|---|
| Short | One dash + a single letter | `-a` |
| Long | Two dashes + a full word | `--all` |

- Short options can be combined: `ls -l -a -i` is the same as `ls -lai`.
- The order of options doesn't matter.
- Not every option has both forms. Check with `man`.

## Arguments

The argument is the target the command works on: a file, a directory, a user, a service, etc.

Without an argument, commands like `ls` work on the current directory.

Each command only understands **its own type of target**:

```bash
id demo     # ✅ id works with users
ls demo     # looks for a file or directory named "demo"
id /etc     # ❌ id looks for a user named "/etc"
```

## Spaces split the command

The shell splits what you type at every space before running the command:

```bash
touch my file.txt       # two files: "my" and "file.txt"
touch "my file.txt"     # one file: "my file.txt"
```

Quotes tell the shell: keep this as one piece.

## Getting help

| Command | What it gives you |
|---|---|
| `man <command>` | The full manual. Inside it: `/word` to search, `n` next match, `N` previous match, `q` to quit |
| `<command> --help` | A quick summary printed to the screen |