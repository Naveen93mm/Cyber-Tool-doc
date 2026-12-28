# Linux Logging Fundamentals
### Pre-Splunk / SIEM Primer for Students (Ubuntu Server)

> **Why this comes first:** Before learning Splunk or any SIEM, students need to know where logs live on Linux, how to view them with plain commands, and how to read one log line field-by-field. A SIEM is just a tool that collects and searches these same logs at scale — if students don't understand the raw log first, Splunk will feel like magic instead of a tool they understand.

---

## 1. Where Logs Live on Ubuntu

| Log File | What It Records |
|---|---|
| `/var/log/syslog` | General system activity — the main log |
| `/var/log/auth.log` | Authentication — logins, `sudo` use, SSH attempts |
| `/var/log/kern.log` | Kernel-specific messages |
| `/var/log/dpkg.log` | Package install/remove/upgrade history (`apt`/`dpkg`) |
| `/var/log/cron.log` | Scheduled job (cron) activity (enable via rsyslog if not present by default) |
| `/var/log/boot.log` | System boot messages |
| `/var/log/dmesg` | Kernel ring buffer — hardware/driver messages |
| `/var/log/nginx/access.log` / `/var/log/apache2/access.log` | Every web request received |
| `/var/log/nginx/error.log` / `/var/log/apache2/error.log` | Web server errors |
| `journalctl` (systemd journal) | Modern unified log — covers most of the above, since Ubuntu uses systemd |

---

## 2. Commands to View Logs

### 1. View an Entire Log File
**Command**
```bash
cat /var/log/auth.log
```
**Purpose:** Print the whole file at once — fine for small files, impractical for large ones.

---

### 2. View the Last N Lines
**Command**
```bash
tail -n 20 /var/log/auth.log
```
**Purpose:** Show only the most recent 20 lines — the usual starting point when checking "what just happened."

---

### 3. Follow a Log Live
**Command**
```bash
tail -f /var/log/auth.log
```
**Purpose:** Keep the file open and print new lines as they're written — used to watch events happen in real time (e.g. during a login attempt demo). Press `Ctrl+C` to stop.

---

### 4. View the First N Lines
**Command**
```bash
head -n 20 /var/log/auth.log
```
**Purpose:** Show the oldest lines in the file — useful to see when logging started or find the earliest event.

---

### 5. Page Through a Large Log
**Command**
```bash
less /var/log/auth.log
```
**Purpose:** View a large file one screen at a time, searchable with `/searchterm`, scrollable with arrow keys. Press `q` to quit.

---

### 6. Search Inside a Log
**Command**
```bash
grep "Failed password" /var/log/auth.log
```
**Purpose:** Filter the log down to only lines containing a specific word or phrase — the single most-used log command.

**Topic Name:** Search and Count
**Command**
```bash
grep -c "Failed password" /var/log/auth.log
```
**Purpose:** Count how many lines match, instead of printing them all — quick way to gauge how many failed logins happened.

---

### 7. View Logs via journalctl (systemd)
**Command**
```bash
sudo journalctl
```
**Purpose:** View the full systemd journal — the modern, unified log covering boot messages, services, and kernel events together.

**Topic Name:** Follow the Journal Live
**Command**
```bash
sudo journalctl -f
```
**Purpose:** Same idea as `tail -f`, but for the systemd journal.

**Topic Name:** View Logs for One Service
**Command**
```bash
sudo journalctl -u sshd
```
**Purpose:** Show only the journal entries belonging to a specific service (here, SSH) — narrows a system-wide log down to one application.

**Topic Name:** View Logs Since a Specific Time
**Command**
```bash
sudo journalctl --since "10 minutes ago"
```
**Purpose:** Show only recent entries — useful right after reproducing an issue.

---

### 8. Read a Rotated (Compressed) Log
**Command**
```bash
zcat /var/log/auth.log.1.gz
```
**Purpose:** Old logs get rotated and compressed automatically (by `logrotate`, already configured by default on Ubuntu) to save space; `zcat` reads a `.gz` file without needing to unzip it first.

---

## 3. Anatomy of a Log Line (Worked Examples)

### Example A — SSH Authentication Log Line

```
Dec 27 10:15:32 server01 sshd[12345]: Failed password for invalid user admin from 192.168.1.50 port 54321 ssh2
```

| Part | Value | Meaning |
|---|---|---|
| Timestamp | `Dec 27 10:15:32` | When the event happened |
| Hostname | `server01` | Which machine logged this (useful once you're collecting logs from many machines) |
| Process name | `sshd` | Which program generated this line — the SSH daemon |
| PID | `[12345]` | Process ID of the specific sshd process that handled this connection |
| Message | `Failed password for invalid user admin from 192.168.1.50 port 54321 ssh2` | The actual event: a failed login, for a username that doesn't even exist (`invalid user`), from IP `192.168.1.50`, on port `54321`, over SSH protocol version 2 |

**Why this line matters:** This single line is exactly the kind of event a SIEM is built to catch at scale — one failed login is normal; the *same source IP* producing hundreds of these in a minute is a brute-force attempt (exactly what the Hydra lab earlier in this series generates, and what Fail2Ban watches for).

---

### Example B — General Syslog Line

```
Dec 27 09:02:11 server01 systemd[1]: Started Session 42 of user ec2-user.
```

| Part | Value | Meaning |
|---|---|---|
| Timestamp | `Dec 27 09:02:11` | When it happened |
| Hostname | `server01` | Source machine |
| Process name | `systemd` | The init/service manager generated this line |
| PID | `[1]` | systemd always runs as PID 1 |
| Message | `Started Session 42 of user ec2-user.` | A new login session began for `ec2-user` |

---

### Example C — Web Server Access Log Line

```
192.168.1.50 - - [27/Dec/2026:10:16:03 +0000] "GET /product?id=1 HTTP/1.1" 200 512 "-" "Mozilla/5.0"
```

| Part | Value | Meaning |
|---|---|---|
| Client IP | `192.168.1.50` | Who made the request |
| Identity / User | `- -` | Usually blank (`-`) unless the server does identity checking or authentication |
| Timestamp | `[27/Dec/2026:10:16:03 +0000]` | When the request was received |
| Request | `"GET /product?id=1 HTTP/1.1"` | HTTP method, path (and query string), and protocol version |
| Status Code | `200` | What the server responded with (200 = OK; compare to the status code table from the Nmap/Gobuster labs) |
| Response Size | `512` | Bytes sent back to the client |
| Referrer | `"-"` | Which page (if any) linked to this request |
| User-Agent | `"Mozilla/5.0"` | What browser/tool made the request |

**Why this line matters:** This is the exact kind of line Gobuster and SQLMap generate thousands of in the earlier labs — a SIEM correlates these to spot directory brute-forcing (many 404s in seconds) or SQL injection attempts (suspicious characters in the request path).

---

## 4. Common Log Severity Levels

| Level | Meaning |
|---|---|
| DEBUG | Detailed internal information, normally only needed when troubleshooting |
| INFO | Routine, expected events (a service started, a user logged in) |
| WARNING | Something unusual but not yet broken |
| ERROR | Something failed |
| CRITICAL | Severe failure — often requires immediate attention |

---

## 5. Bridging to Splunk / SIEM

| What You Just Learned Manually | What Splunk/SIEM Does Instead |
|---|---|
| `tail -f` one file on one server | Collects logs from hundreds of servers in real time |
| `grep` to search one file | Indexed, instant search across all collected logs |
| Reading one line by eye | Automatically parses each field (timestamp, IP, status code, etc.) |
| Noticing a pattern manually (e.g. many failed logins) | Alerts/dashboards that detect the pattern automatically |

> Once students are comfortable finding and reading a log line by hand, the same mental model — "where did this come from, what happened, how severe is it" — carries directly into Splunk's search bar and field extractions.

---

### End of Primer Document
