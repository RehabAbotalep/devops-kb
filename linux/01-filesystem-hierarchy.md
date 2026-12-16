# Linux Filesystem Hierarchy

Everything in Linux starts from `/`, the **root directory**.

Under `/`, directories are organized by **the type of files they hold**, not by application. An installed application doesn't get one folder of its own. Its files are spread across the places that match their type.

```
/
├── usr    etc    var      -> Application files
├── bin    sbin            -> Commands
├── home   root            -> Users
└── boot   dev    proc     -> The system itself
```

## 1. Application files

When you install an application, its files end up in three places:

| Directory | What's inside | Example (nginx) |
|---|---|---|
| `/usr` | The executables and libraries that run the application. Similar to `Program Files` in Windows. | `/usr/sbin/nginx` |
| `/etc` | Configuration files: how the application should behave, which options are enabled or disabled. | `/etc/nginx/nginx.conf` |
| `/var` | **Variable** data: anything that changes while the application runs, like logs, cache, and application data. | `/var/log/nginx/`, `/var/www/` |

## 2. Commands

| Directory | What's inside | Examples |
|---|---|---|
| `/bin` | User commands, available to all users | `ls`, `cat`, `cp` |
| `/sbin` | System administration commands. Most of them need admin privileges. | `fdisk`, `useradd` |

## 3. Users

| Directory | What's inside |
|---|---|
| `/home` | One directory per normal user (e.g. `/home/rehab`), holding that user's files and profile |
| `/root` | The home directory of the `root` user. It's kept separate from `/home` because root is a special user. |

## 4. The system itself

| Directory | What's inside |
|---|---|
| `/boot` | The kernel and the bootloader (GRUB) files, which are everything needed to start the system |
| `/dev`  | Device files, through which programs talk to hardware |
| `/proc` | Running processes: one directory per process, named by its PID |