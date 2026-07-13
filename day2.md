# Day 2 / Week 1 / Phase 1 — Linux & Scripting Foundations

**Topic:** File operations — create, view, copy, move, delete; wildcards and `find`
**Estimated time:** 1.5–2 hours (Theory ~35 min · Video ~12 min · Lab ~50 min · Challenge ~15 min)
**Prerequisite:** Day 1 (navigation, paths, `man`)

---

## 🎯 Learning objectives

- Create, copy, move/rename, and delete files and directories with `touch`, `mkdir`, `cp`, `mv`, `rm`
- View and inspect files with `cat`, `less`, `head`, `tail -f`, `wc`, and `file`
- Use shell wildcards (globbing) to operate on many files at once
- Locate files anywhere on a system with `find`
- Build safe-deletion habits — Linux has no recycle bin

---

## 📚 Theory (~35 min)

### 1. Creating things

```bash
touch app.log                  # create an empty file (or update its timestamp if it exists)
mkdir project                  # create a directory
mkdir -p project/src/utils     # -p: create the whole nested path, no error if it exists
```

`mkdir -p` is the filesystem version of "ensure this object path exists" — you'll use it in every deploy script you ever write.

### 2. Copying and moving

```bash
cp notes.txt backup.txt            # copy a file
cp notes.txt project/              # copy INTO a directory (trailing / = intent check)
cp -r project project-copy         # -r: recursive, required for directories
mv backup.txt old-notes.txt        # rename (mv = move = rename, same operation)
mv old-notes.txt project/          # move into a directory
```

Mental model: `cp` is a deep copy — a second independent object on disk. `mv` within the same filesystem is a pointer update — only the directory entry changes, so it's instant even for a 10 GB file. That's why deploys often build in a temp dir, then `mv` into place: the switch is atomic.

Useful safety/visibility flags for both: `-i` (ask before overwrite), `-n` (never overwrite), `-v` (print what happened).

### 3. Deleting — respect this one

```bash
rm app.log                 # delete a file. Gone. Immediately. No recycle bin.
rm -i app.log              # ask first
rm -r project-copy         # recursive: delete a directory and contents
rmdir empty-dir            # only deletes if empty (a safety tool, not a limitation)
```

`rm -rf /some/path` (`-f` = force, no prompts) is the chainsaw of Unix. Fine when the path is right; career-changing when it's wrong. Rules that will serve you forever: run `ls` on the target first, prefer absolute paths in scripts, never `rm -rf` a path built from an empty variable. Entire production outages have started here.

### 4. Viewing files (the log-reading toolkit)

```bash
cat /etc/hostname          # print whole file — good for short files
less /var/log/syslog       # pager for big files: space=page, /=search, n=next, G=end, q=quit
head -n 20 app.log         # first 20 lines
tail -n 20 app.log         # last 20 lines
tail -f app.log            # FOLLOW: stream new lines as they're written  (Ctrl+C to stop)
wc -l app.log              # count lines
file mystery.bin           # what IS this? (text? binary? gzip?)
```

`tail -f` is the ops equivalent of watching console output — it's how you watch a service log live while you poke at it. `less` (not `cat`) is how you open anything big.

### 5. Wildcards (globbing) — bulk operations

```bash
ls *.log                   # every name ending in .log
ls app-?.log               # ? = exactly one character  (app-1.log, not app-10.log)
ls report-[0-9].txt        # character range
cp config.{yml,yml.bak}    # brace expansion → cp config.yml config.yml.bak
```

Key concept: the shell expands the pattern before the command runs. `rm *.log` never sees `*.log` — it sees the resulting file list, like string interpolation happening before a function call. Corollary: `echo *.log` is a free dry-run of what any glob will match. Globs are regex-lite: `*` here means "anything", not "repeat previous".

### 6. `find` — a query engine over the filesystem

```bash
find . -name "*.log"                   # by name, from current dir down
find /etc -type d -name "net*"         # -type f = files, d = directories
find . -size +10M                      # bigger than 10 MB
find /var/log -mtime -1                # modified in the last 24 hours
find . -type f -empty                  # empty files
find . -name "*.tmp" -delete           # find AND delete (test without -delete first!)
find . -name "*.conf" -exec grep -l "Port" {} \;   # run a command per result
```

Think of `find` as `SELECT path FROM filesystem WHERE ...`. The `-mtime`/`-size` filters make it your first-line incident tool: "what changed in the last hour?" and "what's eating the disk?" are both one-liners.

---

## 🎬 Video (~12 min)

**"60 Linux Commands you NEED to know (in 10 minutes)" — NetworkChuck**
https://www.youtube.com/watch?v=gd7BXuUQ91w

Rapid-fire recap that includes today's commands in real usage. Don't memorize — just notice how the file-operation commands combine. Anything unfamiliar beyond today's set is coming later this week.

---

## 🛠️ Hands-on lab (~50 min)

**Scenario:** simulate managing a small app's files the way you would on a real server. All local (WSL/VM/Docker from Day 1). **No AWS resources today.**

### Part A — Build the project skeleton

1. `cd ~ && mkdir -p day2-lab/myapp/{src,config,logs,releases}` — then verify the tree: `ls -R day2-lab`
2. `cd day2-lab/myapp`
3. Create some source and config files:

```bash
touch src/main.py src/utils.py src/helpers.py
echo "port: 8080" > config/app.yml        # > writes text into a file (full story in Week 3)
```

4. Check your work: `cat config/app.yml` and `ls -l src/`

### Part B — Releases with cp and mv

5. Back up the config before "editing" it: `cp -v config/app.yml config/app.yml.bak`
6. Simulate a release: `cp -r src releases/v1`
7. "Develop" a new version: `touch src/feature.py`, then release again: `cp -r src releases/v2`
8. Rename a module: `mv -v src/helpers.py src/handlers.py` — confirm with `ls src/`
9. Compare releases: `ls releases/v1 releases/v2` — v2 has `feature.py`, v1 doesn't. You've just implemented the core idea behind versioned deploys.

### Part C — Watch a live log

10. Start a fake app writing logs. Paste this loop exactly (loops are Week 3 — today just use it):

```bash
while true; do echo "$(date) INFO request handled" >> logs/app.log; sleep 2; done
```

11. Open a second terminal (new tab; in WSL just open another Ubuntu window), then:

```bash
cd ~/day2-lab/myapp && tail -f logs/app.log
```

Watch lines appear every 2 seconds. This is how you'll watch real services.

12. Stop both: `Ctrl+C` in each terminal. Inspect the damage: `wc -l logs/app.log`, `head -n 3 logs/app.log`, `less logs/app.log`.

### Part D — Bulk ops and find

13. Create clutter: `touch logs/app-{1,2,3}.log logs/debug.tmp logs/trace.tmp`
14. Dry-run a glob: `echo logs/*.tmp` — then delete: `rm -v logs/*.tmp`
15. Find every `.py` file: `find . -name "*.py"` — count them: `find . -name "*.py" | wc -l`
16. Find files changed in the last 10 minutes: `find . -mmin -10 -type f`
17. Find empty files: `find . -type f -empty` (your touched files) — this is how you spot broken log rotation or failed downloads.

### Part E — Cleanup

18. `cd ~`, dry-run first: `ls day2-lab`, then `rm -rf day2-lab`. Verify: `ls day2-lab` → "No such file or directory". (Local files only; nothing in AWS to clean up.)

---

## 💪 Daily challenge (~15 min)

Recreate a small mess, then clean it with as few commands as possible — no instructions, no peeking:

```bash
mkdir -p ~/challenge && cd ~/challenge
touch report-{1..9}.txt data.csv notes.md scratch-{a,b,c}.tmp
```

Your tasks, in order:

1. Make a backup directory named `backup-2026-07-12` containing a copy of every `.txt` file — in one command (after creating the directory).
2. Delete all `.tmp` files — in one command — but prove what would be deleted before deleting.
3. Rename `notes.md` to `README.md`.

*(Solution at the very bottom.)*

---

## 🔑 Key takeaways

- `mv` renames/moves instantly (pointer update); `cp -r` deep-copies; both take `-i`/`-v` for safety and visibility.
- `rm` is forever — dry-run with `ls`/`echo` first, and treat `rm -rf` like a loaded chainsaw.
- `less` for reading big files, `tail -f` for watching live logs — your two most-used inspection tools.
- The shell expands globs before the command runs; `echo <pattern>` previews any glob safely.
- `find` = SQL for the filesystem: filter by name, type, size, or modification time, then `-exec`/`-delete`.

---

## 👀 Tomorrow's preview

Day 3: permissions — decoding `rwxr-xr-x`, `chmod`, `chown`, and why your script says "Permission denied".

---

## Solution (challenge)

```bash
cd ~/challenge
# 1. create dir, then one command to copy all .txt files
mkdir backup-2026-07-12
cp *.txt backup-2026-07-12/          # or: cp report-*.txt backup-2026-07-12/

# 2. preview, then delete
echo *.tmp                            # dry-run: scratch-a.tmp scratch-b.tmp scratch-c.tmp
rm -v *.tmp                           # (find . -name "*.tmp" -delete also works)

# 3. rename
mv notes.md README.md

# cleanup when done
cd ~ && rm -rf ~/challenge
```
