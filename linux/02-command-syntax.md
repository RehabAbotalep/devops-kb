# Command Syntax

Most Linux commands follow the same general structure:

```
command [options] [arguments]
```

| Part | Role | Example |
|---|---|---|
| `command` | The program to run | `ls` |
| `options` | Change the command's behavior | `-l` |
| `arguments` | What the command operates on | `/etc` |

```bash
ls -l /etc
```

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

Arguments are usually files or directories, but depending on the command they can be other things too: a user, a group, a service, a package, etc.

Without an argument, commands like `ls` work on the current directory.

The command decides how to interpret its arguments:

```bash
ls root     # looks for a file or directory named "root"
id root     # looks for a user named "root"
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