# Linux Command Line Beginner Guide

This guide teaches Linux command line basics from the ground up. It is written
for beginners, but it also works as a practical reference when you forget a
command.

The goal is not only to memorize commands. The goal is to understand how Linux
thinks: files, folders, users, permissions, processes, packages, logs, and small
tools that work together.

## How to Use This Guide

- Read the first sections in order if you are new.
- Practice inside a safe test folder, not inside important system folders.
- Commands shown with `$` mean "run this as a normal user". Do not type the `$`.
- Text like `<file>` means "replace this with your own value".
- If a command uses `sudo`, stop and understand why before pressing Enter.

Create a safe practice folder:

```bash
mkdir -p ~/linux-practice
cd ~/linux-practice
```

## 1. The Big Picture

Linux is an operating system family used on servers, laptops, cloud machines,
developer tools, Android, routers, and many embedded devices.

Important words:

| Word | Meaning |
| --- | --- |
| Kernel | The core part of the operating system that talks to hardware. |
| Distribution | A complete Linux system such as Ubuntu, Debian, Fedora, Arch, or Linux Mint. |
| Terminal | The window where you type commands. |
| Shell | The program that reads and runs your commands. Common shells are Bash and Zsh. |
| Command | A program you run from the shell, such as `ls`, `cd`, or `grep`. |
| Prompt | The text shown before your command, often ending in `$` or `#`. |

Linux is case-sensitive. `File.txt`, `file.txt`, and `FILE.txt` are three
different names.

## 2. Command Anatomy

Most commands follow this shape:

```bash
command [options] [arguments]
```

Example:

```bash
ls -la /etc
```

In that command:

| Part | Meaning |
| --- | --- |
| `ls` | The command. It lists files. |
| `-la` | Options. This combines `-l` and `-a`. |
| `/etc` | Argument. This is the folder to list. |

Common command patterns:

```bash
command -h
command --help
command --version
command --option value
command "file with spaces.txt"
```

Short options usually start with one dash, such as `-l`. Long options usually
start with two dashes, such as `--all`.

Useful keyboard shortcuts:

| Shortcut | What it does |
| --- | --- |
| `Tab` | Auto-complete a command, file, or folder name. |
| `Up Arrow` | Show previous commands. |
| `Ctrl+C` | Stop the running command. |
| `Ctrl+L` | Clear the terminal screen. |
| `Ctrl+D` | Exit many shells or end input. |
| `Ctrl+R` | Search command history. |

## 3. Getting Help

You do not need to memorize everything. Learn how to ask Linux for help.

| Command | Purpose | Example |
| --- | --- | --- |
| `man <command>` | Open the manual page. Press `q` to quit. | `man ls` |
| `<command> --help` | Show quick command help. | `ls --help` |
| `whatis <command>` | Show a one-line description. | `whatis chmod` |
| `apropos <word>` | Search manual pages by keyword. | `apropos copy` |
| `type <command>` | Show whether something is a command, alias, or shell builtin. | `type cd` |
| `command -v <command>` | Show where a command is found. | `command -v bash` |

Some systems also have `tldr`, which gives simple examples:

```bash
tldr tar
```

If `tldr` is not installed, use `man` or `--help`.

## 4. Filesystem Mental Model

Linux stores files in a tree that starts at `/`, called the root directory.

Path types:

| Path | Meaning |
| --- | --- |
| `/home/ishan/file.txt` | Absolute path. Starts from `/`. |
| `notes/file.txt` | Relative path. Starts from your current folder. |
| `.` | Current folder. |
| `..` | Parent folder. |
| `~` | Your home folder. |
| `-` | Previous folder, used with `cd -`. |

Common Linux directories:

| Directory | What usually lives there |
| --- | --- |
| `/` | Root of the filesystem. |
| `/home` | User home folders. |
| `/root` | Home folder for the root user. |
| `/etc` | System configuration files. |
| `/var` | Variable data such as logs, caches, and databases. |
| `/var/log` | System and application logs. |
| `/tmp` | Temporary files. Usually safe to clean after reboot. |
| `/usr/bin` | Many user commands and programs. |
| `/bin` | Essential commands. |
| `/opt` | Optional third-party software. |
| `/mnt` and `/media` | Mounted drives and removable devices. |
| `/dev` | Device files. |
| `/proc` | Live kernel and process information. |

Do not casually edit files in `/etc`, `/usr`, `/bin`, `/dev`, or `/proc`.

## 5. Moving Around

| Command | Purpose |
| --- | --- |
| `pwd` | Print the current working directory. |
| `cd ~` | Go to your home folder. |
| `cd ..` | Move up one folder. |
| `cd -` | Go back to the previous folder. |
| `cd /path/to/folder` | Move to an absolute path. |
| `cd folder` | Move into a folder from your current location. |

Examples:

```bash
pwd
cd ~
cd ~/linux-practice
cd ..
cd -
```

## 6. Listing Files

Use `ls` to list files and directories.

| Command | Purpose |
| --- | --- |
| `ls` | List visible files. |
| `ls -l` | Long listing with permissions, owner, size, and date. |
| `ls -a` | Show hidden files too. Hidden names start with `.`. |
| `ls -la` | Long listing including hidden files. |
| `ls -lh` | Long listing with human-readable sizes. |
| `ls -R` | List recursively through subfolders. |

Other useful inspection commands:

| Command | Purpose |
| --- | --- |
| `file <file>` | Guess what type of file it is. |
| `stat <file>` | Show detailed file metadata. |
| `tree` | Show a folder tree, if installed. |

Examples:

```bash
ls
ls -la
file README.md
stat README.md
```

## 7. Creating Files and Directories

| Command | Purpose |
| --- | --- |
| `touch file.txt` | Create an empty file or update its timestamp. |
| `mkdir folder` | Create one directory. |
| `mkdir -p a/b/c` | Create nested directories if needed. |
| `echo "text"` | Print text to the terminal. |
| `printf "text\n"` | Print formatted text. More predictable than `echo` in scripts. |

Examples:

```bash
touch notes.txt
mkdir projects
mkdir -p notes/linux
echo "Hello Linux"
printf "first line\nsecond line\n"
```

## 8. Copying, Moving, Renaming, and Deleting

| Command | Purpose |
| --- | --- |
| `cp source.txt copy.txt` | Copy a file. |
| `cp -r folder backup-folder` | Copy a directory recursively. |
| `cp -i source.txt copy.txt` | Ask before overwriting. |
| `mv old.txt new.txt` | Rename a file. |
| `mv file.txt folder/` | Move a file into a folder. |
| `rm file.txt` | Delete a file. |
| `rm -i file.txt` | Ask before deleting. |
| `rm -r folder` | Delete a directory and everything inside it. |
| `rmdir empty-folder` | Delete an empty directory. |

Deletion safety:

- There is usually no recycle bin in the terminal.
- Be extra careful with `rm -r`.
- Be extremely careful with `sudo rm`.
- Use `ls` first if you are unsure what a path contains.
- Prefer `rm -i` while learning.

Examples:

```bash
cp notes.txt notes-copy.txt
mkdir backup
cp notes.txt backup/
mv notes-copy.txt old-notes.txt
rm -i old-notes.txt
```

## 9. Viewing Text Files

| Command | Purpose |
| --- | --- |
| `cat file.txt` | Print a short file. |
| `less file.txt` | Open a scrollable viewer. Press `q` to quit. |
| `head file.txt` | Show the first 10 lines. |
| `head -n 20 file.txt` | Show the first 20 lines. |
| `tail file.txt` | Show the last 10 lines. |
| `tail -f log.txt` | Follow new lines as they are added. |
| `nl file.txt` | Print file with line numbers. |

Examples:

```bash
cat notes.txt
less notes.txt
head -n 5 notes.txt
tail -n 5 notes.txt
```

## 10. Editing Text Files

Beginner-friendly editor:

```bash
nano notes.txt
```

Nano basics:

| Shortcut | Meaning |
| --- | --- |
| `Ctrl+O` | Write/save the file. |
| `Enter` | Confirm the filename when saving. |
| `Ctrl+X` | Exit nano. |
| `Ctrl+K` | Cut a line. |
| `Ctrl+U` | Paste a cut line. |

Vim is powerful, but it has modes:

```bash
vim notes.txt
```

Vim basics:

| Action | Keys |
| --- | --- |
| Enter insert mode | `i` |
| Leave insert mode | `Esc` |
| Save | `:w` then `Enter` |
| Quit | `:q` then `Enter` |
| Save and quit | `:wq` then `Enter` |
| Quit without saving | `:q!` then `Enter` |

If you are brand new, start with `nano`.

## 11. Redirection, Pipes, and Data Flow

Linux commands often communicate through three streams:

| Stream | Number | Meaning |
| --- | --- | --- |
| Standard input | `0` | Input to a command. |
| Standard output | `1` | Normal output. |
| Standard error | `2` | Error output. |

Redirection:

| Syntax | Meaning |
| --- | --- |
| `>` | Write output to a file, replacing the file. |
| `>>` | Append output to a file. |
| `<` | Read input from a file. |
| `2>` | Write errors to a file. |
| `2>&1` | Send errors to the same place as normal output. |
| `/dev/null` | A special place that discards output. |

Examples:

```bash
echo "hello" > hello.txt
echo "second line" >> hello.txt
sort < names.txt
ls missing-file 2> errors.txt
```

Pipes send output from one command into another:

```bash
ls -la | less
cat names.txt | sort
ps aux | grep firefox
```

Use `tee` when you want to see output and save it at the same time:

```bash
ls -la | tee listing.txt
```

## 12. Finding Files and Searching Text

Find files by name, type, size, or time:

```bash
find . -name "notes.txt"
find . -type f -name "*.txt"
find . -type d -name "backup"
find . -type f -size +10M
```

Search inside files:

```bash
grep "error" app.log
grep -i "error" app.log
grep -n "error" app.log
grep -R "TODO" .
```

Useful `grep` options:

| Option | Meaning |
| --- | --- |
| `-i` | Ignore uppercase/lowercase. |
| `-n` | Show line numbers. |
| `-R` | Search recursively. |
| `-v` | Show lines that do not match. |
| `-E` | Use extended regular expressions. |

Modern alternative if installed:

```bash
rg "error"
```

`rg` means ripgrep. It is often faster and friendlier than `grep -R`.

## 13. Text Processing Essentials

Linux is excellent at processing text.

| Command | Purpose |
| --- | --- |
| `wc -l file.txt` | Count lines. |
| `sort file.txt` | Sort lines. |
| `uniq file.txt` | Remove repeated adjacent lines. Often used after `sort`. |
| `cut -d, -f1 file.csv` | Print field 1 from comma-separated data. |
| `awk '{print $1}' file.txt` | Print the first whitespace-separated column. |
| `sed 's/old/new/g' file.txt` | Replace text in output. |
| `xargs` | Build command arguments from input. |

Examples:

```bash
sort names.txt | uniq
sort names.txt | uniq -c
wc -l notes.txt
cut -d, -f1 people.csv
awk '{print $1}' access.log
sed 's/error/ERROR/g' app.log
```

Beginner tip: `awk` and `sed` can become advanced quickly. Learn simple uses
first.

## 14. Permissions and Ownership

Linux is a multi-user system. Files have owners and permissions.

Run:

```bash
ls -l
```

You may see something like:

```text
-rw-r--r-- 1 ishan staff 120 May 7 10:30 notes.txt
```

Permission layout:

```text
- rw- r-- r--
| |   |   |
| |   |   others
| |   group
| owner
file type
```

Permission meanings:

| Symbol | Meaning for files | Meaning for directories |
| --- | --- | --- |
| `r` | Read file contents. | List directory names. |
| `w` | Modify file contents. | Create, rename, or delete entries. |
| `x` | Execute as a program. | Enter/traverse the directory. |

Change permissions:

```bash
chmod u+x script.sh
chmod 644 public-file.txt
chmod 600 private-file.txt
chmod 755 script.sh
chmod 700 private-folder
```

Common numeric permissions:

| Mode | Meaning |
| --- | --- |
| `600` | Owner can read/write. Others have no access. Good for private files. |
| `644` | Owner can read/write. Everyone else can read. Common for normal files. |
| `700` | Owner has full access. Others have no access. Good for private folders. |
| `755` | Owner can read/write/execute. Others can read/execute. Common for scripts and folders. |

Change ownership:

```bash
sudo chown user:group file.txt
sudo chown -R user:group folder/
```

Be careful with recursive permission and ownership changes:

```bash
chmod -R ...
chown -R ...
```

Those commands affect everything inside a folder.

## 15. Users, Groups, and sudo

Useful identity commands:

```bash
whoami
id
groups
```

Create local user accounts:

These commands change real system accounts, so practice them in a disposable lab
or training environment.

| Command | Purpose |
| --- | --- |
| `sudo useradd joker` | Create a user named `joker`. On many systems this does not create the home directory unless defaults say so. |
| `sudo useradd -m bob` | Create `bob` and create the home directory, usually `/home/bob`. |
| `sudo passwd joker` | Set or change the password for `joker`. Password text is not shown while typing. |
| `sudo usermod -d /home/wayne joker` | Change `joker`'s configured home directory path. |
| `sudo usermod -s /bin/bash joker` | Change `joker`'s login shell to Bash. |

Check a user account in `/etc/passwd`:

```bash
sudo grep -w 'joker' /etc/passwd
```

Example output:

```text
joker:x:5001:5001::/home/joker:/bin/sh
```

The `/etc/passwd` fields are separated by colons:

```text
username:password-placeholder:UID:GID:comment:home-directory:login-shell
```

In modern Linux systems, the `x` does not contain the real password. Password
hashes are stored in `/etc/shadow`, which is more restricted.

If you change the home directory with `usermod -d`, verify it:

```bash
sudo usermod -d /home/wayne joker
sudo grep -w 'joker' /etc/passwd
```

You may see:

```text
joker:x:5001:5001::/home/wayne:/bin/sh
```

This changes the path recorded for the account. It does not automatically create
the new directory or move existing files unless you also use the appropriate
move option for your system.

Changing the login shell works the same way:

```bash
sudo usermod -s /bin/bash joker
sudo grep -w 'joker' /etc/passwd
```

You may see:

```text
joker:x:5001:5001::/home/wayne:/bin/bash
```

To confirm that `useradd -m` created a home directory, inspect it with `ls -ld`:

```bash
sudo useradd -m bob
sudo ls -ld /home/bob
```

Example output:

```text
drwxr-x--- 2 bob bob 57 May 11 15:30 /home/bob
```

The owner and group are both `bob`, and the permissions control who can enter
or list that home directory.

Switch or run as another user:

| Command | Purpose |
| --- | --- |
| `sudo <command>` | Run one command with administrator privileges. |
| `su -` | Switch to another user, often root, if allowed. |
| `passwd` | Change your password. |

Good `sudo` habits:

- Use `sudo` only when a command truly needs administrator access.
- Read commands before pasting them.
- Avoid running random internet scripts with `sudo`.
- If a command fails, understand the error before adding `sudo`.

## 16. Processes and Jobs

A process is a running program.

| Command | Purpose |
| --- | --- |
| `ps aux` | Show running processes. |
| `top` | Live process monitor. Press `q` to quit. |
| `htop` | Friendlier live monitor, if installed. |
| `pgrep name` | Find process IDs by name. |
| `kill PID` | Ask a process to stop. |
| `kill -9 PID` | Force kill. Use only as a last resort. |

Examples:

```bash
ps aux | grep firefox
pgrep ssh
kill 1234
```

Job control in your current terminal:

| Command | Purpose |
| --- | --- |
| `command &` | Start a command in the background. |
| `jobs` | Show background jobs. |
| `fg` | Bring a job to the foreground. |
| `bg` | Continue a stopped job in the background. |
| `Ctrl+Z` | Pause the foreground job. |

Example:

```bash
sleep 60 &
jobs
fg
```

## 17. Package Management

Linux distributions use package managers to install, update, and remove
software.

Use the package manager for your distribution:

| Distribution family | Package manager | Install example |
| --- | --- | --- |
| Debian, Ubuntu, Linux Mint | `apt` | `sudo apt install curl` |
| Fedora, RHEL, CentOS | `dnf` | `sudo dnf install curl` |
| Arch, Manjaro | `pacman` | `sudo pacman -S curl` |
| openSUSE | `zypper` | `sudo zypper install curl` |

Ubuntu/Debian examples:

```bash
sudo apt update
sudo apt upgrade
sudo apt search curl
sudo apt install curl
sudo apt remove curl
```

Fedora examples:

```bash
sudo dnf check-update
sudo dnf upgrade
sudo dnf search curl
sudo dnf install curl
sudo dnf remove curl
```

Arch examples:

```bash
sudo pacman -Syu
pacman -Ss curl
sudo pacman -S curl
sudo pacman -R curl
```

Package safety:

- Prefer official repositories when possible.
- Be careful with install commands copied from unknown websites.
- Keep systems updated, especially servers.

## 18. Networking Basics

| Command | Purpose |
| --- | --- |
| `ip addr` | Show network interfaces and IP addresses. |
| `ping example.com` | Test reachability. Press `Ctrl+C` to stop. |
| `curl https://example.com` | Fetch a URL. |
| `wget URL` | Download a file. |
| `ss -tulnp` | Show listening network ports. |
| `dig example.com` | Query DNS, if installed. |
| `traceroute example.com` | Show route to a host, if installed. |

Examples:

```bash
ip addr
ping google.com
curl https://example.com
ss -tulnp
```

SSH is used to connect to remote machines:

```bash
ssh user@server-ip
```

Copy files to or from another machine:

```bash
scp file.txt user@server:/home/user/
scp user@server:/home/user/file.txt .
```

For reliable folder copying, learn `rsync`:

```bash
rsync -av folder/ user@server:/home/user/folder/
```

## 19. Disk, Memory, and System Information

| Command | Purpose |
| --- | --- |
| `df -h` | Show disk space by filesystem. |
| `du -sh folder` | Show size of a folder. |
| `du -sh *` | Show sizes of items in the current folder. |
| `lsblk` | Show block devices and partitions. |
| `mount` | Show mounted filesystems. |
| `free -h` | Show memory usage. |
| `uname -a` | Show kernel/system information. |
| `uptime` | Show how long the system has been running. |

Examples:

```bash
df -h
du -sh ~/linux-practice
lsblk
free -h
uname -a
```

Do not run disk-formatting commands such as `mkfs` unless you are completely
sure what device you are formatting.

## 20. Logs and Services

Logs help explain what happened on a system.

Common log locations:

```bash
/var/log
```

Useful log commands:

```bash
ls /var/log
journalctl -xe
journalctl -u ssh
journalctl -f
```

Many Linux distributions use `systemd` to manage services.

| Command | Purpose |
| --- | --- |
| `systemctl status service` | Show service status. |
| `sudo systemctl start service` | Start a service. |
| `sudo systemctl stop service` | Stop a service. |
| `sudo systemctl restart service` | Restart a service. |
| `sudo systemctl enable service` | Start a service automatically at boot. |
| `sudo systemctl disable service` | Stop starting a service automatically at boot. |

Examples:

```bash
systemctl status ssh
sudo systemctl restart ssh
journalctl -u ssh
```

Service names vary by distribution. For example, SSH may be `ssh` or `sshd`.

## 21. Archives and Compression

Archive means "bundle files together". Compression means "make them smaller".

`tar` is common on Linux:

```bash
tar -czvf archive.tar.gz folder/
tar -xzvf archive.tar.gz
tar -tf archive.tar.gz
```

Tar options:

| Option | Meaning |
| --- | --- |
| `c` | Create an archive. |
| `x` | Extract an archive. |
| `t` | List archive contents. |
| `z` | Use gzip compression. |
| `v` | Verbose output. |
| `f` | File name follows. |

Zip files:

```bash
zip archive.zip file1.txt file2.txt
unzip archive.zip
```

## 22. Environment Variables and Shell Configuration

Environment variables are values available to commands and scripts.

Examples:

```bash
echo $HOME
echo $USER
echo $SHELL
echo $PATH
env
```

Set a variable for the current shell:

```bash
MY_NAME="Ishan"
echo "$MY_NAME"
```

Export a variable so child commands can see it:

```bash
export APP_ENV=development
```

Shell configuration files:

| File | Used by |
| --- | --- |
| `~/.bashrc` | Bash interactive shells on many Linux systems. |
| `~/.bash_profile` | Bash login shells on some systems. |
| `~/.zshrc` | Zsh interactive shells. |

Add a simple alias:

```bash
alias ll='ls -la'
```

Reload a config file:

```bash
source ~/.bashrc
```

Be careful when editing shell config files. A broken config can make your shell
annoying to use until fixed.

## 23. Writing Your First Shell Script

A shell script is a file containing commands.

Create `hello.sh`:

```bash
nano hello.sh
```

Add:

```bash
#!/usr/bin/env bash
set -euo pipefail

name="${1:-friend}"
echo "Hello, $name"
```

Make it executable:

```bash
chmod u+x hello.sh
```

Run it:

```bash
./hello.sh
./hello.sh Ishan
```

What the script means:

| Line | Meaning |
| --- | --- |
| `#!/usr/bin/env bash` | Use Bash to run this script. |
| `set -euo pipefail` | Make many script errors fail early. |
| `${1:-friend}` | Use the first argument, or `friend` if no argument was provided. |
| `echo` | Print output. |

Simple `if` example:

```bash
#!/usr/bin/env bash

if [ -f "notes.txt" ]; then
  echo "notes.txt exists"
else
  echo "notes.txt is missing"
fi
```

Simple loop example:

```bash
#!/usr/bin/env bash

for file in *.txt; do
  echo "Found: $file"
done
```

## 24. Safe Practice Lab

Run these commands in `~/linux-practice`.

Create practice data:

```bash
mkdir -p ~/linux-practice/{notes,logs,backup}
cd ~/linux-practice
printf "linux\nbash\nterminal\nlinux\n" > notes/words.txt
printf "INFO started\nERROR failed login\nINFO stopped\n" > logs/app.log
```

Practice tasks:

1. Show your current directory with `pwd`.
2. List everything with `ls -la`.
3. Copy `notes/words.txt` into `backup/`.
4. Count the lines in `notes/words.txt`.
5. Search for `ERROR` in `logs/app.log`.
6. Sort the words and remove duplicates.
7. Create a compressed archive of the `notes` folder.
8. Extract the archive into a new folder.
9. Create a shell script that prints your name.
10. Delete only the temporary files you created after checking them with `ls`.

Possible solution commands:

```bash
pwd
ls -la
cp notes/words.txt backup/
wc -l notes/words.txt
grep "ERROR" logs/app.log
sort notes/words.txt | uniq
tar -czvf notes.tar.gz notes/
mkdir extracted
tar -xzvf notes.tar.gz -C extracted
```

## 25. Troubleshooting Habits

When something fails, slow down and check:

- Am I in the right folder? Use `pwd`.
- Does the file exist? Use `ls`.
- Is the path spelled correctly? Remember Linux is case-sensitive.
- Does the name contain spaces? Use quotes: `"my file.txt"`.
- Do I have permission? Use `ls -l`.
- Is the command installed? Use `command -v <command>`.
- What does the manual say? Use `man <command>` or `<command> --help`.
- Is there a useful error message? Read it carefully from top to bottom.
- Is this a service problem? Check `systemctl status` and `journalctl`.
- Is this a disk space problem? Check `df -h`.
- Is this a network problem? Check `ip addr`, `ping`, and `curl`.

Good troubleshooting style:

```bash
pwd
ls -la
command -v curl
curl --version
```

Do not solve every error by adding `sudo`. That can hide the real problem or
create files owned by root in places where your normal user should own them.

## 26. Commands to Treat With Extra Care

These commands are useful, but dangerous when misunderstood:

| Command pattern | Why it is risky |
| --- | --- |
| `rm -rf path` | Deletes recursively without asking. |
| `sudo rm ...` | Deletes with administrator power. |
| `chmod -R ...` | Changes permissions recursively. |
| `chown -R ...` | Changes ownership recursively. |
| `mkfs ...` | Formats a filesystem and destroys existing data. |
| `dd ...` | Can overwrite disks byte by byte. |
| `curl URL | sh` | Runs downloaded code immediately. |

Before running a risky command, ask:

- What exact path or device will this touch?
- Did I check it with `ls`, `pwd`, `df -h`, or `lsblk`?
- Do I have a backup?
- Do I understand every option?
- Is `sudo` really required?

## 27. Beginner Learning Roadmap

Suggested learning path:

| Stage | Focus |
| --- | --- |
| Day 1 | Terminal basics, `pwd`, `cd`, `ls`, `man`, `--help`. |
| Day 2 | Files and folders: `touch`, `mkdir`, `cp`, `mv`, `rm`. |
| Day 3 | Viewing and editing: `cat`, `less`, `head`, `tail`, `nano`. |
| Day 4 | Pipes and search: `>`, `>>`, `|`, `grep`, `find`. |
| Day 5 | Permissions and users: `ls -l`, `chmod`, `chown`, `sudo`, `useradd`, `usermod`. |
| Day 6 | Processes, packages, networking, logs. |
| Day 7 | Write small shell scripts and repeat the practice lab. |

After that, keep learning:

- Git basics for version control.
- SSH for remote servers.
- Bash scripting for automation.
- Package management for your distribution.
- Logs and services for troubleshooting.
- Text processing with `awk`, `sed`, and regular expressions.

## 28. Quick Reference

Navigation:

```bash
pwd
cd ~
cd ..
cd -
ls -la
```

Files:

```bash
touch file.txt
mkdir -p folder/subfolder
cp file.txt copy.txt
cp -r folder folder-copy
mv old.txt new.txt
rm -i file.txt
```

Viewing:

```bash
cat file.txt
less file.txt
head -n 20 file.txt
tail -f app.log
```

Search:

```bash
find . -name "*.txt"
grep -Rni "error" .
rg "error"
```

Permissions:

```bash
ls -l
chmod u+x script.sh
chmod 644 file.txt
chmod 755 script.sh
sudo chown user:group file.txt
```

Users:

```bash
whoami
id
groups
sudo useradd joker
sudo useradd -m bob
sudo grep -w 'joker' /etc/passwd
sudo passwd joker
sudo usermod -d /home/wayne joker
sudo usermod -s /bin/bash joker
```

Processes:

```bash
ps aux
top
pgrep name
kill PID
```

System:

```bash
df -h
du -sh *
free -h
uname -a
```

Networking:

```bash
ip addr
ping example.com
curl https://example.com
ssh user@server
```

Archives:

```bash
tar -czvf archive.tar.gz folder/
tar -xzvf archive.tar.gz
zip archive.zip file.txt
unzip archive.zip
```

## 29. Final Checklist

You are ready for beginner Linux work when you can:

- Explain the difference between terminal, shell, command, and distribution.
- Move around with `pwd`, `cd`, and `ls`.
- Understand absolute and relative paths.
- Create, copy, move, rename, and delete files safely.
- View and edit text files.
- Use `man`, `--help`, and error messages.
- Use redirection and pipes.
- Search files with `find`, `grep`, or `rg`.
- Read basic permissions from `ls -l`.
- Use `chmod` carefully.
- Create and inspect local users with `useradd`, `passwd`, `usermod`, and `/etc/passwd`.
- Understand when `sudo` is needed and when it is risky.
- Check processes, disk space, memory, networking, logs, and services.
- Install packages using the correct package manager for your distribution.
- Write and run a small shell script.

Keep practicing in small steps. The Linux command line becomes easier when you
stop seeing it as one giant topic and start seeing it as a set of small tools
that work together.
