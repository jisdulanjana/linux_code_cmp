# Day 8 — Linux Processes & Signals

| | |
|---|---|
| **Day** | 8 |
| **Week** | 2 |
| **Phase** | Phase 1 — Linux & Scripting Foundations |
| **Topic** | Processes: lifecycle, `ps`/`top`/`htop`, signals, jobs, priorities |
| **Estimated time** | ~1h 45m (35 min theory · 55 min lab · 15 min challenge) |

> _Note: no prior lesson files were found in the outputs folder, so the day number was derived from the scheduled fallback (Day 6 = 2026-08-17 → Day 8 = 2026-08-31). Week 1 (Linux basics, filesystem, permissions) is assumed complete._

---

## 🎯 Learning objectives

By the end of today you will be able to:

1. Explain what a process is, how it is created (fork/exec), and read the process tree — including PID, PPID, and state codes.
2. Inspect running processes with `ps`, `top`, and `htop`, and sort/filter to find the process eating your CPU or RAM.
3. Send signals with `kill`, `pkill`, and `killall`, and explain why `SIGTERM` is almost always the right first choice and `SIGKILL` the last resort.
4. Control foreground/background jobs with `&`, `Ctrl+Z`, `jobs`, `bg`, `fg`, and `nohup`.
5. Adjust process priority with `nice`/`renice`, and describe what the OOM killer does when memory runs out.

---

## 📚 Theory (~35 min)

### 1. What a process actually is

You already know a **program** — a file on disk, like `/usr/bin/python3`. A **process** is that program *loaded into memory and running*, with its own state.

If you come from application development, the mental model is close to an **object instance**:

```
program (file on disk)   ≈  class definition
process (running)        ≈  instance of that class
```

One program can have many processes — think of a `class Server` you instantiate 4 times. Run `python3` in three terminals and you have three processes, three PIDs, three separate memory spaces.

Each process carries:

| Attribute | What it means | Programming analogy |
|---|---|---|
| **PID** | Process ID — unique integer | object identity / memory address |
| **PPID** | Parent PID — who started it | the caller's stack frame |
| **UID/GID** | Which user/group it runs as | the security principal / auth context |
| **State** | Running, sleeping, zombie… | thread state (RUNNABLE, WAITING…) |
| **Memory** | Its own virtual address space | heap isolation between instances |
| **File descriptors** | Open files, sockets, pipes (0=stdin, 1=stdout, 2=stderr) | open handles / streams |
| **Working directory** | Where relative paths resolve from | `process.cwd()` |
| **Environment** | `KEY=value` pairs | config injected at construction |
| **Exit code** | 0 = success, 1–255 = failure | `return` value from `main()` |

### 2. How processes are born: fork + exec

Linux has essentially **one** way to create a process, and it looks strange the first time:

1. **`fork()`** — the parent process clones itself. Now there are two nearly identical processes; the child gets a new PID.
2. **`exec()`** — the child replaces its own program image with a different binary.

So when you type `ls` in bash: bash forks a copy of itself, and that copy execs `/usr/bin/ls`. Bash then `wait()`s for the child to exit and collects its exit code — which is what `$?` gives you.

This is why **every process has a parent**, forming a tree. The root of the tree is **PID 1**, which on modern distros is `systemd` (Day 9's topic). PID 1 is started by the kernel at boot and adopts any orphaned process.

See the tree yourself:

```bash
pstree -p | head -20
```

Expected output (abridged, Ubuntu):

```
systemd(1)─┬─ModemManager(812)─┬─{ModemManager}(823)
           │                   └─{ModemManager}(829)
           ├─cron(795)
           ├─sshd(1043)───sshd(1587)───sshd(1652)───bash(1653)───pstree(1789)
           ├─systemd-journal(312)
           └─systemd-logind(824)
```

Read the last branch right-to-left: your `pstree` was forked by `bash`, which was forked by an `sshd` session, which traces back to `systemd`. That chain is the whole model.

### 3. Process states

The **STAT** column in `ps` is a compact status code. The letters that matter:

| Code | Name | Meaning |
|---|---|---|
| `R` | Running / runnable | On the CPU, or queued and ready for it |
| `S` | Interruptible sleep | Waiting for something (I/O, network, timer) and can be woken by a signal — **most processes are here most of the time** |
| `D` | Uninterruptible sleep | Blocked in a kernel call, usually disk or NFS I/O. **Cannot be killed, not even with `-9`.** Lots of `D` = your storage is the bottleneck |
| `T` | Stopped | Suspended (you hit `Ctrl+Z`, or it got `SIGSTOP`) |
| `Z` | Zombie | Finished, but the parent hasn't collected its exit code yet |
| `I` | Idle | Idle kernel thread |

Extra modifier characters may follow: `s` (session leader), `l` (multi-threaded), `+` (in the foreground process group), `<` (high priority), `N` (low priority). So `Ssl` means "sleeping, session leader, multi-threaded" — very normal for a daemon.

**Zombies, briefly:** a zombie is not a leak of memory — it's a leak of a *slot in the process table*, holding only the exit status. It disappears the instant the parent calls `wait()`. You cannot kill a zombie (it's already dead); you fix it by fixing or restarting the **parent**. A handful of zombies is noise; thousands means a parent has a bug. This is a classic L3 support finding.

### 4. `ps` — the snapshot

`ps` prints a **point-in-time snapshot**. Its flag syntax is famously inconsistent (it supports BSD, UNIX, and GNU styles), so memorise two invocations and move on:

```bash
ps aux          # BSD style — everything, with user and %CPU/%MEM
ps -ef          # UNIX style — everything, with PPID
```

`ps aux` output:

```
USER   PID %CPU %MEM    VSZ   RSS TTY STAT START   TIME COMMAND
root     1  0.0  0.6 168404 12208 ?   Ss   09:14   0:02 /sbin/init
root   312  0.0  0.4  50560  8104 ?   Ss   09:14   0:01 /lib/systemd/systemd-journald
shanu 1653  0.0  0.2   9204  5100 pts/0 Ss  10:31   0:00 -bash
shanu 1801 97.3  0.1   7940  2048 pts/0 R+  10:44   0:19 ./cpu_burner.sh
```

Columns worth knowing:

- **VSZ** — *virtual* size in KB: everything the process has mapped, including memory it never touched and shared libraries. Almost always misleadingly huge. Ignore it.
- **RSS** — *resident set size* in KB: physical RAM actually in use. **This is the number you look at.** (It double-counts shared libraries across processes, so summing RSS overestimates total usage.)
- **%CPU** — CPU time / wall time since the process started, so a long-lived process that was busy an hour ago shows a low number. It is *not* "CPU right now" — for that, use `top`.
- **TTY** — controlling terminal. `?` means no terminal, i.e. a daemon.
- **TIME** — cumulative CPU time consumed.

Two flags that make `ps` genuinely useful in ops:

```bash
# Sort by memory, top 6
ps aux --sort=-%mem | head -6

# Sort by CPU, top 6
ps aux --sort=-%cpu | head -6

# Pick exactly the columns you want (great for scripts)
ps -eo pid,ppid,user,stat,rss,etime,comm --sort=-rss | head -6
```

```
    PID    PPID USER     STAT   RSS     ELAPSED COMMAND
   2104     991 mysql    Ssl  412300    02:11:47 mysqld
   1902       1 shanu    Ssl   96120    01:04:03 node
```

`etime` (elapsed wall-clock time since start) is a quiet superpower: "how long has this been running?" answers half of all incident questions. Also useful: `ps -eo pid,comm,etimes` gives elapsed time in raw **seconds**, which is easy to compare in a script.

Find a process by name without eyeballing:

```bash
pgrep -a nginx        # list PIDs + full command lines matching "nginx"
pgrep -u shanu -a     # everything owned by user shanu
```

### 5. `top` and `htop` — the live view

`top` is `ps` on a refresh loop. Run it and read the header:

```
top - 10:47:02 up 1:33,  2 users,  load average: 1.42, 0.86, 0.41
Tasks: 141 total,   2 running, 139 sleeping,   0 stopped,   0 zombie
%Cpu(s): 47.3 us,  4.1 sy,  0.0 ni, 47.9 id,  0.4 wa,  0.0 hi,  0.3 si,  0.0 st
MiB Mem :   1966.4 total,    182.1 free,    741.9 used,   1042.4 buff/cache
MiB Swap:      0.0 total,      0.0 free,      0.0 used.   1067.3 avail Mem
```

**Load average (1, 5, 15 minutes)** is the single most misread number in Linux. It is *not* a percentage. It is the average number of processes that are running **or waiting** (including waiting on disk I/O). Compare it to your core count:

- 2 cores, load `1.42` → roughly 70% busy. Fine.
- 2 cores, load `8.00` → four times more work queued than the machine can do. Things are slow.
- Load rising while CPU is idle → the queue is **I/O-bound**, not CPU-bound. Look at the `wa` number.

Check your core count with `nproc`.

**The `%Cpu(s)` line**, field by field:

- `us` — user space (your application code)
- `sy` — kernel/system (syscalls; high `sy` often means excessive I/O or context switching)
- `ni` — user processes with a modified nice value
- `id` — idle
- `wa` — **I/O wait**: CPU idle because it's waiting on disk/network. Persistently high `wa` = storage problem, not a CPU problem
- `st` — **steal**: your VM wanted CPU but the hypervisor gave it to someone else. On an EC2 burstable instance (t2/t3), sustained `st` means you've exhausted your CPU credits — a very common AWS surprise

**`buff/cache`** is the reason "Linux is using all my RAM!" is usually a false alarm. The kernel caches disk data in otherwise-free RAM and gives it back the moment an application needs it. The number to trust is **`avail Mem`**, not `free`.

Keys inside `top`: `P` sort by CPU · `M` sort by memory · `1` show each CPU core separately · `k` kill a process · `u` filter by user · `c` show full command line · `q` quit.

**`htop`** is the same information, colourised and interactive — scrollable, mouse-clickable, `F9` opens a signal menu, `F5` gives a tree view. Install it (`sudo apt install htop`) and use it for interactive work; keep `top` in your head for machines where you can't install anything.

### 6. Signals — how you talk to a running process

A **signal** is a tiny asynchronous message the kernel delivers to a process. Think of it as an interrupt or an event you can't ignore in your event loop — the process either has a handler registered for it or gets the kernel's default behaviour.

The signals that matter day to day:

| # | Name | Default behaviour | When you use it |
|---|---|---|---|
| 1 | `SIGHUP` | Terminate | Historically "terminal hung up". Now conventionally means **"reload your config"** — nginx, sshd, rsyslog all use it |
| 2 | `SIGINT` | Terminate | What `Ctrl+C` sends. Polite interrupt |
| 9 | `SIGKILL` | Terminate — **cannot be caught or ignored** | Last resort. The process gets **no chance to clean up**: no flushing buffers, no closing DB connections, no removing lock files |
| 15 | `SIGTERM` | Terminate | **The default for `kill`. Always try this first.** Says "please shut down"; well-written programs catch it and exit cleanly |
| 18 | `SIGCONT` | Continue | Resume a stopped process |
| 19 | `SIGSTOP` | Stop — **cannot be caught** | Freeze a process without killing it |
| 20 | `SIGTSTP` | Stop | What `Ctrl+Z` sends (this one *can* be caught) |

See the full list with `kill -l`.

The `SIGTERM` → `SIGKILL` distinction is the whole lesson in one idea, and it will follow you all year:

```
SIGTERM  →  "finish the request, flush the log, close the connection, then exit."
SIGKILL  →  process vanishes mid-write. Corrupt files. Stale locks. Orphaned children.
```

This is exactly why Docker's `docker stop` sends `SIGTERM`, waits 10 seconds, *then* sends `SIGKILL` — and why Kubernetes pods have a `terminationGracePeriodSeconds`. Same pattern, different layer. `systemd` does it too. You'll meet this again in Week 13 and Week 19.

Sending signals:

```bash
kill 1801                 # SIGTERM (default) to PID 1801
kill -15 1801             # identical, explicit
kill -TERM 1801           # identical, by name
kill -9 1801              # SIGKILL — only after SIGTERM failed
kill -HUP 991             # tell PID 991 to reload its config

pkill -f cpu_burner       # by command-line pattern (-f matches the full line)
pkill -u shanu node       # every "node" process owned by shanu
killall nginx             # every process named exactly "nginx"
```

⚠️ `pkill -f` and `killall` match broadly. On a shared or production host, **always run `pgrep -af <pattern>` first** to see exactly what you're about to kill. Typing `pkill -f api` when a colleague is running `rapid-api-tests` is how you become an incident.

The correct escalation, always:

```bash
kill <PID>                # 1. ask nicely
sleep 5                   # 2. give it a chance
ps -p <PID> || echo gone  # 3. check
kill -9 <PID>             # 4. only now, force it
```

If `kill -9` *also* doesn't work, the process is almost certainly in `D` state (uninterruptible disk sleep). No signal can reach it — you're waiting on the storage layer, or rebooting.

### 7. Jobs: foreground, background, and surviving logout

Your shell manages **jobs** — process groups it started:

```bash
sleep 300 &          # start in the background; shell prints [1] 2044
jobs                 # list this shell's jobs
fg %1                # bring job 1 to the foreground
# Ctrl+Z             # suspend the foreground job (sends SIGTSTP → state T)
bg %1                # resume job 1, in the background
```

The catch: background jobs are still children of your shell. Close the terminal and they receive `SIGHUP` and die. Two fixes:

```bash
nohup ./long_backup.sh &        # immune to SIGHUP; stdout → nohup.out
./long_backup.sh & disown       # detach it from the shell's job table
```

For real work — a long migration over SSH on a flaky connection — use **`tmux`** or **`screen`** instead. They keep a whole terminal session alive server-side that you can reattach to:

```bash
tmux new -s migration      # start a named session
# Ctrl+B then D            # detach — the work keeps running
tmux attach -t migration   # reattach later, from anywhere
```

Learn `tmux` early. Every ops engineer uses it daily.

### 8. Priorities: `nice` and `renice`

Every process has a **nice value** from `-20` (greediest) to `+19` (most generous). Higher nice = *nicer to others* = **lower** priority. Default is `0`.

```bash
nice -n 10 ./batch_job.sh        # start it de-prioritised
renice -n 5 -p 1801              # change a running process
renice -n 5 -u shanu             # everything owned by a user
```

Only root can assign a **negative** nice value (i.e. raise priority). Nice only matters when the CPU is contended — with an idle CPU, a `+19` process runs at full speed.

### 9. The OOM killer

When Linux truly runs out of memory, the kernel's **Out-Of-Memory killer** picks a process and terminates it with `SIGKILL`. It scores candidates roughly by memory footprint, so it usually takes down your biggest process — often the database or the app server you cared most about.

The symptom is distinctive: a service disappears with **no error in its own logs**, because it was killed without warning. The evidence is in the kernel log:

```bash
sudo dmesg -T | grep -i -E 'out of memory|killed process'
```

```
[Mon Aug 31 10:52:14 2026] Out of memory: Killed process 2104 (mysqld)
  total-vm:1842332kB, anon-rss:1210044kB, file-rss:0kB, shmem-rss:0kB
```

"The app died silently, nothing in the logs" → **check `dmesg` for the OOM killer** is a reflex worth building now. It will save you hours in Week 32.

---

## 🎬 Video

**KILL Linux processes!! (also manage them) // Linux for Hackers // EP 7** — NetworkChuck (~15–20 min)

🔗 https://www.youtube.com/watch?v=LfC6pv8VISk

Covers `ps`, `top`/`htop`, foreground vs background jobs, and `kill`/signals at a comfortable pace. Watch it before or after the theory — either order works.

_Optional deeper dive if you have extra time:_ **Linux Process Management Explained | ps, top, htop, jobs, kill & Background Processes** — https://www.youtube.com/watch?v=8Li0eC8pxWk

---

## 🛠️ Hands-on lab (~55 min)

**Environment:** any Linux shell — a local VM, WSL2, an EC2 t2.micro/t3.micro on Free Tier, or a container started with `docker run -it --rm ubuntu:22.04 bash`.

**No AWS resources are created in this lab, so there is nothing to clean up and no charges.** If you choose to run it on an EC2 instance, jump to the **Cleanup** section at the end.

Setup (Debian/Ubuntu):

```bash
sudo apt update && sudo apt install -y htop procps psmisc
mkdir -p ~/day8 && cd ~/day8
```

(`procps` provides `ps`/`top`/`pgrep`; `psmisc` provides `pstree`/`killall`. On RHEL/Amazon Linux use `sudo yum install -y htop procps-ng psmisc`.)

---

### Part A — Read the process tree (8 min)

1. Find your own shell's PID and its parent:

   ```bash
   echo "my shell PID: $$"
   ps -p $$ -o pid,ppid,user,stat,etime,cmd
   ```

2. Walk up the tree — take the PPID from above and inspect it, then repeat until you reach PID 1:

   ```bash
   ps -p <PPID_FROM_ABOVE> -o pid,ppid,user,stat,cmd
   ```

   Keep going. **Write down the chain you find** (e.g. `bash → sshd → sshd → systemd`).

3. Confirm what PID 1 is on this machine:

   ```bash
   ps -p 1 -o pid,comm,cmd
   pstree -p | head -15
   ```

4. Count processes and see the busiest ones:

   ```bash
   ps -e --no-headers | wc -l
   ps -eo pid,user,stat,rss,etime,comm --sort=-rss | head -8
   ```

   ✅ **Checkpoint:** you can name PID 1 and trace your shell back to it.

---

### Part B — Create a CPU hog and watch it (10 min)

5. Write a deliberately wasteful script:

   ```bash
   cat > cpu_burner.sh <<'EOF'
   #!/bin/bash
   echo "burner started, PID $$"
   while true; do :; done
   EOF
   chmod +x cpu_burner.sh
   ```

   (`:` is the shell's no-op builtin, so this is a pure busy-loop.)

6. Run it in the background and capture the PID:

   ```bash
   ./cpu_burner.sh &
   BURNER=$!
   echo "burner PID is $BURNER"
   ```

   `$!` holds the PID of the most recent background job — remember this one, it's used constantly in scripts.

7. Observe it three different ways:

   ```bash
   ps -p $BURNER -o pid,ppid,stat,%cpu,%mem,etime,comm
   top -b -n 1 | head -12
   uptime
   ```

   `top -b -n 1` runs top in **batch mode** for one iteration — that's how you get top's data into a file or a pipe.

8. Now watch it live. Run `htop`, press `F6` and sort by `PERCENT_CPU`, find `cpu_burner.sh`, then press `F5` for tree view and notice it hanging off your `bash`. Quit with `q`.

9. Check the load average climbing:

   ```bash
   nproc              # how many cores you have
   sleep 60; uptime   # give the 1-min average time to react
   ```

   ✅ **Checkpoint:** the 1-minute load average is now noticeably higher — compare it against your core count.

---

### Part C — Signals, the right way and the wrong way (15 min)

10. Write a script that **handles** `SIGTERM`, so you can see graceful shutdown for yourself:

    ```bash
    cat > graceful.sh <<'EOF'
    #!/bin/bash
    cleanup() {
      echo "$(date '+%T') caught SIGTERM — flushing and exiting cleanly" | tee -a ~/day8/graceful.log
      rm -f ~/day8/app.lock
      exit 0
    }
    trap cleanup SIGTERM

    touch ~/day8/app.lock
    echo "$(date '+%T') started, PID $$, lock created" | tee -a ~/day8/graceful.log
    while true; do sleep 1; done
    EOF
    chmod +x graceful.sh
    ```

    `trap <function> <SIGNAL>` is bash's signal handler registration — the shell equivalent of `process.on('SIGTERM', ...)`. You'll use it in every production script you write.

11. Run it, then send `SIGTERM`:

    ```bash
    ./graceful.sh &
    GPID=$!
    sleep 2
    ls -l ~/day8/app.lock     # the lock exists
    kill $GPID                # SIGTERM
    sleep 2
    cat ~/day8/graceful.log
    ls -l ~/day8/app.lock     # should now be gone
    ```

    Expected:

    ```
    10:58:31 started, PID 2301, lock created
    10:58:35 caught SIGTERM — flushing and exiting cleanly
    ls: cannot access '/home/shanu/day8/app.lock': No such file or directory
    ```

12. Now do it the brutal way and compare:

    ```bash
    ./graceful.sh &
    GPID=$!
    sleep 2
    kill -9 $GPID             # SIGKILL
    sleep 2
    cat ~/day8/graceful.log   # NO "caught SIGTERM" line this time
    ls -l ~/day8/app.lock     # the stale lock file is still there
    ```

    🔑 **This is the entire point of the lesson.** The leftover `app.lock` is the stale lock file that stops the service restarting. Real incidents look exactly like this.

13. Clean up the stale lock and practise targeting by name:

    ```bash
    rm -f ~/day8/app.lock
    pgrep -af cpu_burner        # ALWAYS look before you kill
    pkill -f cpu_burner
    pgrep -af cpu_burner || echo "burner is gone"
    ```

14. See a signal that isn't about killing — suspend and resume:

    ```bash
    ./cpu_burner.sh &
    B=$!
    kill -STOP $B
    ps -p $B -o pid,stat,%cpu,comm     # STAT is now T, CPU stops climbing
    kill -CONT $B
    ps -p $B -o pid,stat,comm          # back to R
    kill $B
    ```

    ✅ **Checkpoint:** you have observed states `R` and `T`, and you can explain why the `SIGKILL` run left a lock file behind.

---

### Part D — Job control and detaching (10 min)

15. Practise the job-control keys:

    ```bash
    sleep 400
    # press Ctrl+Z  →  "[1]+  Stopped   sleep 400"
    jobs -l
    bg %1
    jobs -l
    fg %1
    # press Ctrl+C to kill it
    ```

16. Prove the `SIGHUP` problem, then fix it:

    ```bash
    nohup ./cpu_burner.sh > burner.out 2>&1 &
    NPID=$!
    echo "nohup'd PID $NPID"
    cat burner.out
    ```

    Open a **second terminal** (or a second SSH session) and confirm it's visible from there:

    ```bash
    pgrep -af cpu_burner
    ```

    Now close the first terminal entirely, come back to the second, and run `pgrep -af cpu_burner` again — it's **still running**. Without `nohup` it would have died with the shell.

17. Kill it and tidy up:

    ```bash
    pkill -f cpu_burner
    ```

---

### Part E — Priorities and the memory picture (12 min)

18. Start two burners at different priorities and compare CPU share:

    ```bash
    nice -n 0  ./cpu_burner.sh &  A=$!
    nice -n 19 ./cpu_burner.sh &  B=$!
    sleep 45
    ps -p $A,$B -o pid,ni,%cpu,time,comm
    ```

    Expected shape (only meaningful on a **1-core** machine or with more burners than cores — with spare cores both run flat out):

    ```
      PID  NI %CPU     TIME COMMAND
     2455   0 78.1 00:00:35 cpu_burner.sh
     2456  19 21.4 00:00:09 cpu_burner.sh
    ```

19. Re-prioritise one on the fly, then stop both:

    ```bash
    renice -n 10 -p $A
    ps -p $A -o pid,ni,comm
    kill $A $B
    ```

20. Read the memory picture properly:

    ```bash
    free -h
    ps -eo pid,user,rss,comm --sort=-rss | head -6
    ```

    In `free -h`, note that **`available`** is much larger than **`free`** — that gap is `buff/cache` the kernel will hand back on demand.

21. Check whether the OOM killer has ever fired on this box:

    ```bash
    sudo dmesg -T | grep -i -E 'out of memory|killed process' || echo "no OOM events recorded"
    ```

    (On most containers `dmesg` is unavailable — that's fine, note it and move on.)

    ✅ **Checkpoint:** you can state the difference between `free` and `available`, and you know where OOM evidence lives.

---

### 🧹 Cleanup

Local/VM/WSL/container:

```bash
pkill -f cpu_burner ; pkill -f graceful.sh
rm -rf ~/day8
```

**If you used an EC2 instance** — do this now, it's the habit that keeps your bill at zero:

1. EC2 Console → **Instances** → select the instance → **Instance state** → **Terminate instance** (not just "Stop" — a stopped instance still bills for its EBS volume).
2. **Elastic Block Store → Volumes** → confirm no `available` volumes are left behind.
3. **Elastic IPs** → release any you allocated (an unattached Elastic IP is charged hourly).
4. Billing → **Cost Explorer**, or set a **Billing alarm** at $1 if you haven't yet.

---

## 💪 Challenge (~15 min)

Write a script called **`proc-watch.sh`** that takes a process-name pattern and a memory threshold in MB:

```bash
./proc-watch.sh <pattern> <threshold_mb>
```

It must:

1. Find every running process whose command line matches `<pattern>`.
2. For each one, print its PID, its RSS in **MB**, and how long it has been running.
3. If a process's RSS exceeds `<threshold_mb>`, print a `WARN` line for it; otherwise print `OK`.
4. Exit with code `0` if nothing exceeded the threshold, and `1` if anything did.
5. If no matching process is found at all, print a clear message and exit with code `2`.

Test it against `sleep 500 &` with a threshold of `1` and again with `500`, and verify the exit code each time with `echo $?`.

No instructions — use `pgrep`, `ps -o`, and what you know about exit codes. Solution at the very bottom.

---

## 🔑 Key takeaways

- **Every process has a parent, and the tree roots at PID 1** (`systemd`). `pstree`, `ps -ef`, and the PPID column are how you answer "what started this?"
- **`SIGTERM` first, `SIGKILL` only when it fails.** `kill -9` gives a process no chance to flush buffers, close connections, or remove lock files — this is precisely why `docker stop` and Kubernetes graceful shutdown exist.
- **`RSS`, not `VSZ`; `available`, not `free`.** Linux caching makes "used memory" look alarming when it isn't.
- **Load average is a queue length, not a percentage** — compare it to `nproc`, and check `%wa` and `%st` before blaming the CPU.
- **When something dies with nothing in its own logs, check `dmesg` for the OOM killer**, and when `kill -9` won't work, suspect `D` state (stuck I/O).

---

## 👀 Next week's preview

**Day 9 — systemd & journald:** managing services the way production actually does it — `systemctl` start/stop/enable, writing your own unit file, and reading logs with `journalctl`.

---
---

## Solution

```bash
#!/bin/bash
# proc-watch.sh — report processes matching a pattern and warn on high memory
set -uo pipefail

if [ "$#" -ne 2 ]; then
  echo "usage: $0 <pattern> <threshold_mb>" >&2
  exit 3
fi

PATTERN="$1"
THRESHOLD_MB="$2"

# -f matches the full command line; exclude this script's own PID
PIDS=$(pgrep -f "$PATTERN" | grep -v "^$$\$")

if [ -z "$PIDS" ]; then
  echo "No process matching '$PATTERN' found."
  exit 2
fi

breached=0

for pid in $PIDS; do
  # ps may race with a process exiting — skip if it's gone
  line=$(ps -p "$pid" -o rss=,etime=,comm= 2>/dev/null) || continue
  [ -z "$line" ] && continue

  rss_kb=$(echo "$line" | awk '{print $1}')
  elapsed=$(echo "$line" | awk '{print $2}')
  name=$(echo "$line" | awk '{print $3}')
  rss_mb=$(( rss_kb / 1024 ))

  if [ "$rss_mb" -gt "$THRESHOLD_MB" ]; then
    printf 'WARN  pid=%-7s mem=%4sMB  uptime=%-12s %s  (over %sMB)\n' \
      "$pid" "$rss_mb" "$elapsed" "$name" "$THRESHOLD_MB"
    breached=1
  else
    printf 'OK    pid=%-7s mem=%4sMB  uptime=%-12s %s\n' \
      "$pid" "$rss_mb" "$elapsed" "$name"
  fi
done

exit "$breached"
```

**Test run:**

```bash
$ chmod +x proc-watch.sh
$ sleep 500 &
[1] 2712

$ ./proc-watch.sh "sleep 500" 500
OK    pid=2712    mem=   0MB  uptime=00:06        sleep
$ echo $?
0

$ ./proc-watch.sh "sleep 500" 0
WARN  pid=2712    mem=   0MB  uptime=00:11        sleep  (over 0MB)
$ echo $?
1

$ ./proc-watch.sh "nothing_here_xyz" 100
No process matching 'nothing_here_xyz' found.
$ echo $?
2

$ kill %1
```

**Notes on the solution:**

- `ps -o rss=,etime=,comm=` — the trailing `=` on each field **suppresses the header**, which is what makes `ps` output safe to parse in a script.
- `pgrep -f` matches the full command line, so it would otherwise match `proc-watch.sh` itself when the pattern appears in its own arguments; `grep -v "^$$\$"` filters out the script's own PID (`$$`).
- `rss` is reported in **KB**, hence `/ 1024` for MB. Bash only does integer arithmetic — for decimals you'd need `awk` or `bc`.
- The **exit code carries the meaning** (`0` ok, `1` breached, `2` not found, `3` bad usage). That convention is what lets this script drop straight into a cron job, a monitoring check, or a CI pipeline — you'll formalise exit codes in Week 3.
