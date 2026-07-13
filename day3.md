# Day 3 · Week 1 · Phase 1 — Linux & Scripting Foundations

**Topic:** File Permissions, Ownership (chmod / chown), Users & Groups Intro
**Estimated time:** ~1.5–2 hours (35 min theory · 55 min lab · 15 min challenge)

---

## 🎯 Learning objectives

- Read and interpret the permission string shown by `ls -l` (e.g. `-rwxr-xr--`)
- Change permissions with `chmod` in both symbolic (`u+x`) and numeric (`755`) notation
- Change file ownership with `chown` and `chgrp`
- Understand why permissions matter for servers (SSH keys, web roots, scripts)
- Recognize the dangers of `chmod 777` and running things as root

---

## 📚 Theory (~35 min)

### 1. The permission model — think "access control on every object"

As a developer, you know access modifiers: `private`, `protected`, `public`. Linux does something similar for **every file and directory**, but with three *audiences* and three *actions*.

Audiences:

- **u** — user (the owner of the file)
- **g** — group (a team of users)
- **o** — others (everyone else)

Actions:

- **r** — read (4)
- **w** — write (2)
- **x** — execute (1) — run a file as a program, or *enter* a directory

### 2. Reading `ls -l`

```
$ ls -l script.sh
-rwxr-xr--  1 shanu devops  120 Jul 13 09:00 script.sh
```

Break the first column into 4 chunks:

```
-        rwx      r-x      r--
type     user     group    others
```

- `-` = regular file (`d` = directory, `l` = symlink)
- Owner `shanu` can read, write, execute
- Group `devops` can read and execute
- Everyone else can only read

So this file is like a method that's `public` for reading but only the owner can modify it.

### 3. Numeric (octal) notation

Each triplet is a sum: r=4, w=2, x=1.

| Permissions | Math | Value |
|---|---|---|
| rwx | 4+2+1 | 7 |
| r-x | 4+0+1 | 5 |
| r-- | 4+0+0 | 4 |
| rw- | 4+2+0 | 6 |

So `rwxr-xr--` = **754**. Common values you'll see constantly:

- `755` — scripts, binaries, directories (owner full, everyone can read/execute)
- `644` — normal files, configs (owner can edit, others read)
- `600` — secrets, SSH private keys (owner only — SSH *refuses* keys that are more open!)
- `777` — everyone can do everything. Almost always wrong. A security review red flag.

### 4. chmod — change permissions

Symbolic (relative changes, like `+=` in code):

```bash
chmod u+x script.sh     # add execute for owner
chmod g-w notes.txt     # remove write from group
chmod o=r report.txt    # set others to exactly read
chmod a+r file.txt      # a = all three audiences
```

Numeric (absolute, like assignment):

```bash
chmod 755 deploy.sh
chmod 600 ~/.ssh/id_rsa
chmod -R 644 configs/   # -R = recursive (careful with dirs — they need x!)
```

### 5. Directories are special

For a directory: `r` = list contents (`ls`), `w` = create/delete files inside, `x` = *enter* it (`cd`) or access files within. A directory without `x` is like a locked room — you may know what's inside (`r`) but can't reach anything. That's why directories are `755`/`700`, not `644`.

### 6. chown / chgrp — change ownership

```bash
sudo chown alice file.txt          # change owner
sudo chown alice:devops file.txt   # owner AND group at once
sudo chgrp devops file.txt         # group only
sudo chown -R www-data:www-data /var/www/html   # classic web-server fix
```

Changing ownership requires root (`sudo`) — otherwise you could give your files to someone else and dodge disk quotas or blame.

### 7. Users & groups in one minute

- Every user has a UID; users are listed in `/etc/passwd`, groups in `/etc/group`
- `whoami` — your username; `id` — your UID, GID, and all groups
- `groups` — which groups you belong to
- Real-world example: to run Docker without sudo, admins add you to the `docker` group — that works because the Docker socket is group-owned by `docker`.

### Why this matters for SRE/DevOps

Half of "it works on my machine but not the server" incidents are permissions: nginx can't read the web root, a cron script isn't executable, SSH rejects a key at 644, an app running as the wrong user can't write logs. You'll debug this weekly.

---

## 🎬 Video (~30 min)

**[Linux Permissions Explained: Complete Guide to chmod, chown & Symbolic Links For DevOps & Cloud](https://www.youtube.com/watch?v=HACqkynCM6k)** — a DevOps/Cloud-focused walkthrough of exactly today's topic. If the link is unavailable, search YouTube for "Linux file permissions chmod chown KodeKloud".

---

## 🛠️ Hands-on lab (~55 min)

Use any Linux environment: WSL, a VM, or `docker run -it ubuntu bash`. No AWS resources today — nothing to clean up or pay for.

### Part A — Reading permissions (10 min)

1. Make a playground:
   ```bash
   mkdir -p ~/permlab && cd ~/permlab
   touch notes.txt secret.txt script.sh
   mkdir shared
   ```
2. Run `ls -l` and write down (on paper or a file) the permission string and octal value of each item. Note the `d` on `shared`.
3. Run `umask`. The default permissions of new files = `666 - umask`, directories = `777 - umask`. Does that match what you saw?

### Part B — chmod both ways (15 min)

4. Put a tiny script in `script.sh`:
   ```bash
   echo -e '#!/bin/bash\necho "Hello from $(whoami)"' > script.sh
   ./script.sh        # → Permission denied
   ```
5. Fix it symbolically: `chmod u+x script.sh && ./script.sh` — it runs.
6. Now set exact permissions numerically: `chmod 755 script.sh` then verify with `ls -l`.
7. Lock down the secret: `chmod 600 secret.txt`. Verify only owner can read/write.
8. Experiment: `chmod 000 notes.txt` then try `cat notes.txt`. Then restore with `chmod 644 notes.txt`. (Fun fact: root can still read it — root bypasses permission checks.)

### Part C — Directory permissions (10 min)

9. ```bash
   touch shared/inside.txt
   chmod -x shared          # remove execute from the directory
   ls shared                # r still lets you list…
   cat shared/inside.txt    # …but Permission denied — no x, can't enter
   chmod +x shared          # restore
   ```
10. Try `chmod -w shared` and then `touch shared/new.txt` — denied. Restore with `chmod +w shared`.

### Part D — Users, groups, ownership (20 min)

11. Inspect yourself: `whoami`, `id`, `groups`.
12. Create a user and group (needs sudo; in a Docker Ubuntu container you're already root — drop `sudo`):
    ```bash
    sudo groupadd devteam
    sudo useradd -m -G devteam bob
    id bob
    ```
13. Give a file to bob: `sudo chown bob:devteam notes.txt` then `ls -l notes.txt`.
14. Prove permissions work: `sudo chmod 600 notes.txt` then `cat notes.txt` as yourself → denied (you're not bob). Then `sudo -u bob cat notes.txt` → works.
15. Group collaboration: `sudo chmod 640 notes.txt`, add yourself to devteam (`sudo usermod -aG devteam $USER`), log out/in (or run `newgrp devteam`), and `cat notes.txt` → now works via group.

### Cleanup (local only)

```bash
sudo userdel -r bob
sudo groupdel devteam
rm -rf ~/permlab
```

---

## 💪 Daily challenge (~15 min)

Without looking anything up: create a directory `~/vault` containing a file `key.pem`, and set permissions so that:

1. Only you can enter, list, or modify `~/vault`
2. `key.pem` is readable/writable by you only (the exact permissions SSH would demand)
3. Then, in one command, verify both permission strings

Solution at the bottom. Don't peek until you've tried.

---

## 🔑 Key takeaways

- Permissions = 3 audiences (user/group/others) × 3 actions (read/write/execute); read them left to right in `ls -l`
- Numeric shorthand: r=4, w=2, x=1 → `755` scripts/dirs, `644` files, `600` secrets, never casually `777`
- On directories, `x` means "enter", `w` means "create/delete inside"
- `chown user:group file` changes ownership (root only); groups are how teams share files
- Most "Permission denied" incidents in production trace back to exactly these bits

## 👀 Tomorrow's preview

Day 4: Users & groups in depth — sudo, /etc/passwd & /etc/shadow, managing accounts like an admin.

---

## Solution (challenge)

```bash
mkdir -p ~/vault
touch ~/vault/key.pem
chmod 700 ~/vault        # rwx------ : only you can enter/list/modify
chmod 600 ~/vault/key.pem  # rw------- : owner read/write only
ls -ld ~/vault ~/vault/key.pem
```

Expected output:

```
drwx------ 2 shanu shanu 4096 Jul 13 10:00 /home/shanu/vault
-rw------- 1 shanu shanu    0 Jul 13 10:00 /home/shanu/vault/key.pem
```
