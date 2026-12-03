# 03-12-2026: Linux System Administration, Networking & Shell Scripting

**Topics Covered:** System Navigation, File & Directory Management, Text Editors, Users & Special Permissions, Process & Job Control, Systemd Services & Logging, Package Management, Networking & DNS Troubleshooting, and Shell Scripting & Task Scheduling.  
**Source:** Pluralsight  

---

## 1. System Navigation & Documentation

* `pwd` — Print current working directory.
* `cd [path]` — Change directory:
  * `cd /` — Move to the root directory.
  * `cd ..` — Move up one directory level.
  * `cd` or `cd ~` — Return to the current user's home directory.
  * `cd [dir]` — Relative path navigation (no leading `/`).
  * `cd /[dir]` — Absolute path navigation (starts from root `/`).
* `ls` — List directory contents:
  * `ls -l` — Long format (permissions, links, owner, group, size, timestamp).
  * `ls -a` — Show all files, including hidden files starting with `.`.
  * `ls -la` / `ls -al` — Long listing including hidden files.
  * `ls -lh` / `ls -sh` — Human-readable file sizes (`K`, `M`, `G`).
* `tree` — Display directory hierarchy as a tree (`tree -L 1` limits depth to 1 level).
* `clear` — Clear the terminal screen.
* `which [command]` — Show the full path to a command's executable binary (e.g., `which pwd`).
* `echo $PATH` — Print the system's executable search path variable.
* `uname` — Print system/kernel name (`uname -a` for all details, `uname -r` for kernel release).
* `man [command]` — Open the manual page for a command:
  * `man [1-8] [command]` — Open a specific manual section (e.g., `man 1 kill`, `man 2 kill`).
  * `man -k "[keyword]"` — Search manual page names/descriptions by keyword.
* `[command] --help` / `[command] --usage` — Display built-in CLI usage syntax.
* `exit` — Close the current shell or exit a switched user session.

---

## 2. File & Directory Management & Editors

### File & Directory Operations
* `touch [file]` — Create an empty file or update an existing file's timestamp:
  * `touch file1 file2 file3` — Create multiple files at once.
  * `touch dir/{file1,file2,file3}` — Brace expansion to create multiple files inside a directory.
* `mkdir [dir]` — Create a directory:
  * `mkdir -p path/to/nested/dir` — Create parent and nested directories in one command.
  * `mkdir -p project/{dir1,dir2,dir3,dir4}` — Create multiple subdirectories simultaneously.
* `cp [source] [destination]` — Copy files:
  * `cp -r [source_dir] [dest_dir]` — Copy directories recursively.
  * `cp file1 file1-$(date +%F)` — Copy using command substitution to append the current date.
* `scp [local_file] [user]@[ip]:/[remote_path]` — Securely copy files over SSH to/from a remote server.
* `mv [source] [destination]` — Move files/directories to a new path, or rename them in place (`mv oldname newname`).
* `rm [file]` — Permanently delete a file:
  * `rm -r [dir]` — Recursively delete a directory and all its contents.
  * `rm -i [file]` — Prompt for interactive confirmation (`y/n`) before deleting.
  * `rm -rf [dir]` — Force recursive deletion without prompts.
  * `rm -r *` — Delete all files and subdirectories in the current working directory.
* `rmdir [dir]` — Delete an empty directory only.
* `ln [source] [link_name]` — Create a hard link (shares inode; survives source deletion):
  * `ln -s [source] [link_name]` — Create a symbolic (soft) link (pointer; breaks if source is deleted).

### Text Editors
* `nano [file]` — Terminal text editor (`Ctrl+O` = save/write out, `Ctrl+X` = exit, `Ctrl+Shift+V` = paste in terminal).
* `vi [file]` / `vim [file]` — Modal terminal text editor (`:q` = quit, `:wq` = write and quit, `:q!` = quit without saving).
* `gedit [file]` — GUI plain-text editor (`Ctrl+H` = find & replace).

---

## 3. Users, Groups & Permissions

### User & Group Management
* `sudo [command]` — Run a command as root.
* `su [user]` / `su - [user]` — Switch user account.
* `useradd -m -s [shell] [user]` — Low-level user creation (`-m` creates home directory, `-s` specifies login shell).
* `adduser [user]` — Interactive user creation utility (Debian/Ubuntu).
* `passwd [user]` — Set or change a user's password.
* `userdel [user]` / `userdel -r [user]` — Delete a user (`-r` also deletes their `/home/[user]` directory and mail spool).
* `groupadd [group]` / `addgroup [group]` — Create a new group.
* `usermod` — Modify a user account:
  * `usermod -aG [group] [user]` — Append (`-a`) user to a secondary group (`-G`).
  * `usermod -L [user]` / `usermod -U [user]` — Lock (`-L`) or unlock (`-U`) a user account.
* `gpasswd -d [user] [group]` — Remove a user from a group.
* `groups [user]` — List all groups a user belongs to.
* `id [user]` — Display a user's UID, primary GID, and all group IDs.

### Permissions & Ownership
* `chmod` — Modify file/directory permissions (`4`=Read, `2`=Write, `1`=Execute):
  * **Octal mode:** `chmod 777 [target]`, `chmod 750 [dir]`, `chmod 640 [file]`.
  * **Symbolic mode:** `chmod +x [script.sh]`, `chmod u-x [file]`, `chmod o+w [file]`, `chmod g+rw [file]`.
  * **Special permission bits:**
    * `chmod u+s [binary]` or `chmod 4755 [binary]` — Set-UID (runs with file owner's privileges).
    * `chmod g+s [dir]` or `chmod 2770 [dir]` — Set-GID (new files inside inherit the directory's group).
    * `chmod +t [dir]` or `chmod 1777 [dir]` — Sticky Bit (only the file owner can delete their own files inside a shared directory).
* `chown` — Change file/directory ownership:
  * `chown [user] [target]` — Change user owner only.
  * `chown :[group] [target]` — Change group owner only.
  * `chown [user]:[group] [target]` — Change both user and group owner.
  * `chown -R [user]:[group] [dir]` — Change ownership recursively.
* `chgrp [group] [target]` — Change group ownership (`-R` for recursive).

---

## 4. Process & System Resource Management

### Monitoring & Signaling Processes
* `ps` — Display running processes:
  * `ps` — Processes in current shell only.
  * `ps aux` — All processes system-wide (`a`=all users, `u`=user/resource format, `x`=background/daemon processes).
  * `ps -u [user]` — Filter processes by owner.
  * `ps auxf` / `ps -f` — Show parent-child process hierarchy.
  * `ps aux --sort=-%cpu` / `ps aux --sort=-%mem` — Sort descending by CPU or RAM usage.
  * `ps -eo pid,user,%cpu,%mem,comm` — Custom output columns (`-o`).
* `pstree` / `pstree -p` — Display process hierarchy tree (`-p` includes PIDs).
* `top` / `htop` — Interactive real-time process monitor (`P` = sort CPU, `M` = sort RAM, `u` = filter user, `1` = expand CPU cores, `k` = kill PID, `q` = quit).
* `kill` — Send signals to processes by PID:
  * `kill [PID]` or `kill -15 [PID]` — Graceful termination (`SIGTERM`).
  * `kill -9 [PID]` — Immediate forced termination (`SIGKILL`).
  * `kill -3 [PID]` — Quit signal (`SIGQUIT`).
  * `kill -[PGID]` — Kill a process group (negative PID).
  * `kill -l` — List all 64 signal names and numbers.
* `killall [name]` / `pkill [name]` — Terminate all running processes matching a program name.

### Job Control & System Resources
* `[command] &` — Launch process in the background.
* `Ctrl+Z` — Suspend/pause active foreground job.
* `Ctrl+C` — Terminate active foreground job.
* `jobs` — List background and suspended jobs with `[job_id]`.
* `bg %[job_id]` — Resume a suspended job in the background.
* `fg %[job_id]` — Bring a background/suspended job to the foreground.
* `kill %[job_id]` — Terminate a job by its job number.
* `free -h` — Display RAM and swap usage (`-h` = human-readable).
* `df -h` — Display file system disk space usage (`-h` = human-readable).
* `du -h [path]` / `du -sh [path]` — Estimate directory/file disk usage (`-s` = summary).
* `watch -n [sec] "[command]"` — Re-run a command every `N` seconds.
* `stress --cpu [N]` — Spawn `N` CPU worker threads to simulate system load.

---

## 5. System Services & Logging

* `systemctl` — Manage systemd services and units:
  * `systemctl start [service]` / `stop` / `restart` / `status`
  * `systemctl enable [service]` / `disable [service]` (toggle auto-start at boot)
  * `systemctl daemon-reload` (reload unit/timer files after editing)
  * `systemctl list-timers` (view active systemd timers)
* `logger -p [facility].[priority] "[message]"` — Write manual log messages to `rsyslogd` (e.g., `logger -p auth.err "Test error"`).
* `journalctl` — Query `systemd-journald` binary logs:
  * `journalctl -r` — Reverse order (newest entries first).
  * `journalctl -f` — Follow live log stream.
  * `journalctl -u [unit]` — Filter by systemd unit (e.g., `journalctl -u ssh`).
  * `journalctl -b` / `journalctl -b -1` — Current boot (`-b`) or previous boot (`-b -1`).
  * `journalctl -p err` (or `-p 3`) — Filter by priority level.
  * `journalctl --since "2 hours ago"` — Filter by relative time window.
  * `journalctl --disk-usage` — Check total storage consumed by journal logs.

---

## 6. Package Management

### Debian / Ubuntu (`apt`, `dpkg`, `snap`)
* `apt update` — Refresh local repository package index.
* `apt upgrade` — Upgrade all installed packages.
* `apt install [pkg]` / `apt install -y [pkg]` — Install packages (`-y` auto-confirms).
* `apt reinstall [pkg]` — Reinstall package binaries while keeping existing config files.
* `apt remove [pkg]` — Uninstall a package while preserving config files.
* `apt purge [pkg]` — Uninstall a package and delete its config files.
* `apt autoremove` — Remove orphaned dependency packages.
* `apt search [term]` / `apt search --names-only [term]` — Search repositories.
* `apt list` / `apt list --installed` — List available or installed packages.
* `apt show [pkg]` — Display detailed package metadata.
* `add-apt-repository ppa:[user]/[repo]` / `add-apt-repository --remove ppa:[user]/[repo]` — Add or remove a third-party PPA.
* `dpkg` — Low-level `.deb` package manager:
  * `dpkg -i [file.deb]` — Install a local `.deb` file.
  * `dpkg -r [pkg]` / `dpkg -P [pkg]` — Remove (`-r`) or purge (`-P`).
  * `dpkg -l` — List installed packages.
