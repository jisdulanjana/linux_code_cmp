# Day 7 — Week 1 Review: Linux Foundations

| | |
|---|---|
| **Day** | 7 |
| **Week** | 1 |
| **Phase** | Phase 1 — Linux & Scripting Foundations |
| **Topic** | 🔁 REVIEW DAY — shell, filesystem hierarchy, navigation, file operations, permissions, users & groups |
| **Estimated time** | ~1h 45m (30 min recap · 60 min mini-project · 15 min challenge) |

> No new theory today. Today you consolidate: recap → quiz → build something small but real.

---

## 🎯 Learning objectives

- Recall the Week 1 command set from memory, not from notes
- Explain the Linux permission model (owner/group/other, rwx, octal, umask) confidently enough to answer it in an interview
- Combine users, groups, ownership and special permission bits into a working multi-user setup
- Diagnose a "permission denied" error methodically instead of reaching for `sudo`
- Identify your own weak spots before Week 2 builds on top of them

---

## 📚 Recap (~30 min read)

### 1. The shell is a REPL for your operating system

As a developer you already know a REPL: you type an expression, it evaluates, it prints. Bash is exactly that, except the "expressions" are programs and the "values" are exit codes plus text streams.

```
prompt$ command  --flag  argument
        └─ program  └─ options  └─ operand
```

Three things every command gives you:

| Stream | FD | What it is |
|---|---|---|
| stdin | 0 | input (keyboard, or piped from another command) |
| stdout | 1 | normal output |
| stderr | 2 | error output |

And one invisible return value: the **exit code** (`0` = success, non-zero = failure). Check it with:

```bash
ls /etc >/dev/null
echo $?
# 0

ls /nope >/dev/null 2>&1
echo $?
# 2
```

Mental model: `$?` is the `return` value of the last function you called. Everything in Week 3's Bash scripting will lean on this.

**Getting unstuck without Google:**

```bash
man chmod        # full manual (q to quit, /word to search)
chmod --help     # quick flag reminder
type ls          # is it a binary, alias, or shell builtin?
which python3    # where does the binary live?
```

---

### 2. Filesystem hierarchy — one tree, no drive letters

Windows has `C:\`, `D:\`. Linux has exactly one root, `/`, and everything else — including other disks and USB sticks — is *mounted* somewhere inside it. Think of it as a single namespace, like a monorepo instead of many separate projects.

| Path | What lives there | Dev analogy |
|---|---|---|
| `/` | the root of everything | your repo root |
| `/home/shanu` | your personal files | `~/projects` |
| `/root` | the root user's home (not the same as `/`) | admin's home |
| `/etc` | system + service **config files**, plain text | `config/`, `.env` |
| `/var` | data that **changes**: logs (`/var/log`), caches, spools | `logs/`, `tmp/` |
| `/tmp` | scratch, wiped on reboot, world-writable | `/tmp` in your app |
| `/usr/bin`, `/bin` | user programs | installed packages |
| `/usr/sbin`, `/sbin` | admin programs (`useradd`, `iptables`) | admin scripts |
| `/opt` | third-party / self-installed software | vendored deps |
| `/proc`, `/sys` | virtual filesystems — the kernel's live state as files | runtime introspection API |
| `/dev` | device files (`/dev/null`, `/dev/sda`) | device handles |

The one to internalise for ops: **when something breaks, config is in `/etc` and evidence is in `/var/log`.** That single sentence solves a surprising share of real L3 tickets.

Two neat facts about `/proc`:

```bash
cat /proc/cpuinfo | grep -c ^processor   # how many CPUs
cat /proc/meminfo | head -3              # memory totals
ls /proc/self/                           # the kernel exposing your own process as files
```

---

### 3. Navigation & inspection

```bash
pwd                     # where am I
cd /var/log             # absolute path
cd ../..                # relative: up two levels
cd ~                    # home
cd -                    # previous directory (like "git checkout -")

ls -l                   # long listing
ls -lah                 # + hidden files + human-readable sizes
ls -lt                  # newest first  (add -r to reverse)
tree -L 2               # visual tree, 2 levels deep (may need: apt install tree)
```

Reading `ls -l` output — this is the single most important line to be able to decode:

```
-rw-r--r--  1 shanu  devs   1240 Aug 24 09:12 app.conf
│└┬┘└┬┘└┬┘  │   │      │      │        │         │
│ │  │  │   │   │      │      │        │         └─ name
│ │  │  │   │   │      │      │        └─ last modified
│ │  │  │   │   │      │      └─ size in bytes
│ │  │  │   │   │      └─ group
│ │  │  │   │   └─ owner
│ │  │  │   └─ hard link count
│ │  │  └─ other:  r--
│ │  └─ group:     r--
│ └─ owner:        rw-
└─ type: - file, d directory, l symlink
```

Looking *inside* files:

```bash
cat  small.txt          # dump whole file
less big.log            # scrollable pager (q quit, /search, G end, g start)
head -n 20 app.log      # first 20 lines
tail -n 50 app.log      # last 50 lines
tail -f app.log         # follow live — your #1 debugging command
wc -l app.log           # count lines
file mystery.bin        # what kind of file is this?
du -sh /var/log         # how big is this directory
df -h                   # disk space per filesystem
```

---

### 4. File operations

```bash
touch notes.txt                  # create empty file / update timestamp
mkdir -p proj/src/utils          # -p creates parent dirs, no error if exists
cp file.txt backup.txt           # copy
cp -r src/ src-backup/           # copy directory recursively
mv old.txt new.txt               # rename (same command as move)
mv report.txt ~/docs/            # move
rm file.txt                      # delete — NO recycle bin
rm -r dir/                       # delete directory
rmdir emptydir/                  # only removes empty dirs (safer)
```

> ⚠️ There is no undo. `rm -rf /` and `rm -rf $VAR/` where `$VAR` is empty are how people end careers. Habit to build now: run `ls` with the same path first, then swap `ls` for `rm`.

**Links** — the concept devs usually get wrong:

```bash
ln -s /var/log/app/current.log applog   # symlink: a pointer, like a shortcut
ln original.txt hardlink.txt            # hard link: a second name for the same inode
```

A symlink stores a *path* — delete the target and the link dangles. A hard link stores the *inode* — the data survives until the last name is removed. Symlinks are what you'll actually use (release directories, `/etc/nginx/sites-enabled`).

**Finding things:**

```bash
find /var/log -name "*.log"              # by name
find /home -type d -name "cache"         # directories only
find . -mtime -1                         # modified in last 24h
find /tmp -size +100M                    # bigger than 100 MB
grep -rn "ERROR" /var/log/app/           # recursive search with line numbers
```

---

### 5. Permissions — the model, not the memorised numbers

Every file has **an owner, a group, and three permission triplets**: what the owner can do, what members of the group can do, what everyone else can do.

| Bit | Value | On a file | On a directory |
|---|---|---|---|
| `r` | 4 | read contents | list the names inside |
| `w` | 2 | modify contents | create/delete entries inside |
| `x` | 1 | execute it | *enter* it / access things through it |

The directory column is the part that trips people up. `x` on a directory is not "run the directory" — it's permission to traverse it. A directory with `r` but no `x` lets you see filenames and nothing else. A directory with `x` but no `r` lets you open a file if you already know its exact name.

Octal is just the three bits added up per triplet:

```
rwx r-x r--
 7   5   4      → 754

644 = rw- r-- r--   typical config/data file
755 = rwx r-x r-x   typical script or directory
600 = rw- --- ---   secrets, SSH private keys
700 = rwx --- ---   private directory
```

Two ways to set them:

```bash
chmod 755 deploy.sh          # absolute (octal)
chmod +x  deploy.sh          # symbolic, relative
chmod u+x,g-w,o= deploy.sh   # owner +execute, group -write, other = nothing
chmod -R 755 /srv/www        # recursive
```

Prefer symbolic when you're *adjusting* one thing, octal when you're *declaring* the final state.

**Ownership:**

```bash
chown shanu file.txt          # change owner
chown shanu:devs file.txt     # change owner and group
chgrp devs file.txt           # change group only
chown -R www-data:www-data /srv/www
```

**umask** — the default-permission mask. It *subtracts* from the base (666 for files, 777 for directories):

```bash
umask
# 0022
#   666 - 022 = 644 for new files
#   777 - 022 = 755 for new directories
```

**Special bits** (you'll use setgid a lot on shared servers):

| Bit | Octal prefix | Effect |
|---|---|---|
| setuid | 4 | run the binary as its *owner* (that's why `passwd` works: `-rwsr-xr-x`) |
| setgid | 2 | on a directory: new files inherit the directory's **group** |
| sticky | 1 | in a shared dir: only the file's owner can delete their own files (`/tmp` is `1777`) |

```bash
chmod 2775 /srv/shared     # setgid — the key to a working team directory
chmod 1777 /srv/dropbox    # sticky
ls -ld /tmp
# drwxrwxrwt 12 root root 4096 Aug 24 09:00 /tmp    ← the trailing 't' is sticky
```

---

### 6. Users & groups

Linux is multi-user by design. An account is just a row in a text file.

```bash
whoami            # current username
id                # uid, gid, and all group memberships
id shanu
groups shanu
who               # who is logged in right now
```

`/etc/passwd` — one line per user, colon-separated, **world-readable** (no passwords in it despite the name):

```
shanu:x:1001:1001:Shanu J,,,:/home/shanu:/bin/bash
  │   │  │    │      │            │          └─ login shell
  │   │  │    │      │            └─ home directory
  │   │  │    │      └─ GECOS / comment field
  │   │  │    └─ primary GID
  │   │  └─ UID  (0 = root, 1-999 system, 1000+ humans)
  │   └─ 'x' = password hash lives in /etc/shadow
  └─ username
```

`/etc/shadow` holds the hashes and is `root`-only (`chmod 640`, group `shadow`). `/etc/group` holds group membership.

```bash
sudo useradd -m -s /bin/bash devuser   # -m create home, -s set shell
sudo passwd devuser                    # set password
sudo groupadd deployers
sudo usermod -aG deployers devuser     # ⚠️ -aG = APPEND. Plain -G REPLACES all groups.
sudo userdel -r devuser                # -r also removes the home directory
```

The `-aG` vs `-G` distinction is a classic real-world outage: forgetting `-a` silently drops a user out of `sudo`.

**sudo** runs one command as another user (root by default). Sudo rights come from `/etc/sudoers`, edited *only* with `visudo` (it validates syntax before saving — a broken sudoers file can lock you out of admin entirely).

```bash
sudo -l           # what am I allowed to run as root?
sudo -u www-data whoami   # run as a specific user
```

---

### 7. The "permission denied" debugging routine

When something is denied, resist `sudo` and walk the four questions instead:

1. **Who am I?** → `id`
2. **What does the thing want?** → `ls -l /path/to/file`
3. **Can I even reach it?** → `namei -l /path/to/file` (checks every directory in the path for `x`)
4. **Is something else in the way?** → full disk (`df -h`), read-only mount (`mount | grep ' / '`), or SELinux/AppArmor on RHEL/Ubuntu

```bash
namei -l /srv/shared/notes.txt
# f: /srv/shared/notes.txt
# drwxr-xr-x root  root  /
# drwxr-x--- root  devs  srv        ← here's your problem if you're not in 'devs'
# drwxrwsr-x root  devs  shared
# -rw-rw-r-- shanu devs  notes.txt
```

That routine is genuine L3 support muscle memory. Build it now.

---

## 🎬 Video

**Day 4 — Linux File Permissions Management (Free Linux Course)** — Abhishek Veeramalla · ~30–40 min
🔗 https://www.youtube.com/watch?v=kqTgHRKeb04

Permissions are the Week 1 topic most people half-learn, so this is the one worth re-watching. Watch it with a terminal open and pause to run each command yourself.

*Optional deeper recap (if you have a spare evening):* **Linux Crash Course for Beginners** — KodeKloud · ~2h 20m — https://www.youtube.com/watch?v=a3ujwK65dgs

---

## 🛠️ Mini-project (~60 min) — "Shared project server"

**Scenario:** You're the ops engineer for a small team. Two developers (`dev1`, `dev2`) and one read-only auditor (`auditor`) need access to a shared code directory on a server. Devs must be able to edit each other's files; the auditor may read but never write; nobody may delete files they don't own from the shared drop zone.

Everything is local — **no AWS resources, no charges.**

### Step 0 — Get a sandbox (5 min)

Use whichever you have. A throwaway Docker container is safest since you'll be creating users.

**Option A — Docker (recommended):**
```bash
docker run -it --name week1lab ubuntu:22.04 bash
apt update && apt install -y sudo tree vim less nano
```

**Option B — WSL / a Linux VM:** just work directly, but be aware you're creating real users on that machine (Step 9 cleans them up).

Inside a fresh Ubuntu container you are already `root`, so you can drop the `sudo` prefix. On WSL/VM, keep it.

### Step 1 — Create the group and users (8 min)

```bash
groupadd devteam
groupadd auditors

useradd -m -s /bin/bash dev1
useradd -m -s /bin/bash dev2
useradd -m -s /bin/bash auditor

usermod -aG devteam dev1
usermod -aG devteam dev2
usermod -aG auditors auditor
```

Verify — do not skip this:

```bash
id dev1
# uid=1001(dev1) gid=1001(dev1) groups=1001(dev1),1003(devteam)

getent group devteam
# devteam:x:1003:dev1,dev2
```

### Step 2 — Build the directory structure (5 min)

```bash
mkdir -p /srv/project/{src,logs,dropbox,secrets}
touch /srv/project/logs/app.log        # something for the auditor to read later
tree -a /srv/project
```

### Step 3 — Set ownership (5 min)

```bash
chown -R root:devteam /srv/project
chown root:auditors /srv/project/logs
ls -l /srv/project
```

### Step 4 — Apply the permission policy (12 min)

Work out each mode from the requirement *before* you read the command.

```bash
# Top level: devteam works here, auditors need to traverse in
chmod 2775 /srv/project           # rwxrwsr-x  — setgid so group is inherited

# src: devteam read+write, others nothing
chmod 2770 /srv/project/src

# logs: owned by auditors group, readable by them, writable by root only
chmod 2750 /srv/project/logs

# dropbox: anyone can add files, only owners can delete their own
chmod 1777 /srv/project/dropbox

# secrets: root only
chmod 700 /srv/project/secrets
```

Check your work:

```bash
ls -ld /srv/project
# drwxrwsr-x 6 root devteam  4096 ... /srv/project

ls -l /srv/project
# drwxrwxrwt 2 root devteam  4096 ... dropbox
# drwxr-s--- 2 root auditors 4096 ... logs
# drwx------ 2 root devteam  4096 ... secrets
# drwxrws--- 2 root devteam  4096 ... src
```

Note the `s` where you'd expect `x` on `/srv/project`, `logs` and `src` — that's setgid — and the `t` on `dropbox` — that's sticky. (`chmod 1777` sets the mode absolutely, so it clears setgid on that one directory; that's intentional here.)

### Step 5 — Prove setgid actually works (7 min)

```bash
su - dev1 -c 'touch /srv/project/src/feature.py'
ls -l /srv/project/src/feature.py
# -rw-r--r-- 1 dev1 devteam ... feature.py
```

The group is `devteam`, **not** `dev1` — even though `dev1` created it. That is setgid doing its job, and it's the whole reason shared directories work.

Now confirm dev2 can edit dev1's file:

```bash
su - dev2 -c 'echo "# edited by dev2" >> /srv/project/src/feature.py'
```

Hmm — that likely **failed**. Look at the mode: `-rw-r--r--` gives the group read only. The default umask (022) stripped group write. Fix the default for this team:

```bash
su - dev1 -c 'umask 002; touch /srv/project/src/shared.py'
ls -l /srv/project/src/shared.py
# -rw-rw-r-- 1 dev1 devteam ...

su - dev2 -c 'echo "# edited by dev2" >> /srv/project/src/shared.py'
cat /srv/project/src/shared.py
```

**Lesson:** setgid fixes the *group*, umask fixes the *bits*. You need both. In real life you'd set `umask 002` in the users' `~/.bashrc` or in `/etc/profile.d/`.

### Step 6 — Test the negative cases (8 min)

Security work is proving the *denials*, not just the permissions.

```bash
# Auditor must NOT be able to write to src
su - auditor -c 'touch /srv/project/src/nope.txt'
# touch: cannot touch ... : Permission denied     ✅ correct

# Auditor must NOT be able to read secrets
su - auditor -c 'ls /srv/project/secrets'
# ls: cannot open directory ... : Permission denied  ✅ correct

# Sticky bit: dev2 must NOT be able to delete dev1's dropbox file
su - dev1 -c 'touch /srv/project/dropbox/dev1-note.txt'
su - dev2 -c 'rm /srv/project/dropbox/dev1-note.txt'
# rm: cannot remove ...: Operation not permitted   ✅ sticky bit working
```

If any of those *succeeded*, your policy is wrong — go back and find out why. That's the exercise.

### Step 7 — Diagnose a broken path (5 min)

Break it deliberately, then debug it with the routine from the recap:

```bash
su - auditor -c 'cat /srv/project/logs/app.log'   # works now
chmod o-x /srv/project
su - auditor -c 'cat /srv/project/logs/app.log' 2>&1 | head -1
# cat: /srv/project/logs/app.log: Permission denied
```

Auditor is in the `auditors` group and `logs` is group-readable, so why the failure? Find out:

```bash
apt install -y util-linux   # usually already present
namei -l /srv/project/logs
```

The traverse bit on the *parent* is missing. Restore it:

```bash
chmod o+x /srv/project
```

**This is the single most common permissions bug in production.** The file is fine; a directory in the path isn't.

### Step 8 — Write your findings down (5 min)

```bash
cat > /srv/project/PERMISSIONS.md <<'EOF'
# Permission policy — /srv/project

| Path      | Mode | Owner:Group     | Why |
|-----------|------|-----------------|-----|
| /         | 2775 | root:devteam    | setgid; others need x to traverse |
| /src      | 2770 | root:devteam    | team read/write, nobody else |
| /logs     | 2750 | root:auditors   | auditors read-only |
| /dropbox  | 1777 | root:devteam    | sticky: all add, owners delete |
| /secrets  | 0700 | root:devteam    | root only |

Team members must run `umask 002` so group-write survives file creation.
EOF

cat /srv/project/PERMISSIONS.md
```

Documenting the *why* next to the *what* is what separates an engineer from someone who ran some commands. Keep this habit.

### Step 9 — Cleanup

**Docker:**
```bash
exit
docker rm -f week1lab
```

**WSL / VM:**
```bash
sudo userdel -r dev1
sudo userdel -r dev2
sudo userdel -r auditor
sudo groupdel devteam
sudo groupdel auditors
sudo rm -rf /srv/project
```

**AWS:** none used today — nothing to bill. (From Week 6 onward this section will matter a great deal; get in the habit of always reading it.)

---

## 📝 Self-quiz (10 questions)

Answer from memory. Write your answers down before scrolling — recall is what makes it stick.

1. What does `x` permission mean on a **directory**, and how does it differ from `r`?
2. Convert `rw-r-----` to octal. Now convert `750` to symbolic.
3. What is the difference between `usermod -G devs alice` and `usermod -aG devs alice`, and why does it matter?
4. Your umask is `0027`. What permissions does a newly created file get? A new directory?
5. Where are password hashes stored, and why isn't it `/etc/passwd`?
6. A file is `-rw-rw-r-- 1 dev1 devteam`. You are `dev2`, a member of `devteam`. Can you edit it? Can you delete it?
7. What does the `t` in `drwxrwxrwt` mean, and give a real directory that has it.
8. You get "permission denied" reading `/srv/app/conf/db.yml`, but `ls -l` shows the file is world-readable. Name two possible causes and the command you'd use to confirm.
9. What is the practical difference between a hard link and a symlink when the original file is deleted?
10. Which directory holds service configuration, and which holds logs? Give the full paths for nginx as an example.

---

## 💪 Challenge (~15 min)

No instructions — work it out yourself.

> **Write a single command** that finds every regular file under `/etc` that is **writable by "other"** (i.e. anyone on the system), and prints it in long-listing format, discarding permission-denied noise.
>
> Then, as a second command, count how many there are.
>
> *Why this matters:* world-writable files in `/etc` are a real privilege-escalation finding. This exact check appears in CIS benchmarks and in security audits you'll run in Week 43.

Solution at the very bottom — try first.

---

## 🔑 Key takeaways

- **Everything is a file, and every file has an owner, a group, and nine permission bits.** Once that clicks, permissions stop being magic numbers.
- **`x` on a directory means traverse, not execute** — and a missing `x` on a *parent* directory is the most common cause of a confusing "permission denied".
- **setgid + umask are a pair**: setgid fixes which group new files get, umask fixes which bits they get. Shared directories need both.
- **Config lives in `/etc`, evidence lives in `/var/log`.** Start every investigation there.
- **Debug before you `sudo`.** `id` → `ls -l` → `namei -l` answers most access problems in under a minute, and reaching for root hides the actual bug.

---

## 👀 Next week's preview

**Week 2 — Processes & Services:** `ps`/`top`/`htop`, signals and how to kill things properly, `systemd` units, reading logs with `journalctl`, package managers (`apt`/`yum`), and scheduling with `cron`.

---
---

## ✅ Self-quiz answers

1. **`x` on a directory = permission to traverse/enter it** and to access items through it by name. **`r` = permission to list its contents** (see the filenames). `r` without `x` lets you see names but not open anything; `x` without `r` lets you open a file only if you already know its exact name.

2. `rw-r-----` = **640**. `750` = **`rwxr-x---`**.

3. `-G` **replaces** all of the user's supplementary groups with the list given; `-aG` **appends**. Using `-G` by mistake silently removes the user from every other group — commonly `sudo`, `docker`, or `adm` — which can lock them out of admin access.

4. umask `0027`: files = `666 - 027` = **640** (`rw-r-----`); directories = `777 - 027` = **750** (`rwxr-x---`).

5. **`/etc/shadow`**, readable only by root (mode 640, group `shadow`). `/etc/passwd` must be world-readable because many programs need to map UIDs to usernames, so hashes were split out to prevent offline cracking. The `x` in the password field of `/etc/passwd` is a placeholder pointing at shadow.

6. **You can edit it** — group has `w`. **Deleting it depends on the directory, not the file**: you need `w` and `x` on the containing directory, and if that directory has the sticky bit set, only `dev1` (or root) can remove it.

7. `t` is the **sticky bit** on a directory: any user may create files there, but only a file's owner (or the directory owner, or root) may delete or rename it. **`/tmp`** is the classic example (`drwxrwxrwt`).

8. Possible causes: (a) a directory in the path — `/srv`, `/srv/app`, or `/srv/app/conf` — is missing `x` for you; (b) the file is a **symlink** to a target you can't read; (c) SELinux/AppArmor is denying it; (d) the filesystem is mounted read-only or you're hitting an ACL. Confirm with **`namei -l /srv/app/conf/db.yml`** (walks every path component), plus `getfacl`, `ls -lL`, or `dmesg | tail` / `ausearch` for LSM denials.

9. Deleting the original **breaks a symlink** — it becomes a dangling pointer to a path that no longer exists. A **hard link keeps working**: it references the same inode, and the data is only freed when the last link to that inode is removed.

10. Configuration → **`/etc`**; logs → **`/var/log`**. For nginx: config at **`/etc/nginx/nginx.conf`** (with sites in `/etc/nginx/sites-available` and `/etc/nginx/conf.d`), logs at **`/var/log/nginx/access.log`** and **`/var/log/nginx/error.log`**.

---

## Solution (challenge)

```bash
find /etc -type f -perm -o=w -exec ls -l {} \; 2>/dev/null
```

Count them:

```bash
find /etc -type f -perm -o=w 2>/dev/null | wc -l
```

**How it works:**

- `-type f` → regular files only (skips directories and symlinks)
- `-perm -o=w` → the leading `-` means "**at least** these bits are set". So this matches any file where the *other* write bit is on, regardless of the other eight bits. Without the `-`, `-perm o=w` would match only files whose mode is *exactly* `--------w-` — almost certainly nothing.
- `-exec ls -l {} \;` → runs `ls -l` on each hit; `{}` is the filename and `\;` terminates the command
- `2>/dev/null` → sends stderr (the "Permission denied" lines for directories you can't read) to the bit bucket, keeping stdout clean

Equivalent and faster on large trees, since it runs `ls` once per batch instead of once per file:

```bash
find /etc -type f -perm -o=w -exec ls -l {} + 2>/dev/null
```

Also acceptable, using symbolic mode syntax:

```bash
find /etc -type f -perm -002 -ls 2>/dev/null
```

On a clean Ubuntu system the count should be **0**. Anything found is worth investigating — a world-writable file in `/etc` means any user on the box can rewrite system configuration.
