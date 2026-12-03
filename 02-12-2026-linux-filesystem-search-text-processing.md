# 02-12-2026: Linux File System Search, Archiving, Text Processing & I/O Redirection

**Topics Covered:** File System Search (`find`, `locate`), Archiving (`tar`), Stream Editing (`sed`, `awk`), Text Processing (`grep`, `sort`, `cut`, `uniq`, `wc`), and Standard I/O Redirection & Pipes.  
**Platform:** Pluralsight  

---

## 1. File System Search (`locate` & `find`)

### Database-Driven Search
* `updatedb` — Manually update the file index database used by `locate`.
* `locate "[pattern]"` — Fast database-driven filename search (e.g., `locate "apache2.conf"`).

### Real-Time Search (`find`)
* `find / -name "*.csv"` — Case-sensitive exact name/wildcard match.
* `find / -iname "*report*"` — Case-insensitive name match.
* `find ~ -type d` / `find ~ -type f` — Filter by object type (`d` = directory, `f` = regular file).
* `find / -maxdepth 2` — Limit search depth to 2 directory levels.
* `find /var/log -mtime -7` — Modified within the last 7 days (`+7` = older than 7 days).
* `find . -empty` — Find empty files or directories.
* `find / -size +1G` / `find / -size +500M` — Find files larger than 1 GB or 500 MB.
* `find ~/demos -type f -exec grep -Hi "31:40" {} \;` — Execute a command on every matched file (`{}` = placeholder, `\;` = terminator).

---

## 2. Archiving & Compression (`tar`)

* `tar -czf [archive.tar.gz] [target]` — Create (`-c`) a gzip-compressed (`-z`) archive file (`-f`).
* `tar -xzf [archive.tar.gz]` — Extract (`-x`) a `.tar.gz` archive.

---

## 3. Text Processing & Filtering

### Reading & Inspecting Files
* `cat [file]` — Print file contents to stdout, or concatenate multiple files (`cat file1 file2`).
  * `cat -n [file]` — Print contents with line numbers.
  * `cat << EOF > [file]` — Write multi-line text blocks into a file until the `EOF` marker.
* `less [file]` — Interactive file pager (`Space` = down 1 page, `b` = up 1 page, `/[term]` = search forward, `n` = next match, `G` = jump to end, `q` = quit).
* `head -n [N] [file]` — Print the first `N` lines (default is 10).
* `tail -n [N] [file]` — Print the last `N` lines (default is 10).
  * `tail -n +[N] [file]` — Print starting from line `N` to the end (e.g., `tail -n +2` skips a CSV header).
  * `tail -f [file]` — Follow a file in real time as new lines are appended (`Ctrl+C` to stop).

### Pattern Matching (`grep`)
* `grep "[pattern]" [file]` — Search for lines matching a pattern.
* `grep -i` — Case-insensitive search.
* `grep -v` — Invert match (exclude lines containing the pattern).
* `grep -n` — Show matching line numbers.
* `grep -H` — Always print the filename alongside matches.
* `grep -E` — Enable Extended Regular Expressions (`?`, `+`, `|`, `[0-9]`, `{2,4}`).
* `grep -vE "^#|\s"` — Exclude comment lines (`#`) and whitespace lines.

### Sorting, Extracting & Counting
* `sort [file]` — Sort lines alphabetically in ascending order.
  * `sort -n` — Sort numerically.
  * `sort -r` — Reverse sort order (descending).
  * `sort -f` — Case-insensitive sort.
  * `sort -t',' -k10 -nr [file]` — Set comma delimiter (`-t`), sort by column 10 (`-k10`), numerically (`-n`) in reverse (`-r`).
* `cut -d'[delim]' -f[fields] [file]` — Extract specific columns/fields.
  * `cut -d',' -f10 sales.csv` — Extract 10th comma-separated column.
  * `cut -d$'\t' -f2 sales.tsv` — Extract 2nd tab-separated column.
  * `cut -d':' -f1-3 /var/log/auth.log` — Extract fields 1 through 3 delimited by colons.
* `uniq` — Filter adjacent duplicate lines (usually piped after `sort`).
  * `uniq -d` — Print only lines that have duplicates.
* `wc [file]` — Count lines (`-l`), words (`-w`), and bytes/characters (`-c`).

---

## 4. Stream Editing & Column Extraction (`sed` & `awk`)

* `sed 's/[find]/[replace]/g' [file]` — Stream editor to substitute (`s`) text globally (`g`) across a file (e.g., `sed 's/,/\t/g' sales.csv > sales.tsv`).
* `awk '{print $5}'` — Pattern-scanning and column-extraction language (e.g., `df -h / | awk 'NR==2 {print $5}'`).

---

## 5. Standard I/O Redirection, Pipes & Wildcards

### Pipes & Redirection
* `cmd1 | cmd2` — Pipe `stdout` of `cmd1` into `stdin` of `cmd2`.
* `cmd > file` — Redirect `stdout` (`1>`) to file, overwriting it.
* `cmd >> file` — Redirect `stdout` (`1>>`) to file, appending to it.
* `cmd 2> file` — Redirect `stderr` (`2`) to file (`2>>` appends errors).
* `cmd &> file` (or `cmd > file 2>&1`) — Redirect both `stdout` and `stderr` to file.

### Wildcards & Command Substitution
* `*` (Asterisk) — Globbing wildcard matching 0 or more characters (e.g., `ls *.csv*`).
* `?` (Question Mark) — Globbing wildcard matching any 1 single character (e.g., `ls alternative.log.??.gz`).
* `$(command)` or `` `command` `` — Command substitution (e.g., `ls -l $(which python3)`).
