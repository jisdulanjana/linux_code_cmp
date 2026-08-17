# Day 5 — Linux File Permissions & Ownership (chmod, chown, umask)

**Week 1 · Phase 1 — Linux & Scripting Foundations**
**Topic:** File permissions, ownership, and default permission masks
**Estimated time:** ~1 h 50 min (35 min theory · 55 min lab · 15 min challenge)
**Assumes:** Days 1–4 (shell, filesystem hierarchy, navigation, file operations)

---

## 🎯 Learning objectives

- Read any `ls -l` line and decode the file type, permission bits, owner, and group.
- Change permissions with `chmod` in both symbolic (`u+x`) and numeric/octal (`755`) modes — and know when each is the better tool.
- Change ownership with `chown` / `chgrp` and explain why it needs `sudo`.
- Explain the *different* meaning of `r`, `w`, `x` on directories vs files (the #1 source of "Permission denied" confusion).
- Predict default permissions of new files using `umask`.

---

## 📚 Theory (~35 min)

### 1. Why permissions exist

Linux was built as a multi-user OS: many users, one machine, and the kernel must decide who may touch what. Every process you run (your shell, a web server, a CI job) runs *as* some user, and every file has an owner and a group. When a process touches a file, the kernel does an access check. In ops this is everywhere: nginx runs as `www-data` and must read your app files; your deploy pipeline writes artifacts as a `deploy` user; SSH flat-out refuses keys that other users can read. Most L1/L3 tickets that say "it worked on my machine" end at a permission check.

### 2. The permission model: a 9-bit bitmask

As a developer, think of permissions as a bitmask — like feature flags packed into an int. Every file has three permission sets, each with three bits:

```
owner (u)   group (g)   others (o)
 r w x       r w x       r w x
```

- `r` = read the file's contents
- `w` = modify the file's contents
- `x` = execute the file as a program

Three bits per set means each set is one octal digit: `r=4, w=2, x=1`, summed. `rwx` = 7, `r-x` = 5, `r--` = 4, `---` = 0. That's why you see `chmod 754`: it literally sets the bit pattern `111 101 100`.

### 3. Reading `ls -l`

```
$ ls -l deploy.sh
-rwxr-x--- 1 shanu devops 512 Jul 15 09:00 deploy.sh
```

Decode left to right:

```
-          file type: '-' regular file, 'd' directory, 'l' symlink
rwx        owner (shanu): read, write, execute
r-x        group (devops): read, execute
---        others: nothing
1          hard link count (ignore for now)
shanu      owning user
devops     owning group
```

**Crucial rule — first match wins.** The kernel checks in order: are you the owner? If yes, *only* owner bits apply. Not the owner but in the group? Only group bits apply. Otherwise: others bits. It does not "fall through" to a more permissive set. A file with `-r---w----` owned by `alice` means alice can only *read* it — even though the group can write. This gotcha shows up in real incidents.

### 4. `chmod` — changing permissions

**Symbolic mode** (relative changes — like `+=` on the bitmask):

```
$ chmod u+x deploy.sh      # add execute for owner
$ chmod g-w notes.txt      # remove write from group
$ chmod o= secret.key      # set others to nothing
$ chmod a+r README.md      # a = all three sets
$ chmod u+x,g+x run.sh     # combine with commas
```

**Numeric (octal) mode** (absolute assignment — like `=` on the bitmask):

```
$ chmod 755 script.sh      # rwxr-xr-x
$ chmod 644 app.conf       # rw-r--r--
$ chmod 600 id_rsa         # rw-------
$ chmod 700 ~/.ssh         # rwx------
```

Use symbolic when you want to tweak one bit without knowing the rest; use numeric when you want a known final state. Recipes worth memorizing:

| Mode | Meaning | Typical use |
|------|---------|-------------|
| 644  | rw-r--r-- | config files, docs |
| 600  | rw------- | secrets, SSH private keys |
| 755  | rwxr-xr-x | scripts, binaries, most directories |
| 700  | rwx------ | private directories (`~/.ssh`) |
| 750  | rwxr-x--- | app dirs shared with a service group |

`-R` applies recursively: `chmod -R 755 /var/www/html` (careful — recursive chmod on the wrong path is a classic self-inflicted outage).

### 5. Directories: same letters, different meanings

This is the part that trips up every newcomer:

- `r` on a directory = list the *names* inside (`ls`)
- `w` on a directory = create, delete, or rename entries inside
- `x` on a directory = *traverse* it — `cd` into it or access anything through it

Consequences that feel like bugs but aren't:

- A directory with `r` but no `x`: `ls` can print names but stat-ing files fails; `cd` fails.
- A directory with `x` but no `r`: you can't `ls`, but you *can* open a file inside if you know its exact name. (Web servers use this.)
- **Deleting a file is controlled by the *directory's* `w` bit, not the file's.** A read-only file in a writable directory can be deleted; a writable file in a read-only directory cannot. Deletion modifies the directory's list of entries — think of removing a key from a hash map: you need write access to the map, not to the value.

### 6. `chown` and `chgrp` — changing ownership

```
$ sudo chown appuser app.log            # change owner
$ sudo chown appuser:appgroup app.log   # owner and group
$ chgrp devops shared.txt               # group only (you must be a member)
$ sudo chown -R www-data:www-data /var/www/html
```

Giving a file away requires root — otherwise you could dodge disk quotas or plant files as other users — hence `sudo` (run one command as root; deep dive on users tomorrow). The `-R` recursive form is the standard fix after a deploy runs as the wrong user.

### 7. `umask` — where default permissions come from

New files start from base `666` and directories from `777`; the **umask** subtracts (masks off) bits. With the common default `022` (mask group/other write):

```
files:       666 - 022 -> 644  (rw-r--r--)
directories: 777 - 022 -> 755  (rwxr-xr-x)
```

Check yours with `umask`; set a stricter one with `umask 077` (new files become `600` — private by default). That's why new files are never born executable: the base for files is 666, so you always `chmod +x` scripts yourself.

*(Strictly it's a bitwise AND-NOT, not subtraction, but for normal masks the subtraction mental model works.)*

### 8. Special bits (awareness level only)

You'll meet these later, so just recognize them: **setuid** (run a binary as its owner — how `passwd` edits a root-owned file), **setgid** on directories (new files inherit the directory's group — team share folders), and the **sticky bit** (in `/tmp`, only a file's owner may delete it — shown as `drwxrwxrwt`). They form an optional fourth octal digit, e.g. `chmod 4755`.

---

## 🎬 Video (~20 min)

**Linux Crash Course — Understanding File & Directory Permissions** — Learn Linux TV, ~20 min
https://www.youtube.com/watch?v=4e669hSjaX8

Watch it after reading the theory; it reinforces `ls -l` decoding and chmod/chown with live demos.

---

## 🛠️ Hands-on lab (~55 min)

Works on any Linux: Ubuntu VM, WSL, or Docker (`docker run -it --rm ubuntu:24.04 bash`). Do the *predict → run → verify* steps for real — the prediction is where the learning happens.

> **Docker note:** in a container you start as **root**, and root bypasses permission checks — the "Permission denied" moments below simply won't happen. Create a normal user first and work as them: `useradd -m -s /bin/bash student && su - student` (these commands are tomorrow's topic; today just use them). For the two `chown` steps in Part D, `exit` back to root, run them *without* `sudo`, then `su - student` again.

### Part A — Set up and decode (10 min)

1. Create a lab area:

   ```bash
   mkdir -p ~/permlab/docs && cd ~/permlab
   touch notes.txt secret.key
   printf '#!/bin/bash\necho "Deployed by $USER at $(date)"\n' > deploy.sh
   echo "internal wiki" > docs/wiki.md
   ```

2. Inspect and decode every field out loud:

   ```bash
   ls -l
   ```

   Expected: files are `-rw-r--r--` (or `-rw-rw-r--` on some distros) and `docs` is `drwxr-xr-x`. Explain each field from theory §3.

3. Cleaner view of the octal values:

   ```bash
   stat -c '%a %A %U:%G %n' * docs/*
   ```

   Expected output like `644 -rw-r--r-- shanu:shanu notes.txt`.

### Part B — chmod on files (15 min)

4. Try to run the script before granting execute:

   ```bash
   ./deploy.sh
   ```

   Expected: `bash: ./deploy.sh: Permission denied`.

5. Fix it symbolically, then run it:

   ```bash
   chmod u+x deploy.sh
   ./deploy.sh
   ```

   Expected: `Deployed by shanu at ...`. Nuance: `bash deploy.sh` would have worked even without `x` — then *bash* is the executable and the script is just a file it reads.

6. Lock down the secret. **Predict the octal first**, then:

   ```bash
   chmod 600 secret.key
   stat -c '%a %A %n' secret.key
   ```

   Expected: `600 -rw-------`.

7. Symbolic practice — after each command predict the result, then verify with `ls -l notes.txt`:

   ```bash
   chmod g+w notes.txt    # rw-rw-r--
   chmod o-r notes.txt    # rw-rw----
   chmod a=r notes.txt    # r--r--r--
   chmod u+w notes.txt    # rw-r--r--  (back to sane)
   ```

### Part C — directory semantics (15 min)

8. Remove traverse from `docs` and poke it:

   ```bash
   chmod u-x docs
   cd docs          # expected: Permission denied
   cat docs/wiki.md # expected: Permission denied
   ls docs          # names may list, but with errors on some systems
   chmod u+x docs   # restore
   ```

9. The deletion paradox — a read-only file dies in a writable directory:

   ```bash
   touch docs/readonly.txt && chmod 444 docs/readonly.txt
   rm -f docs/readonly.txt && ls docs
   ```

   Expected: it's gone. Now the reverse — writable file, read-only directory:

   ```bash
   touch docs/victim.txt && chmod a-w docs
   rm -f docs/victim.txt   # expected: Permission denied
   chmod u+w docs && rm docs/victim.txt
   ```

   Lesson: deletion is governed by the **directory's** `w` bit.

### Part D — ownership (10 min)

10. Give a file to another user and feel the lockout (`nobody` exists on every distro; group is `nogroup` on Ubuntu/Debian, `nobody` on RHEL/Fedora):

    ```bash
    sudo chown nobody:nogroup notes.txt
    ls -l notes.txt
    echo "can I write?" >> notes.txt   # expected: Permission denied
    ```

11. Take it back and confirm write works again:

    ```bash
    sudo chown $USER:$USER notes.txt
    echo "mine again" >> notes.txt && tail -1 notes.txt
    ```

12. Real-world drill — fake SSH key hygiene:

    ```bash
    chmod 644 secret.key   # simulate the classic mistake
    chmod 600 secret.key   # the fix ssh would demand
    ```

    If a real key isn't `600`, ssh refuses it with `WARNING: UNPROTECTED PRIVATE KEY FILE!`.

### Part E — umask (5 min)

13. Predict, then verify:

    ```bash
    umask                        # e.g. 0002 or 0022
    touch fresh.txt && mkdir freshdir
    stat -c '%a %n' fresh.txt freshdir
    ```

    Check the math: `666 - umask` for the file, `777 - umask` for the dir.

14. Try a paranoid mask in a throwaway subshell:

    ```bash
    bash -c 'umask 077; touch private.txt; stat -c "%a %n" private.txt'
    ```

    Expected: `600 private.txt`.

### 🧹 Cleanup

No AWS resources today — nothing can bill you. Locally:

```bash
cd ~ && rm -rf ~/permlab
```

---

## 💪 Daily challenge (~15 min)

**The permission puzzle.** In a new directory, create `runner.sh`, `app.conf`, and a directory `shared/`, then make `ls -l` show exactly:

```
-rwx------  runner.sh
-rw-r-----  app.conf
drwxr-x--x  shared
```

Use exactly **one `chmod` per item**, numeric mode only.

**Bonus question (no terminal needed):** `report.txt` is owned by `bob`, group `devs`, mode `-rw----r--`. Alice is a member of `devs`. Can alice read the file? Reason it out before checking the solution.

*(Solution at the very bottom — attempt first!)*

---

## 🔑 Key takeaways

- Permissions are three octal digits — owner, group, others — each an `rwx` bitmask (`r=4, w=2, x=1`); `chmod` sets them symbolically (relative) or numerically (absolute).
- The kernel checks owner → group → others and **stops at the first match** — a stingy owner set beats a generous group set.
- On directories the letters change meaning: `r` = list names, `w` = create/delete entries, `x` = traverse. Deleting a file needs `w` on the *directory*, not the file.
- Ownership changes use `chown`/`chgrp`; giving files to other users requires root (`sudo`).
- New-file defaults come from `umask` (666/777 minus mask); keep secrets at `600` — ssh will hold you to it.

---

## 👀 Tomorrow

Day 6 — Users & groups: `/etc/passwd`, `/etc/shadow`, creating users and groups, and how `sudo` really works — then Day 7 wraps Week 1 with a review, quiz, and mini-project.

---

## Solution

**Puzzle:**

```bash
mkdir -p ~/puzzle && cd ~/puzzle
touch runner.sh app.conf && mkdir shared
chmod 700 runner.sh   # rwx------
chmod 640 app.conf    # rw-r-----
chmod 751 shared      # rwxr-x--x
ls -l                 # verify, then: cd ~ && rm -rf ~/puzzle
```

`751` on `shared` means group members can `cd` in and list; everyone else can traverse it (reach known filenames) but not list contents.

**Bonus:** **No.** Alice isn't the owner, so the kernel checks the group next. She *is* in `devs`, so group bits `---` apply and evaluation stops — the `r` for others is never consulted. First match wins. (Ironically, a user in *no* matching group could read it.)
