# Day 4 — Linux File Permissions, chmod & chown

**Week 1 · Phase 1: Linux & Scripting Foundations**
**Topic:** Permission model (rwx), chmod (octal + symbolic), chown/chgrp, umask
**Estimated time:** ~1.5–2 hours (Theory 35 min · Video 28 min · Lab 50 min · Challenge 15 min)

---

## 🎯 Learning objectives

- Decode any `ls -l` permission string (e.g. `-rwxr-x---`) instantly
- Change permissions with `chmod` in both octal (`755`) and symbolic (`u+x`) modes
- Change ownership with `chown` and `chgrp`
- Explain what r/w/x mean differently on files vs directories
- Debug a real-world `Permission denied` error methodically

---

## 📚 Theory (~35 min)

### Why permissions exist

Linux is multi-user by design: one server, many users and services running at once. Permissions are the OS-level access control that decides who can read, modify, or run each file. As a developer, think of them like access modifiers (`public`/`private`/`protected`) — but enforced by the kernel on every file operation, not by a compiler.

This is bread-and-butter ops knowledge: a huge share of real incidents ("app can't write logs", "SSH refuses my key", "nginx returns 403") are permission problems.

### Anatomy of `ls -l`

```bash
$ ls -l deploy.sh
-rwxr-x--- 1 shanu devs 512 Jul 14 09:00 deploy.sh
```

Breaking down `-rwxr-x---`:

| Position | Value | Meaning |
|---|---|---|
| 1 | `-` | file type (`-` file, `d` directory, `l` symlink) |
| 2–4 | `rwx` | **owner** (user `shanu`): read, write, execute |
| 5–7 | `r-x` | **group** (`devs`): read, execute, no write |
| 8–10 | `---` | **others** (everyone else): nothing |

Three permissions × three audiences. `r` = read, `w` = write, `x` = execute, `-` = not granted.

### r/w/x mean different things on directories

This trips up everyone:

| Perm | On a file | On a directory |
|---|---|---|
| `r` | read contents (`cat`) | list entries (`ls`) |
| `w` | modify contents | create/delete/rename files **inside** it |
| `x` | run it as a program | enter it (`cd`) and access files within |

Key consequence: deleting a file requires `w` on the **directory**, not on the file itself. And a directory without `x` is a locked door — even if you know a filename inside, you can't reach it.

### Octal notation — it's just a bitmask

Each permission is a bit: `r=4`, `w=2`, `x=1`. Add them per audience. If you've used bit flags in code (`READ | WRITE`), this is the same idea.

```
rwx = 4+2+1 = 7    r-x = 4+0+1 = 5    rw- = 4+2+0 = 6    r-- = 4
```

Common values you'll use constantly:

| Octal | String | Typical use |
|---|---|---|
| `755` | `rwxr-xr-x` | scripts, binaries, directories |
| `644` | `rw-r--r--` | config files, web content |
| `700` | `rwx------` | private dirs (e.g. `~/.ssh`) |
| `600` | `rw-------` | secrets, SSH private keys |
| `777` | `rwxrwxrwx` | ⚠️ almost always wrong — anyone can modify. A red flag in reviews. |

```bash
chmod 755 deploy.sh
chmod 600 ~/.ssh/id_ed25519
```

### Symbolic notation — surgical changes

`who` (`u`ser/owner, `g`roup, `o`thers, `a`ll) + `operator` (`+` add, `-` remove, `=` set exactly) + `perm`:

```bash
chmod u+x script.sh      # owner can now execute
chmod g-w shared.txt     # group loses write
chmod o= report.txt      # others get nothing
chmod a+r README.md      # everyone can read
chmod -R g+rX project/   # recursive; capital X = x only on dirs & already-executable files
```

Octal when you know the full target state; symbolic when you want to tweak one bit without touching the rest.

### Ownership: chown & chgrp

Every file has one owner and one group:

```bash
sudo chown alice report.txt          # change owner
sudo chown alice:devs report.txt     # owner AND group
sudo chgrp devs report.txt           # group only
sudo chown -R www-data:www-data /var/www/html   # classic web-server fix
```

Changing the owner requires root (`sudo`) — otherwise you could give your files away or claim others'.

### umask — where default permissions come from

New files start at `666`, directories at `777`, then the **umask** subtracts bits. Typical umask `022` → files `644`, dirs `755`. Check yours with `umask`. You'll meet this again when services create files with surprising permissions.

### The ops payoff: debugging "Permission denied"

1. `whoami` and `id` — who am I, what groups am I in?
2. `ls -l <file>` — who owns it, what are the bits?
3. Am I owner, in the group, or "other"? Which triad applies to me? (Linux checks the **first** matching triad only.)
4. For a path like `/var/app/config.yml`, check `x` on **every parent directory** too: `namei -l /var/app/config.yml` shows the whole chain.
5. Fix with the *smallest* change that works (least privilege) — never reflex-`chmod 777`.

---

## 🎬 Video (~28 min)

**Linux Crash Course – Understanding File & Directory Permissions** — Learn Linux TV
https://www.youtube.com/watch?v=4e669hSjaX8

Clear beginner-focused walkthrough of everything above with live terminal demos.

---

## 🛠️ Hands-on lab (~50 min)

Works on any Linux VM, WSL, or a Docker container (`docker run -it --rm ubuntu bash` — inside a container you're root, so also create a test user in step 0). No AWS resources today.

**0. Setup**

```bash
mkdir -p ~/permlab && cd ~/permlab
echo 'echo "Deployed at $(date)"' > deploy.sh
echo "db_password=hunter2" > secrets.conf
mkdir shared
echo "team notes" > shared/notes.txt
ls -l
```

Note the default permissions (likely `rw-r--r--` for files — that's your umask at work).

**1. Execute bit in action**

```bash
./deploy.sh          # → Permission denied
ls -l deploy.sh      # no x bit
chmod u+x deploy.sh
./deploy.sh          # → Deployed at <date>
```

The shebang-less script runs via your shell; the point is `x` gates execution.

**2. Lock down a secret (octal)**

```bash
chmod 600 secrets.conf
ls -l secrets.conf   # -rw-------
```

This is exactly what SSH demands of private keys.

**3. Read bit removal — break `cat` on purpose**

```bash
chmod u-r secrets.conf
cat secrets.conf     # → Permission denied (you own it and still can't read!)
chmod u+r secrets.conf
```

Lesson: owner permissions apply to the owner even when they're restrictive.

**4. Directory x vs r**

```bash
chmod u-x shared
cd shared            # → Permission denied
ls shared            # r still lets you LIST names (may show errors for details)
chmod u+x shared
chmod u-r shared
ls shared            # → Permission denied to list...
cat shared/notes.txt # ...but x lets you access a name you already know!
chmod u+r shared
```

**5. Ownership**

```bash
sudo chown root:root secrets.conf
ls -l secrets.conf
echo "test" >> secrets.conf   # → Permission denied — you're now "other"
sudo chown $(whoami) secrets.conf
```

**6. Recursive + symbolic combo**

```bash
mkdir -p app/logs app/bin
touch app/bin/run.sh app/logs/app.log
chmod -R o-rwx app          # strip all "other" access
chmod u+x app/bin/run.sh
find app -exec ls -ld {} \;  # verify
```

**7. umask experiment**

```bash
umask                # note current value (e.g. 0022)
umask 077
touch private.txt
ls -l private.txt    # -rw------- : new files are now owner-only
umask 022            # restore (only affects this shell anyway)
```

**8. Debug drill** — simulate a real ticket:

```bash
sudo mkdir -p /opt/appdata
sudo touch /opt/appdata/config.yml
sudo chmod 750 /opt/appdata
sudo chmod 640 /opt/appdata/config.yml
cat /opt/appdata/config.yml   # → Permission denied. WHY?
namei -l /opt/appdata/config.yml
id
```

Walk the chain: root owns everything, you're "other", dir is `750` (no x for other) AND file is `640` (no r for other). Fix minimally — e.g. `sudo chown -R $(whoami) /opt/appdata` — and confirm `cat` works.

**🧹 Cleanup** (local only, no AWS charges today)

```bash
cd ~ && rm -rf ~/permlab
sudo rm -rf /opt/appdata
```

---

## 💪 Daily challenge (~15 min — no instructions, solution at bottom)

Create a directory `webroot` containing `index.html` and `admin.sh`. Using the minimum permissions possible, arrange that:

1. `index.html` — you can read/write it; group and others can only read it
2. `admin.sh` — you can read/write/execute; group can execute (and read) it; others get **nothing**
3. `webroot` itself — you have full access; group and others can enter it and list it but not create/delete files

Verify all three with a single `ls -la webroot` and write down the three octal values you used.

---

## 🔑 Key takeaways

- Permissions = 3 audiences (owner/group/other) × 3 rights (r/w/x); Linux applies the **first** triad that matches you, and only that one.
- Octal is a bitmask (r=4, w=2, x=1); memorize `755`, `644`, `700`, `600` — they cover 95% of real work.
- On directories: `r` = list, `w` = create/delete inside, `x` = enter. Deleting a file needs `w` on its directory.
- `chown user:group` changes ownership (needs sudo); `chmod` changes rights; `umask` sets defaults.
- Never reflex-`chmod 777`. Diagnose with `id`, `ls -l`, and `namei -l`, then apply the smallest fix (least privilege).

---

## 👀 Tomorrow

Day 5: Users & groups — creating users, `/etc/passwd`, sudo, and how group membership makes permissions actually useful.

---

## Solution (challenge)

```bash
mkdir webroot
touch webroot/index.html webroot/admin.sh
chmod 644 webroot/index.html   # rw-r--r--
chmod 750 webroot/admin.sh     # rwxr-x---
chmod 755 webroot              # rwxr-xr-x
ls -la webroot
```

Answers: `index.html` = **644**, `admin.sh` = **750**, `webroot` = **755**. (Group needing execute on `admin.sh` implies read too in practice — `r-x` = 5 — since the shell must read a script to run it.)
