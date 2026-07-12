# Day 1 / Week 1 / Phase 1 — Linux & Scripting Foundations

**Topic:** Meet Linux — the shell, the filesystem hierarchy, and navigation
**Estimated time:** 1.5–2 hours (Theory ~35 min · Video ~21 min · Lab ~45 min · Challenge ~15 min)

> Note: this Day 1 lesson was generated alongside Day 2 because the original Day 1 run was interrupted. Do Day 1 first — Day 2 builds on it.

---

## 🎯 Learning objectives

- Explain what Linux, a shell, and a terminal are, and why every SRE/DevOps/Cloud role lives in them
- Navigate any Linux system confidently with `pwd`, `cd`, and `ls`
- Describe what the major directories (`/etc`, `/var`, `/usr`, `/home`, `/tmp`, `/proc`) are for
- Use absolute vs relative paths, `~`, `.`, `..`, and `cd -`
- Find help yourself with `man` and `--help` (the ops equivalent of reading docs)

---

## 📚 Theory (~35 min)

### 1. Why Linux?

Practically every server you will ever touch runs Linux: EC2 instances, Kubernetes nodes, Docker containers (a container *is* a Linux process), CI runners, routers. As a developer you consumed these; as an SRE/DevOps engineer you operate them. The terminal is your IDE for infrastructure.

**Kernel vs distribution:** the *kernel* is the core (process scheduling, memory, drivers — think "the runtime"). A *distribution* (Ubuntu, Debian, Amazon Linux, RHEL) is the kernel plus a package manager and preinstalled tooling — think "the framework + standard library" around the runtime. This course uses Ubuntu; on AWS you'll also meet Amazon Linux. Commands are ~95% identical.

### 2. Terminal vs shell

- **Terminal**: the window that draws text (iTerm, Windows Terminal).
- **Shell**: the program running inside it that interprets what you type. Ours is **bash**.

Programming analogy: the shell is a **REPL for your operating system**. You type an expression (a command), it evaluates (runs a program), prints a result, and loops. Like a REPL, it has variables, history, and tab completion.

The prompt tells you where you are:

```
shanu@dev-box:~$
```

`user @ hostname : current-directory $` — `~` means your home directory. `$` = normal user, `#` = root (admin). When docs show `$` or `#` before a command, don't type it.

### 3. The filesystem: one tree, no drive letters

Windows has `C:\`, `D:\`. Linux has exactly one tree starting at `/` (root). Everything — disks, USB drives, even devices and kernel state — is mounted somewhere in this tree. "Everything is a file" is the core Unix design idea.

The layout is standardized (the Filesystem Hierarchy Standard), so any Linux box feels familiar:

| Directory | What it holds | Developer analogy |
|---|---|---|
| `/` | Root of everything | Repo root |
| `/home/shanu` | Your files (`~`) | Your user workspace |
| `/etc` | System & app **config** files (plain text!) | `config/`, `.env`, `settings.json` |
| `/var` | **Variable** data that grows: logs (`/var/log`), caches, spools | `logs/`, runtime data dir |
| `/usr/bin`, `/bin` | Installed programs (`ls`, `cat` live here) | `node_modules/.bin` on PATH |
| `/usr/lib` | Shared libraries | Installed dependencies |
| `/tmp` | Scratch space, wiped on reboot | Temp files |
| `/opt` | Optional third-party software | Vendored apps |
| `/proc`, `/sys` | Live kernel/process state, faked as files | A runtime introspection API |
| `/dev` | Devices as files (`/dev/null`!) | Hardware interfaces |
| `/root` | Root user's home (not `/`) | Admin's workspace |
| `/boot` | Kernel & bootloader | — |

Two you'll use daily from Week 1: `/etc` (read/change config) and `/var/log` (read logs when things break).

### 4. Paths

- **Absolute**: starts with `/` → `/var/log/syslog`. Unambiguous, works from anywhere.
- **Relative**: resolved against your current directory → `logs/app.log`.
- `.` = current dir, `..` = parent, `~` = your home, `-` = previous dir (with `cd`).

Same mental model as import paths: absolute imports vs `../utils`.

### 5. The core navigation commands

```bash
pwd                     # print working directory — "where am I?"
```

```
/home/shanu
```

```bash
ls                      # list files
ls -l                   # long format: permissions, owner, size, date
ls -a                   # include hidden files (names starting with .)
ls -lh                  # human-readable sizes (4.0K, 1.2M)
ls -la /var/log         # flags combine; you can pass a path
```

Sample `ls -l` line (you'll decode the permission string fully on Day 3):

```
-rw-r--r-- 1 shanu shanu  220 Jul 12 09:00 notes.txt
drwxr-xr-x 2 shanu shanu 4096 Jul 12 09:01 projects
```

First character: `-` = file, `d` = directory. Then permissions, owner, group, size, modified date, name.

```bash
cd /var/log             # go to an absolute path
cd projects             # relative
cd ..                   # up one level
cd                      # no argument = home
cd -                    # jump back to where you just were
```

### 6. Getting unstuck (the ops way of reading docs)

```bash
man ls                  # full manual page; q to quit, / to search, n = next match
ls --help               # quick flag summary
type ls                 # what is this command / where does it live?
```

Quality-of-life essentials — build these habits on day one:

- **Tab** completes commands and paths (double-Tab lists options). Use it constantly; it prevents typos.
- **↑/↓** cycle command history; `history` prints it.
- **Ctrl+C** cancels a running command; **Ctrl+L** clears the screen.

---

## 🎬 Video (~21 min)

**"the Linux File System explained in 1,233 seconds // Linux for Hackers // EP 2" — NetworkChuck**
https://www.youtube.com/watch?v=A3G-3hp88mo

Fast, fun tour of the directory tree you just read about. Watch after the theory — it will cement the FHS table.

---

## 🛠️ Hands-on lab (~45 min)

**Goal:** get a Linux environment running and take a full tour of it.

### Part A — Get a Linux terminal (pick ONE)

1. **Windows → WSL2 (recommended):** open PowerShell as admin, run `wsl --install`, reboot, launch "Ubuntu" from the Start menu.
2. **Mac/Windows with Docker Desktop:** `docker run -it --name day1 ubuntu:24.04 bash` (a disposable Ubuntu; `apt update && apt install -y man-db manpages` inside it if `man` is missing).
3. **Any OS:** a free-tier cloud VM works too, but we'll do that properly in Week 6 — keep it local today. **No AWS resources needed.**

### Part B — Orient yourself

4. Print where you are: `pwd`. Confirm it's your home: `echo $HOME`.
5. Run `ls`, then `ls -a`. Note the hidden files (e.g. `.bashrc` — your shell's config, like an editor settings file).
6. Confirm which shell you're in: `echo $SHELL`.
7. Check what machine this is: `cat /etc/os-release` (see — config in `/etc` is just text).

### Part C — Tour the tree

8. `cd /` then `ls -l` — identify each top-level directory from the theory table before moving on.
9. Visit configs: `cd /etc && ls | head` … just eyeball how much lives here. Look at one: `cat /etc/hostname`.
10. Visit logs: `cd /var/log && ls -lh`. (On a fresh container this may be nearly empty — fine.)
11. Visit binaries: `ls /usr/bin | less` — scroll (space), quit (`q`). Every command you type lives here as a file.
12. Peek at the kernel's live state: `cat /proc/version` and `ls /proc` — those numbered directories are running processes (Week 2 topic!).
13. Practice jumping: `cd ~`, `cd -`, `cd ../..`, `pwd` after each hop. Predict the output *before* you press Enter.

### Part D — Docs muscle

14. `man ls` → find (using `/`) what `-t` does. Try `ls -lt /etc | head`.
15. Make a personal cheat sheet: `mkdir ~/ops-notes` (preview of tomorrow), then keep notes in your editor of choice.

### Cleanup

Nothing to clean up — no AWS resources today. If you used Docker: `exit`, then `docker rm day1`.

---

## 💪 Daily challenge (~15 min) — Scavenger hunt

Answer these using only the terminal, no browser. No instructions — use `man`, `--help`, and today's commands.

1. What is the exact kernel version of your machine?
2. Where on disk does the `bash` program itself live?
3. List the 5 most recently modified files in `/etc`, newest first.

*(Solutions at the very bottom — try first!)*

---

## 🔑 Key takeaways

- The shell is a REPL for the OS — and it's the primary interface for every target role.
- Linux is one tree rooted at `/`; config lives in `/etc`, logs in `/var/log`, programs in `/usr/bin`.
- Absolute paths start with `/`; relative paths resolve from `pwd`; `~`, `..`, and `cd -` save time.
- `man` + Tab completion + history = self-sufficiency. Look it up before you Google it.

---

## 👀 Tomorrow's preview

Day 2: file operations — creating, viewing, copying, moving, and (safely) deleting files, plus wildcards and `find`.

---

## Solution (challenge)

1. `uname -r` (or `cat /proc/version`)
2. `type bash` or `which bash` → typically `/usr/bin/bash` (often symlinked from `/bin/bash`)
3. `ls -lt /etc | head -n 6` — `-t` sorts by modification time, newest first; `head` limits output (first line is `total`, so take 6 lines to see 5 files). You'll meet `head` properly tomorrow.
