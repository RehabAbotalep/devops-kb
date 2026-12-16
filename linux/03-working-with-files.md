# Working with Files

Everything you do with files falls into a few operations: **create, read, edit, move/copy, and delete**.

## Create

| Command | What it does |
|---|---|
| `mkdir <name>` | Creates an empty directory |
| `touch <name>` | Creates an empty file |

Special cases:

```bash
touch "my file.txt"        # name with spaces → use quotes
touch .secret              # name starting with a dot → hidden file
touch /tmp/notes.txt       # in another location → write the full path
```

- Hidden files don't show with `ls`. Use `ls -a` to see them.
- Creating files in a place you don't own (like `/var/log`) needs `sudo`.

## Read

| Command | What it does |
|---|---|
| `cat <file>` | Shows the whole file |
| `tac <file>` | Shows the whole file with the lines in reverse order (last line first) |
| `head <file>` | Shows the first 10 lines |
| `tail <file>` | Shows the last 10 lines |
| `head -n 3 <file>` | First 3 lines (any number you want). Same with `tail -n` |
| `tail -f <file>` | Keeps the file open and shows new lines as they're written. Useful for following logs live. Exit with `Ctrl + C` |

Counting with `wc` (word count):

| Command | Counts |
|---|---|
| `wc -l <file>` | Lines |
| `wc -w <file>` | Words |
| `wc -c <file>` | Bytes |

## Edit

```bash
nano <file>
```

- If the file doesn't exist, `nano` opens a new one.
- Save and exit: `Ctrl + X`, then `Y`, then `Enter`.
- Exit without saving: `Ctrl + X`, then `N`.

`vi` / `vim` are other editors that do the same job.

## Move and rename: `mv`

`mv` does both. It depends on what you give it:

```bash
mv file1 file2          # rename
mv file1 /tmp/          # move
mv file1 /tmp/file2     # move and rename together
```

Since a hidden file is just a name that starts with a dot, hiding or unhiding a file is a rename:

```bash
mv .private private     # unhide
mv private .private     # hide
```

`mv` works the same with files and directories. No extra option needed.

## Copy: `cp`

```bash
cp file1 file1-backup        # copy a file
cp -r mydir mydir-backup     # copy a directory
```

## Delete: `rm`

```bash
rm file1          # delete a file
rm -r mydir       # delete a directory and everything inside it
rm -rf mydir      # same, without asking any questions
```

- `-r` (recursive): go inside the directory and handle everything in it. `cp` and `rm` need it for directories.
- `-f` (force): don't ask for confirmation.