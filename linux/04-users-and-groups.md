# Users and Groups

Linux is a multi-user system. Every file and every running process belongs to a user, and the system decides what's allowed based on that user.

Users are identified by a number, the **UID**. Groups are identified by a **GID**. The names are just labels for humans.

```bash
id            # your own UID, GID, and groups
id <user>     # another user's
```

## Types of users

| Type | UID (usually) | Purpose |
|---|---|---|
| `root` | `0` | The superuser. Permission checks don't apply to it |
| System / service accounts | `1 – 999` | Created for services (e.g. `mysql`). Usually can't log in |
| Regular users | `1000+` | Accounts for people |

## Administrative access with `sudo`

Regular users can run commands as root using `sudo`, if they're allowed to. Permission to use `sudo` is usually granted through a group:

| Distribution | Group |
|---|---|
| Ubuntu / Debian | `sudo` |
| RHEL / Rocky / Fedora | `wheel` |

```bash
sudo <command>
```

- `sudo` asks for **your** password, not root's.
- After a successful `sudo`, it won't ask again for a few minutes.

## Commands

Managing users and groups requires `sudo`.

### Users

| Command | What it does |
|---|---|
| `adduser <user>` | Creates a user with a home directory and asks for a password (Debian/Ubuntu) |
| `passwd <user>` | Sets a user's password. `passwd` alone changes your own |
| `su - <user>` | Switches to another user |
| `userdel <user>` | Deletes the user, keeps the home directory |
| `userdel -r <user>` | Deletes the user and their home directory |

### Groups

| Command | What it does |
|---|---|
| `groupadd <group>` | Creates a group |
| `usermod -aG <group> <user>` | Adds a user to a group |
| `groupdel <group>` | Deletes a group |

> Use `-aG` together. `-a` means *append*. Without it, `-G` replaces the user's existing supplementary groups.