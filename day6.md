# Day 6 — Users, Groups & sudo

| | |
|---|---|
| **Day** | 6 |
| **Week** | 1 |
| **Phase** | Phase 1 — Linux & Scripting Foundations |
| **Topic** | Linux identity: users, groups, `sudo`, and privilege boundaries |
| **Estimated time** | ~1h 45m (35 min theory · 55 min lab · 15 min challenge) |

> Days 1–5 covered the shell, the filesystem hierarchy, navigation, file operations, and permissions (`chmod`/`chown`). Today we close the loop: permissions are meaningless until you understand **who** the `u`, `g`, and `o` in `rwxr-x---` actually refer to.

---

## 🎯 Learning objectives

By the end of today you will be able to:

1. Explain how Linux represents identity (UID/GID) and read `/etc/passwd`, `/etc/shadow`, and `/etc/group` fluently.
2. Create, modify, lock, and delete users and groups with `useradd`, `usermod`, `groupadd`, `gpasswd`, and `userdel`.
3. Distinguish **primary** vs **supplementary** groups and avoid the classic `usermod -G` data-loss trap.
4. Grant scoped root privileges safely with `sudo`, `visudo`, and drop-in files in `/etc/sudoers.d/`.
5. Build a shared team directory using group ownership + the setgid bit — the standard pattern for shared app/log directories on servers.

---

## 📚 Theory (~35 min)

### 1. Linux doesn't know your name

Here is the single most useful mental model for today: **the kernel has no idea what your username is.** It only tracks integers.

Every process runs with a numeric **UID** (user ID) and a set of numeric **GIDs** (group IDs). Every file on disk stores an owner UID and a group GID in its inode. Permission checks are pure integer comparison.

Usernames are a presentation-layer nicety — a lookup table that `ls`, `ps`, and your shell prompt consult so humans see `shanu` instead of `1000`.

> **Programming analogy:** UID is the primary key; username is a display column. Two rows can share a primary key value only by accident — and when they do, they *are* the same user as far as the kernel is concerned. This matters enormously the first time you mount an EBS volume or a Docker bind-mount created by a different machine: the files carry UID `1001`, and whoever happens to be UID `1001` on *this* box owns them.

Check your own identity:

```bash
id
```

```
uid=1000(shanu) gid=1000(shanu) groups=1000(shanu),27(sudo),999(docker)
```

Read that carefully — it says three things:

- `uid=1000(shanu)` — who I am.
- `gid=1000(shanu)` — my **primary** group (the group assigned to files I create).
- `groups=...` — all groups I belong to, primary plus **supplementary**.

That `999(docker)` is worth pausing on. Membership in the `docker` group is effectively root access, because you can run `docker run -v /:/host ...` and read or write anything on the host. Group membership is a security decision, not a convenience.

### 2. The three identity files

Linux stores account data in three flat, colon-delimited text files. No database, no daemon. You can read them with `cat`.

#### `/etc/passwd` — world-readable account records

```bash
grep '^shanu' /etc/passwd
```

```
shanu:x:1000:1000:Shanu J,,,:/home/shanu:/bin/bash
```

Seven fields, colon-separated:

| # | Field | Value above | Notes |
|---|-------|-------------|-------|
| 1 | Username | `shanu` | The display name |
| 2 | Password | `x` | Historical. `x` means "the real hash lives in `/etc/shadow`" |
| 3 | UID | `1000` | The number that actually matters |
| 4 | GID | `1000` | **Primary** group only |
| 5 | GECOS | `Shanu J,,,` | Free-text comment: full name, office, phone |
| 6 | Home dir | `/home/shanu` | Where the shell drops you at login |
| 7 | Login shell | `/bin/bash` | Or `/usr/sbin/nologin` to deny interactive login |

The name "passwd" is a fossil. Decades ago the password hash really did live in field 2 — but the file must be world-readable (every `ls -l` needs it to map UID→name), so every user could grab every hash and crack it offline. Hence the split.

#### `/etc/shadow` — root-only credentials and aging

```bash
sudo grep '^shanu' /etc/shadow
```

```
shanu:$y$j9T$Xk2...redacted...:20320:0:99999:7:::
```

Nine fields. The ones you'll actually use:

- **2** — the password hash. `$y$` = yescrypt, `$6$` = SHA-512. A `!` or `*` prefix means **locked** — no password will ever match, which is exactly what you want for service accounts.
- **3** — date of last password change, in days since 1970-01-01.
- **5** — max days before the password must be changed (`99999` ≈ never).
- **6** — days of warning before expiry.

You manage these with `chage`, not by hand-editing:

```bash
sudo chage -l shanu
```

```
Last password change                                    : Aug 10, 2026
Password expires                                        : never
Password inactive                                       : never
Account expires                                         : never
Minimum number of days between password change          : 0
Maximum number of days between password change          : 99999
Number of days of warning before password expires       : 7
```

`/etc/shadow` is mode `640`, owned `root:shadow`. If you ever see it world-readable on a server, that is a finding you escalate.

#### `/etc/group` — group definitions

```bash
grep -E '^(sudo|docker)' /etc/group
```

```
sudo:x:27:shanu,deploy
docker:x:999:shanu
```

Four fields: name, password placeholder, GID, and a comma-separated member list.

**Critical subtlety:** field 4 lists only **supplementary** members. Your *primary* group membership is recorded in `/etc/passwd` field 4, not here. So `grep shanu /etc/group` will often not show `shanu`'s own primary group. This trips up nearly everyone once. `id shanu` is the honest answer; grepping `/etc/group` is not.

### 3. Primary vs supplementary groups

| | Primary group | Supplementary groups |
|---|---|---|
| How many | Exactly one | Zero or many |
| Stored in | `/etc/passwd` field 4 | `/etc/group` member lists |
| What it does | Becomes the group owner of every file you create | Grants access to files owned by those groups |
| Changed with | `usermod -g` | `usermod -aG`, `gpasswd -a` |

Note the case: **`-g` is primary, `-G` is supplementary.** One letter, wildly different outcome.

### 4. Creating and modifying accounts

#### `useradd` vs `adduser`

On Debian/Ubuntu you'll meet both. `useradd` is the low-level, POSIX-standard binary present on every distro — no home directory, no password, no prompts unless you ask. `adduser` is a friendly Perl wrapper that exists only on Debian-family systems and asks you questions interactively.

**In automation, always use `useradd`.** Interactive prompts are poison in a provisioning script.

```bash
sudo useradd -m -s /bin/bash -c "Deploy Robot" -G docker deploy
```

- `-m` — create the home directory (**without this, `/home/deploy` is never created** and the user lands in a nonexistent cwd)
- `-s /bin/bash` — login shell
- `-c` — GECOS comment
- `-G docker` — supplementary groups at creation time

New accounts have no password and are locked by default. Set one, or leave it locked and use SSH keys:

```bash
sudo passwd deploy          # interactive
sudo passwd -l deploy       # lock  (prefixes hash with !)
sudo passwd -S deploy       # status
```

```
deploy L 08/17/2026 0 99999 7 -1
```

The `L` means locked. `P` means a usable password is set; `NP` means no password at all — which is far worse than locked, since some services will let a passwordless account straight in.

#### System accounts

Daemons need an identity but must never log in. Convention reserves UIDs below 1000 for these (see `UID_MIN 1000` in `/etc/login.defs`).

```bash
sudo useradd --system --no-create-home --shell /usr/sbin/nologin appsvc
id appsvc
```

```
uid=998(appsvc) gid=998(appsvc) groups=998(appsvc)
```

Setting the shell to `/usr/sbin/nologin` means even if someone gets the password, `ssh appsvc@host` immediately disconnects with "This account is currently not available." This is a habit worth forming now: **every process that doesn't need to be root should run as a dedicated, non-login system account.** It's the Linux equivalent of not running your app as database `admin`.

#### The `-a` trap

This is the single most common destructive mistake in Linux user management:

```bash
# ✅ APPEND deploy to the docker group
sudo usermod -aG docker deploy

# ❌ REPLACE deploy's entire supplementary group list with just docker
sudo usermod -G docker deploy
```

The second form silently drops the user from every other group — including `sudo`. Engineers have locked themselves out of production servers this way. `-G` without `-a` is a **set** operation, not an add.

The safer alternative, which has no footgun mode:

```bash
sudo gpasswd -a deploy docker    # add
sudo gpasswd -d deploy docker    # delete
```

**Important gotcha:** group changes don't apply to sessions that already exist. Your shell inherited its GID set at login and nothing can retroactively inject a new one. Log out and back in, or start a fresh login shell:

```bash
newgrp docker      # starts a subshell with docker as the active primary group
# or just: exit, then ssh back in
```

#### Deleting

```bash
sudo userdel deploy         # remove the account, keep /home/deploy
sudo userdel -r deploy      # remove the account AND home dir AND mail spool
```

On a real server, prefer `usermod -L` + `chage -E 0` (lock and expire) over deletion when someone leaves. Deleting frees the UID for reuse, and any files that user left behind elsewhere on the filesystem will silently transfer ownership to whoever gets that UID next.

### 5. `sudo` — scoped, audited privilege

The old way to become root was `su -`, which requires the root password and then hands you *unlimited* power with no record of who did what. `sudo` fixed both problems: you authenticate with **your own** password, you get only the privileges the policy grants you, and every invocation is logged.

```bash
sudo -l          # what am I allowed to run?
```

```
Matching Defaults entries for shanu on web-01:
    env_reset, mail_badpass, secure_path=/usr/local/sbin:/usr/local/bin:...

User shanu may run the following commands on web-01:
    (ALL : ALL) ALL
```

Make `sudo -l` a reflex on any unfamiliar box. It answers "what can I actually do here?" in one line.

#### How you get sudo

On Debian/Ubuntu: membership in the **`sudo`** group. On RHEL/Amazon Linux/Fedora: membership in the **`wheel`** group. Both are wired up by a line in `/etc/sudoers`:

```
%sudo   ALL=(ALL:ALL) ALL
```

The `%` prefix means "group". Read the rule left to right:

```
%sudo      ALL      = (ALL : ALL)     ALL
 │          │           │     │        └── which commands
 │          │           │     └── as which target group
 │          │           └── as which target user
 │          └── on which hosts this rule applies
 └── who this rule is about
```

So: *members of group `sudo`, on any host, may run any command as any user and any group.*

#### Editing sudoers — always with `visudo`

```bash
sudo visudo
```

`visudo` locks the file against concurrent edits and, crucially, **syntax-checks before saving**. A malformed `/etc/sudoers` makes `sudo` refuse to run at all — and if `sudo` is your only path to root, you have just bricked your access to that machine. On a cloud VM you'd be rebooting into single-user mode or attaching the root volume to a rescue instance. Never edit it with plain `vi`.

#### Drop-in files — the modern pattern

`/etc/sudoers` ends with:

```
#includedir /etc/sudoers.d
```

(That `#` is not a comment here — it's genuine sudoers syntax. Yes, it's confusing.)

Rather than editing the main file, drop a small purpose-built file in `/etc/sudoers.d/`. It's idempotent, easy for config management to manage, and trivially reversible:

```bash
echo 'deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart myapp, /usr/bin/systemctl status myapp' \
  | sudo tee /etc/sudoers.d/deploy-myapp
sudo chmod 0440 /etc/sudoers.d/deploy-myapp
sudo visudo -c -f /etc/sudoers.d/deploy-myapp
```

```
/etc/sudoers.d/deploy-myapp: parsed OK
```

Rules:

- Mode **must** be `0440` and owner `root:root`, or sudo ignores the file entirely.
- The filename **must not** contain a `.` or `~`, or it is silently skipped. `deploy-myapp` ✅, `deploy.conf` ❌.
- Always run `visudo -c -f <file>` afterwards. Always.
- **Write the path the user will actually invoke.** sudo matches command paths literally. On modern merged-`/usr` systems `/bin` is a symlink to `/usr/bin`, so both `/bin/tar` and `/usr/bin/tar` exist — but if your rule says `/bin/tar` and the user types `sudo tar`, their `PATH` resolves it to `/usr/bin/tar` and the rule **does not match**. Use the canonical `/usr/bin/...` form; confirm with `command -v <cmd>`.

This is exactly how AWS wires up EC2 — look at `/etc/sudoers.d/90-cloud-init-users` on any Ubuntu or Amazon Linux instance and you'll find the `ubuntu`/`ec2-user` NOPASSWD grant sitting right there.

#### `NOPASSWD` and command allow-lists

`NOPASSWD:` skips the password prompt — necessary for automation (a CI runner has no human to type a password) and dangerous everywhere else. Pair it with the narrowest possible command list.

A warning about narrowing that people get wrong: allow-listing a command that can execute *other* commands is the same as granting full root. `NOPASSWD: /usr/bin/vim` is root — `:!bash` from inside vim gives a root shell. Same for `find` (`-exec`), `awk` (`system()`), `less`, `tar --to-command`, and anything that takes a plugin path. Think about what the binary can be *made* to do, not what it's normally used for.

#### Auditing

Every `sudo` call is logged:

```bash
sudo journalctl -t sudo -n 5 --no-pager
```

```
Aug 17 09:14:02 web-01 sudo[4412]: shanu : TTY=pts/0 ; PWD=/home/shanu ; USER=root ; COMMAND=/usr/bin/systemctl restart nginx
```

That line — who, when, from where, as whom, what — is the reason `sudo` exists and `su` is discouraged. In an L3 support or on-call role, this log is often the first thing you read when asking "what changed?"

### 6. Shared directories and the setgid bit

Here's the real-world problem this solves. Two engineers both belong to group `devteam` and share `/srv/app`. Shanu creates a file there — it's owned `shanu:shanu` (his *primary* group), so his teammate can't write it. Every new file breaks the sharing.

The fix is the **setgid** bit on the directory:

```bash
sudo chgrp devteam /srv/app
sudo chmod 2775 /srv/app
ls -ld /srv/app
```

```
drwxrwsr-x 2 root devteam 4096 Aug 17 09:20 /srv/app
```

Note the **`s`** where the group `x` normally sits. The leading `2` in `2775` is setgid. Its effect on a **directory**: every file or subdirectory created inside inherits the directory's group instead of the creator's primary group. Subdirectories inherit the setgid bit too, so it propagates down the tree.

(On a *file*, setgid means something entirely different — run with the group's privileges. Same bit, different meaning depending on the inode type. Don't set it on files unless you know exactly why.)

Combine with a group-friendly umask and you have the standard shared-directory pattern used for app deploy dirs, shared log dirs, and build artifact caches everywhere.

---

## 🎬 Video

**Managing Users and Groups in Linux — Linux Tutorial**
Channel: **KodeKloud** · ~12 min
🔗 https://www.youtube.com/watch?v=bI3Ta0-7xCw

Short and dense — covers `useradd`/`usermod`/`groupadd` and the identity files with clear on-screen demos. Watch it before the lab; it'll make the commands feel familiar.

*Optional deeper dive if you have extra time (~14 min):* [Linux Users & Groups Explained: /etc/passwd, /etc/shadow, /etc/group](https://www.youtube.com/watch?v=RN5_TIVk5RA) — good visual walkthrough of the file formats.

---

## 🛠️ Hands-on lab (~55 min)

**Scenario:** You're setting up a small application server. You need a `devteam` group with two engineers sharing a directory, plus a locked-down `deploy` service account that CI will use to restart the app — with no password and no interactive login.

### Environment

Use **Docker** — it gives you a throwaway root environment, so mistakes cost nothing. No AWS resources are created in this lab, so there is nothing billable, but a cleanup section is included at the end regardless.

```bash
docker run -it --rm --name day6 ubuntu:24.04 bash
apt-get update -qq && apt-get install -y -qq sudo vim nano less > /dev/null
echo ready
```

You are now `root` inside the container. `sudo` is installed but you won't need it for most steps — you're already root. Where the theory showed `sudo <cmd>`, just run `<cmd>`.

> **Alternatives:** a Multipass/VirtualBox Ubuntu VM, WSL2, or an EC2 t2.micro/t3.micro on Free Tier all work. Do **not** run this on your daily-driver machine — you'll be editing `/etc/sudoers`.

---

### Part A — Explore existing identity (8 min)

**1.** Look at yourself and the system's account inventory.

```bash
id
whoami
```
Expected: `uid=0(root) gid=0(root) groups=0(root)`.

**2.** List every *human* account (UID ≥ 1000) using `awk` on the `:` delimiter — a preview of Week 3.

```bash
awk -F: '$3 >= 1000 && $3 < 65534 { print $1, $3, $7 }' /etc/passwd
```
On a fresh Ubuntu 24.04 image you'll see one entry: `ubuntu 1000 /bin/bash`.

**3.** Now list the *system* accounts and note their shells.

```bash
awk -F: '$3 < 1000 { printf "%-18s %-5s %s\n", $1, $3, $7 }' /etc/passwd | head -12
```
Almost every one ends in `/usr/sbin/nologin` or `/bin/false`. That's the principle from §4 applied consistently across the whole OS.

**4.** Inspect the permissions on the identity files.

```bash
ls -l /etc/passwd /etc/shadow /etc/group
```
```
-rw-r--r-- 1 root root   1136 Aug 17 09:00 /etc/passwd
-rw-r----- 1 root shadow  677 Aug 17 09:00 /etc/shadow
-rw-r--r-- 1 root root    634 Aug 17 09:00 /etc/group
```
✅ **Checkpoint:** you can explain why two are `644` and one is `640`.

---

### Part B — Create the team (12 min)

**5.** Create the shared group.

```bash
groupadd devteam
getent group devteam
```
```
devteam:x:1001:
```
Empty member list — expected, nobody's in it yet. (`getent` queries the full name-service stack, not just the flat file, so it also works when accounts come from LDAP or SSSD. Prefer it over `grep`.)

**6.** Create two engineers with home directories and bash shells.

```bash
useradd -m -s /bin/bash -c "Shanu J" shanu
useradd -m -s /bin/bash -c "Ravi K" ravi
```

**7.** Add both to `devteam` — using the append form.

```bash
usermod -aG devteam shanu
gpasswd -a ravi devteam
id shanu
id ravi
```
```
uid=1001(shanu) gid=1001(shanu) groups=1001(shanu),1001(devteam)
uid=1002(ravi) gid=1002(ravi) groups=1002(ravi),1001(devteam)
```
(Exact numbers will vary.) Note each user still has their own primary group.

**8.** Confirm the group file now lists both as supplementary members.

```bash
getent group devteam
```
```
devteam:x:1001:shanu,ravi
```

**9.** Set passwords so you can actually log in as them later.

```bash
echo 'shanu:LabPass123!' | chpasswd
echo 'ravi:LabPass123!' | chpasswd
passwd -S shanu
```
`chpasswd` reads `user:password` pairs on stdin — the scriptable alternative to interactive `passwd`. Expect `shanu P ...` (P = password set).

✅ **Checkpoint:** `id shanu` shows `devteam` in the groups list.

---

### Part C — Prove the `-G` trap is real (7 min)

This is the most valuable seven minutes of the lab. You're going to break something on purpose.

**10.** Put `shanu` in a second group and confirm he's in both.

```bash
groupadd builders
usermod -aG builders shanu
id -nG shanu
```
```
shanu devteam builders
```

**11.** Now run the dangerous form — omitting `-a`.

```bash
usermod -G builders shanu
id -nG shanu
```
```
shanu builders
```
🔥 **`devteam` is gone.** No warning, no confirmation, exit code 0. Imagine this had been the `sudo` group on a production host you can only reach via a bastion.

**12.** Repair it and lock the lesson in.

```bash
usermod -aG devteam shanu
id -nG shanu
```
```
shanu devteam builders
```

✅ **Checkpoint:** you have personally watched a group membership vanish. Your fingers will now type `-aG` automatically for the rest of your career.

---

### Part D — Shared directory with setgid (12 min)

**13.** Create the shared directory and hand it to the group.

```bash
mkdir -p /srv/app
chgrp devteam /srv/app
chmod 775 /srv/app
ls -ld /srv/app
```
```
drwxrwxr-x 2 root devteam 4096 Aug 17 09:25 /srv/app
```

**14.** Demonstrate the problem *before* fixing it. Create a file as `shanu`:

```bash
su - shanu -c 'touch /srv/app/from-shanu.txt'
ls -l /srv/app
```
```
-rw-rw-r-- 1 shanu shanu 0 Aug 17 09:26 from-shanu.txt
```
Group is `shanu`, not `devteam`. Ravi is in `devteam` — but that buys him nothing here, so he only gets "other" permissions (`r--`) and cannot write the file.

**15.** Confirm the failure explicitly:

```bash
su - ravi -c 'echo "ravi was here" >> /srv/app/from-shanu.txt'
```
```
bash: line 1: /srv/app/from-shanu.txt: Permission denied
```

**16.** Apply setgid.

```bash
chmod 2775 /srv/app
ls -ld /srv/app
```
```
drwxrwsr-x 2 root devteam 4096 Aug 17 09:26 /srv/app
```
The `s` in the group triad is your confirmation.

**17.** Create a new file and compare.

```bash
su - shanu -c 'touch /srv/app/after-setgid.txt'
ls -l /srv/app
```
```
-rw-rw-r-- 1 shanu devteam 0 Aug 17 09:27 after-setgid.txt
-rw-rw-r-- 1 shanu shanu   0 Aug 17 09:26 from-shanu.txt
```
The new file inherited `devteam`. The old one did **not** — setgid is not retroactive.

**18.** Now Ravi can collaborate:

```bash
su - ravi -c 'echo "ravi was here" >> /srv/app/after-setgid.txt'
cat /srv/app/after-setgid.txt
```
```
ravi was here
```

**19.** Fix the pre-existing file too — the standard remediation when you inherit a messy directory:

```bash
chgrp -R devteam /srv/app
chmod -R g+w /srv/app
ls -l /srv/app
```

✅ **Checkpoint:** both files are group `devteam` and group-writable, and both users can edit both.

---

### Part E — A locked-down deploy account with scoped sudo (14 min)

**20.** Create a service account: no password, no interactive shell, no home directory clutter.

```bash
useradd --system --shell /usr/sbin/nologin --home-dir /var/lib/deploy --create-home deploy
passwd -S deploy
id deploy
```
```
deploy L 08/17/2026 0 99999 7 -1
uid=999(deploy) gid=999(deploy) groups=999(deploy)
```
`L` = locked, and the UID is below 1000 (system range). Exactly what a daemon account should look like.

**21.** Prove it cannot log in interactively.

```bash
su - deploy
```
```
This account is currently not available.
```
That message comes from `/usr/sbin/nologin` itself. The account exists and can own files and run processes — it just can't be a person.

**22.** Grant it exactly two commands via a drop-in file.

```bash
cat > /etc/sudoers.d/deploy-app <<'EOF'
# CI deploy robot: restart and inspect the app service only.
deploy ALL=(root) NOPASSWD: /usr/bin/systemctl restart myapp, /usr/bin/systemctl status myapp
EOF
chmod 0440 /etc/sudoers.d/deploy-app
chown root:root /etc/sudoers.d/deploy-app
```

**23.** Validate the syntax — never skip this.

```bash
visudo -c -f /etc/sudoers.d/deploy-app
```
```
/etc/sudoers.d/deploy-app: parsed OK
```

**24.** Check what the policy actually grants:

```bash
sudo -l -U deploy
```
```
User deploy may run the following commands on <hostname>:
    (root) NOPASSWD: /usr/bin/systemctl restart myapp, /usr/bin/systemctl status myapp
```
Two commands. Not `ALL`. This is least privilege made concrete.

**25.** See what a *bad* filename does. Create a second rule with a dot in the name:

```bash
cat > /etc/sudoers.d/deploy.extra <<'EOF'
deploy ALL=(root) NOPASSWD: /usr/bin/whoami
EOF
chmod 0440 /etc/sudoers.d/deploy.extra
sudo -l -U deploy
```
`whoami` does **not** appear in the output — sudo skipped the whole file because of the `.`. No error, no warning. Rename it and watch it take effect:

```bash
mv /etc/sudoers.d/deploy.extra /etc/sudoers.d/deploy-extra
sudo -l -U deploy
```
Now `/usr/bin/whoami` is listed.

✅ **Checkpoint:** you can state the two silent-failure modes of `/etc/sudoers.d/` — wrong mode, and a `.` or `~` in the filename.

**26.** Review the audit trail. On a real VM every `sudo` invocation lands in `/var/log/auth.log` (Debian/Ubuntu), `/var/log/secure` (RHEL), or the journal. A bare container has no logging daemon, so expect this to come up empty — that's fine, just know where to look on a real host.

```bash
tail -5 /var/log/auth.log 2>/dev/null \
  || journalctl -t sudo -n 5 --no-pager 2>/dev/null \
  || echo "(no rsyslog/journald in this container — expected)"
```

---

### 🧹 Cleanup

**Docker (recommended path):** the container was started with `--rm`, so simply exit and everything is destroyed.

```bash
exit
docker ps -a | grep day6    # should return nothing
```

**If you used a VM or WSL** and want to undo the changes in place:

```bash
sudo rm -f /etc/sudoers.d/deploy-app /etc/sudoers.d/deploy-extra
sudo visudo -c                      # confirm sudoers is still valid BEFORE logging out
sudo userdel -r shanu 2>/dev/null   # careful: don't delete your own account!
sudo userdel -r ravi
sudo userdel -r deploy
sudo groupdel devteam
sudo groupdel builders
sudo rm -rf /srv/app
```

> ⚠️ Run `sudo visudo -c` **before** you close your session. If it reports an error, fix it while you still have a working root shell.

**AWS cost note:** this lab provisions no AWS resources, so there is nothing to bill. If you chose to run it on an EC2 instance instead of Docker, **terminate the instance** when you're done (`aws ec2 terminate-instances --instance-ids i-xxxx`) and confirm in the console that the instance state is `terminated` and no EBS volume was left behind — a stopped instance still bills for its attached EBS storage.

---

## 💪 Challenge (~15 min)

No instructions this time. Work it out from what you learned.

> **Task:** On a fresh Ubuntu container, create a service account named `backup-agent` that satisfies **all** of the following. Verify each requirement with a command that proves it.
>
> 1. It is a system account (UID below 1000).
> 2. It cannot log in interactively and has no usable password.
> 3. Its home directory is `/var/lib/backup-agent` and that directory exists and is owned by the account.
> 4. It belongs to a supplementary group named `backups`.
> 5. It — and **only** it — may run `rsync` and `tar` as root without a password (use the canonical paths from `command -v`).
> 6. It must **not** be able to run any other command via sudo.
> 7. Your sudoers configuration passes syntax validation.
>
> Bonus: create `/var/backups/archive` as a directory where any member of `backups` can write, and where every file created inside automatically belongs to the `backups` group.

Write down the commands before you run them. Solution is at the very bottom — don't scroll yet.

---

## 🔑 Key takeaways

1. **The kernel only knows numbers.** UID/GID are the real identity; usernames are a lookup convenience. This is why file ownership looks scrambled when you move volumes between machines.
2. **`-aG` appends, `-G` replaces.** Omitting `-a` silently strips every other group — the fastest way to lock yourself out of a server. Use `gpasswd -a` when you want a command with no footgun.
3. **Primary group lives in `/etc/passwd`, supplementary groups live in `/etc/group`.** `id <user>` is the only trustworthy answer; grepping `/etc/group` gives you half the picture.
4. **Never edit `/etc/sudoers` without `visudo`,** and prefer drop-in files in `/etc/sudoers.d/` — mode `0440`, no dots in the filename, always followed by `visudo -c -f`.
5. **Every service gets its own non-login system account with the narrowest possible sudo grant.** Allow-listing a command that can spawn a shell (`vim`, `find`, `awk`, `less`) is the same as granting full root.

---

## 👀 Next week's preview

**Day 7 — Week 1 Review:** a recap of the shell, filesystem, permissions, and identity, plus a 10-question self-quiz and a mini-project that combines everything into a hardened multi-user server setup.

---
---

## Solution

<details>
<summary>Challenge solution — try it yourself first</summary>

**Setup:**

```bash
docker run -it --rm ubuntu:24.04 bash
apt-get update -qq && apt-get install -y -qq sudo rsync > /dev/null
```

**1–4 — create the group and the account:**

```bash
groupadd backups

useradd --system \
        --shell /usr/sbin/nologin \
        --home-dir /var/lib/backup-agent \
        --create-home \
        --groups backups \
        backup-agent
```

`--system` puts the UID below 1000 and creates the account locked (no password hash). `--create-home` is needed because `--system` does not create a home directory by default.

**Verify 1–4:**

```bash
id backup-agent
```
```
uid=998(backup-agent) gid=998(backup-agent) groups=998(backup-agent),1001(backups)
```
UID 998 ✅ (< 1000), `backups` present ✅

```bash
passwd -S backup-agent
```
```
backup-agent L 08/17/2026 0 99999 7 -1
```
`L` = locked, no usable password ✅

```bash
getent passwd backup-agent
```
```
backup-agent:x:998:998::/var/lib/backup-agent:/usr/sbin/nologin
```
Shell is `nologin` ✅

```bash
su - backup-agent
```
```
This account is currently not available.
```
Cannot log in ✅

```bash
ls -ld /var/lib/backup-agent
```
```
drwxr-x--- 2 backup-agent backup-agent 4096 Aug 17 09:40 /var/lib/backup-agent
```
Home exists and is owned by the account ✅

**5–7 — scoped sudo:**

First confirm the real paths — don't guess:

```bash
command -v rsync tar
```
```
/usr/bin/rsync
/usr/bin/tar
```

```bash
cat > /etc/sudoers.d/backup-agent <<'EOF'
# Backup robot: may run rsync and tar as root, nothing else.
backup-agent ALL=(root) NOPASSWD: /usr/bin/rsync, /usr/bin/tar
EOF

chown root:root /etc/sudoers.d/backup-agent
chmod 0440 /etc/sudoers.d/backup-agent
```

Two things to notice: the filename has **no dot** (`backup-agent`, not `backup-agent.conf`), and the paths are the `/usr/bin` forms that `command -v` reported. Writing `/bin/tar` would look correct and quietly never match.

**Verify 7 (syntax):**

```bash
visudo -c -f /etc/sudoers.d/backup-agent
```
```
/etc/sudoers.d/backup-agent: parsed OK
```

**Verify 5 and 6 (exactly two commands, no more):**

```bash
sudo -l -U backup-agent
```
```
User backup-agent may run the following commands on 3f2a1b0c4d5e:
    (root) NOPASSWD: /usr/bin/rsync, /usr/bin/tar
```
Two entries, and no `ALL` ✅

Also confirm the account is not a member of the `sudo` group, which would override everything:

```bash
getent group sudo
```
```
sudo:x:27:ubuntu
```
`backup-agent` is absent ✅

**Bonus — shared, group-inheriting archive directory:**

```bash
mkdir -p /var/backups/archive
chgrp backups /var/backups/archive
chmod 2770 /var/backups/archive
ls -ld /var/backups/archive
```
```
drwxrws--- 2 root backups 4096 Aug 17 09:42 /var/backups/archive
```

- `2` → setgid: new files inherit group `backups`
- `770` → group members get full access, everyone else gets nothing
- The `s` in the group triad confirms setgid is on

**Prove the inheritance works.** `backup-agent` can't get a shell, so test with a temporary member:

```bash
useradd -m -s /bin/bash -G backups tester
su - tester -c 'touch /var/backups/archive/test.tar'
ls -l /var/backups/archive
```
```
-rw-rw-r-- 1 tester backups 0 Aug 17 09:43 test.tar
```
Group is `backups`, not `tester` ✅ — setgid did its job.

**Common mistakes on this challenge:**

| Mistake | Symptom |
|---|---|
| Used `useradd -m` without `--system` | UID lands at 1000+, fails requirement 1 |
| Named the file `backup-agent.conf` | Rule silently ignored; `sudo -l -U` shows nothing |
| Left the file at mode `0644` | Rule silently ignored (sudo requires `0440`) |
| Used `chmod 770` instead of `2770` | Files inherit the creator's group, not `backups` |
| Wrote `NOPASSWD: ALL` | Fails requirement 6 — that's full root |
| Forgot `--create-home` with `--system` | Home directory in `/etc/passwd` doesn't exist on disk |
| Wrote `/bin/tar` instead of `/usr/bin/tar` | Rule appears in `sudo -l` but never matches `sudo tar` |

**Cleanup:** `exit` — the `--rm` container is destroyed automatically.

</details>
