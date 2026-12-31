# Splunk Centralized Log Monitoring Lab (SOC Lab)
### Two-VM Practical Training Guide (Amazon Linux 2023)

> **Architecture:** Splunk Slave (Universal Forwarder) → TCP 9997 → Splunk Master (Enterprise, Web UI :8000)

> **Scope & Authorization Notice:** This lab is for **authorized, isolated training environments only**. Both VMs should be in the same VPC/subnet, with port 9997 restricted to the Slave's Security Group — never open to the whole internet.

---

## Lab Topology

| | Machine 1 — MASTER | Machine 2 — SLAVE |
|---|---|---|
| OS | Amazon Linux 2023 | Amazon Linux 2023 |
| RAM | 8 GB | 8 GB |
| Storage | 60 GB | 60 GB |
| Role | Splunk Enterprise Server | Log Source / Forwarder |
| Software | Splunk Enterprise | Splunk Universal Forwarder |
| Key Ports | 8000 (Web), 9997 (Receiving) | — (outbound to 9997 only) |

---

# PART 1 — Setup

## STEP 1 — Launch Two EC2 Instances

- `Splunk-Master` — Amazon Linux 2023
- `Splunk-Slave` — Amazon Linux 2023
- Both in the same VPC (ideally same subnet for simplicity).

---

## STEP 2 — Security Group (on Master)

| Port | Protocol | Purpose | Source |
|---|---|---|---|
| 22 | TCP | SSH | Your IP |
| 8000 | TCP | Splunk Web | Your IP |
| 9997 | TCP | Splunk Receiving | Slave's Security Group ID (**not** `0.0.0.0/0`) |

> Never open 9997 to the whole internet — restrict source to the Slave's SG.

---

## STEP 3 — Update Both Machines

**Command (run on both Master and Slave)**
```bash
sudo dnf update -y
cat /etc/os-release
```
**Purpose:** Update packages and confirm the OS version before installing Splunk.

---

## STEP 4 — Get Master's Private IP

**Command (on the Master)**
```bash
hostname -I
```
**Purpose:** Note the output — call it `MASTER_PRIVATE_IP` (e.g. `10.0.1.10`).

---

## STEP 5 — Install Splunk Enterprise (on Master)

**Command**
```bash
sudo wget -O splunk.rpm "https://download.splunk.com/products/splunk/releases/10.9.0.3/linux/splunk-10.9.0.3-ea9017c935fa.x86_64.rpm"
sudo rpm -i splunk.rpm
```
**Purpose:** Download and install Splunk Enterprise (version 10.9.0.3, current as of this writing).

> **If this link no longer works:** Go to [splunk.com/download/splunk-enterprise](https://www.splunk.com/en_us/download/splunk-enterprise.html) → **Linux** tab → the **.rpm** row (not `.deb`, that's for Ubuntu) → **Copy wget link** → run that copied command as-is. Each release has a unique build hash that can't be guessed — don't hand-type a version/hash yourself.

> **Important — Splunk 10.9 removed `--run-as-root` entirely.** Splunk now refuses to run as `root` at all (you'll get "Running Splunk Enterprise as root is not supported"). A dedicated non-root user is required — create one before starting Splunk:

**Topic Name:** Create the Non-Root Splunk User
**Command**
```bash
sudo useradd -m splunk
sudo chown -R splunk:splunk /opt/splunk
```
**Purpose:** Create the account Splunk must run as, and give it ownership of `/opt/splunk` (installed as root by `rpm -i`, so ownership needs correcting).

**Topic Name:** Start Splunk and Accept the License
**Command**
```bash
sudo su - splunk -c "/opt/splunk/bin/splunk start --accept-license --answer-yes --no-prompt --seed-passwd ChangeMe123#"
```
**Purpose:** Start Splunk as the `splunk` user, fully non-interactively:
- `--accept-license --answer-yes --no-prompt` together skip the entire page-by-page EULA walkthrough (no pressing `y` a dozen times).
- `--seed-passwd ChangeMe123#` sets a known admin password directly, instead of typing it twice at a hidden prompt (where a typo causes "Passwords did not match"). Username stays the default, `admin`.
- **Note the password has no `!` in it.** `!` triggers bash history expansion in an interactive shell and breaks the command with `-bash: !': event not found` — even inside quotes. Use `#` or similar instead of `!` in any password you type directly into a terminal.

**Topic Name:** Verify
**Command**
```bash
sudo su - splunk -c "/opt/splunk/bin/splunk status"
```
**Purpose:** Confirm `splunkd is running`.

**Topic Name:** Enable Splunk to Auto-Start on Boot
**Command**
```bash
sudo /opt/splunk/bin/splunk enable boot-start -user splunk
```
**Purpose:** Make Splunk survive a reboot, running as `splunk` (not root) — the `-user splunk` flag is required for the same reason as above.

---

## STEP 6 — Open Splunk Web

**Command**
```
https://MASTER_PUBLIC_IP:8000
```
**Purpose:** Log in with `admin` / `ChangeMe123#` (the credentials seeded in Step 5).

---

## STEP 7 — Enable the Receiving Port (on Master)

**Command**
```bash
sudo su - splunk -c "/opt/splunk/bin/splunk enable listen 9997 -auth admin:ChangeMe123#"
sudo su - splunk -c "/opt/splunk/bin/splunk display listen"
```
**Purpose:** Open port 9997 so the Master can receive forwarded logs.
**Expected Output:**
```
9997
```

---

## STEP 8 — Install Universal Forwarder (on Slave)

**Command**
```bash
wget -O splunkforwarder.rpm "https://download.splunk.com/products/universalforwarder/releases/10.9.0.3/linux/splunkforwarder-10.9.0.3-ea9017c935fa.x86_64.rpm"
sudo rpm -i splunkforwarder.rpm
```
**Purpose:** Download and install the Universal Forwarder (same version as the Master, 10.9.0.3).

> **If this link no longer works:** Same note as Step 5 — get a fresh **Copy wget link** from [splunk.com/download/universal-forwarder](https://www.splunk.com/en_us/download/universal-forwarder.html), **Linux** tab, `.rpm` row.

**Topic Name:** Create the Non-Root Forwarder User
**Command**
```bash
sudo useradd -m splunkfwd
sudo chown -R splunkfwd:splunkfwd /opt/splunkforwarder
```
**Purpose:** Same reason as the Master — Splunk 10.9+ requires a non-root user. A separate user (`splunkfwd`) keeps this role distinct from the Master's `splunk` user.

**Topic Name:** Start the Forwarder and Accept the License
**Command**
```bash
sudo su - splunkfwd -c "/opt/splunkforwarder/bin/splunk start --accept-license --answer-yes --no-prompt --seed-passwd ChangeMe123#"
sudo su - splunkfwd -c "/opt/splunkforwarder/bin/splunk status"
```
**Purpose:** Start the forwarder non-interactively, same flags and same `!`-free password rule as Step 5.

**Topic Name:** Enable Boot-Start
**Command**
```bash
sudo /opt/splunkforwarder/bin/splunk enable boot-start -user splunkfwd
```

---

## STEP 9 — Grant the Forwarder Read Access to /var/log

> **Permission gotcha with the non-root user:** Now that the forwarder runs as `splunkfwd` instead of root, it can't read protected files like `/var/log/secure` by default (normally `root`-only, mode `600`). Skipping this step means `add monitor /var/log` *looks* like it worked, but the forwarder silently can't read the one log file this lab cares about most.

**Command**
```bash
sudo setfacl -R -m u:splunkfwd:rX /var/log
sudo setfacl -d -R -m u:splunkfwd:rX /var/log
```
**Purpose:** Give `splunkfwd` read (and directory-traverse) access across `/var/log`, and make it the *default* ACL too — so log rotation creating new files tomorrow doesn't quietly break this again.

---

## STEP 10 — Point Slave at Master

**Command (on the Slave — replace with your actual Master private IP from Step 4)**
```bash
sudo su - splunkfwd -c "/opt/splunkforwarder/bin/splunk add forward-server 10.0.1.10:9997 -auth admin:ChangeMe123#"
```
**Purpose:** Tell the forwarder where to send logs, authenticating directly instead of waiting for an interactive prompt.

---

## STEP 11 — Verify Forwarding

**Command**
```bash
sudo su - splunkfwd -c "/opt/splunkforwarder/bin/splunk list forward-server"
```
**Purpose:** Confirm the forward-server link is active.
**Expected Output:**
```
Active forwards:
	10.0.1.10:9997
```

---

## STEP 12 — Configure Log Monitoring on the Slave

**Command (on the Slave)**
```bash
sudo su - splunkfwd -c "/opt/splunkforwarder/bin/splunk add monitor /var/log"
sudo su - splunkfwd -c "/opt/splunkforwarder/bin/splunk list monitor"
```
**Purpose:** Tell the forwarder to watch `/var/log` and ship any new log lines to the Master.
**Expected Output:**
```
/var/log
```

> **In Splunk Web:** Go to **Settings → Data Inputs → Files & Directories** on the Master to see which inputs are configured. The actual monitoring setup itself is done on the forwarder via the CLI, as above.

---

## STEP 13 — Restart the Universal Forwarder

**Command (on the Slave)**
```bash
sudo su - splunkfwd -c "/opt/splunkforwarder/bin/splunk restart"
sudo su - splunkfwd -c "/opt/splunkforwarder/bin/splunk status"
```
**Purpose:** Apply the monitor configuration.
**Expected Output:**
```
splunkd is running
```

**Topic Name:** Verify from Splunk Web
**Command**
```
Search & Reporting → index=*
```
**Purpose:** If events appear, the forwarder is successfully sending data to the Master — the whole pipeline (Slave → 9997 → Master) is confirmed working end to end.

---

# PART 2 — Basic Splunk Functionality

## 1. Search Basics (SPL — Search Processing Language)

**Topic Name:** Search Everything
**Command**
```spl
index=*
```
**Purpose:** Show all events across every index — the broadest possible search, used to confirm data is flowing.

**Topic Name:** Search One Index
**Command**
```spl
index=main
```
**Purpose:** Narrow the search to a specific index (Splunk's main storage bucket for events), instead of searching everything.

**Topic Name:** Search by Source Type
**Command**
```spl
index=main sourcetype=linux_secure
```
**Purpose:** Filter to events of a known type — e.g. only authentication log lines, matching what students saw manually with `grep` in the Linux logging primer.

**Topic Name:** Search for a Keyword
**Command**
```spl
index=main "Failed password"
```
**Purpose:** Find only events containing a specific phrase — the SPL equivalent of `grep`.

---

## 2. Useful Search Commands

**Topic Name:** Count Matching Events
**Command**
```spl
index=main "Failed password" | stats count
```
**Purpose:** `stats count` tallies how many matching events exist — e.g. how many failed logins occurred.

**Topic Name:** Count by a Field
**Command**
```spl
index=main "Failed password" | stats count by src_ip
```
**Purpose:** Group the count by source IP — immediately shows which IP is responsible for the most failed logins (classic brute-force detection, same pattern Fail2Ban watches for, now visualized).

**Topic Name:** Show Results as a Table
**Command**
```spl
index=main sourcetype=linux_secure | table _time, host, src_ip, user
```
**Purpose:** Display only the chosen fields in a clean table instead of raw log text.

**Topic Name:** Show Events Over Time
**Command**
```spl
index=main "Failed password" | timechart count
```
**Purpose:** Plot how many matching events happened per time interval — turns a log into a trend line.

**Topic Name:** Sort Results
**Command**
```spl
index=main "Failed password" | stats count by src_ip | sort -count
```
**Purpose:** Sort the grouped results, highest count first — straight to "who is attacking the most."

---

## 3. Creating a Dashboard

**Topic Name:** Save a Search as a Dashboard Panel
**Steps:**
1. Run any search (e.g. `index=main "Failed password" | timechart count`).
2. Click **Save As → Dashboard Panel** (top right of the search results).
3. Choose **New Dashboard**, give it a name (e.g. `SOC Overview`).
4. Choose a panel type (Line Chart, Column Chart, Table, Single Value, etc.).
5. Click **Save**.

**Purpose:** Turn a one-off search into a permanent, visual panel that updates automatically every time the dashboard is opened.

**Topic Name:** Add More Panels to the Same Dashboard
**Steps:**
1. Run a different search (e.g. `index=main "Failed password" | stats count by src_ip | sort -count`).
2. **Save As → Dashboard Panel → Existing Dashboard** → select `SOC Overview`.
3. Pick a panel type (e.g. a Table or Bar Chart works well for "top attacking IPs").

**Purpose:** Build up a single dashboard with multiple views — e.g. one panel for trend over time, another for top offending IPs, another for a raw event table.

---

## 4. Viewing and Managing Dashboards

**Topic Name:** List All Dashboards
**Steps:**
```
Splunk Web → Dashboards (top navigation menu)
```
**Purpose:** Shows every dashboard that exists, who owns it, and whether it's shared.

**Topic Name:** Open a Dashboard
**Steps:**
```
Dashboards → click the dashboard name
```
**Purpose:** View the live panels — each one re-runs its underlying search automatically.

**Topic Name:** Edit a Dashboard
**Steps:**
```
Open the dashboard → click Edit (top right)
```
**Purpose:** Rearrange panels, resize them, change chart types, or edit the underlying search for any panel.

**Topic Name:** Set a Dashboard's Time Range
**Steps:**
```
Open the dashboard → time range picker (top right, e.g. "Last 24 hours")
```
**Purpose:** Control how far back the dashboard's panels look, independent of each panel's own search.

---

## 5. Saved Searches & Alerts

**Topic Name:** Save a Search for Reuse
**Steps:**
```
Run a search → Save As → Report
```
**Purpose:** Save a search by name so it can be re-run later without retyping it.

**Topic Name:** Turn a Search into an Alert
**Steps:**
```
Run a search → Save As → Alert → set a schedule and a trigger condition (e.g. "count > 10")
```
**Purpose:** Have Splunk automatically re-run the search on a schedule and notify (email, etc.) when the condition is met — e.g. alert when failed logins from one IP exceed 10 in 5 minutes.

---

## 6. Checking Data Inputs

**Topic Name:** View Configured Inputs
**Steps:**
```
Settings → Data Inputs → Files & Directories
```
**Purpose:** See every monitored file/directory across all connected forwarders, in one place.

**Topic Name:** View Connected Forwarders
**Steps:**
```
Settings → Forwarder Management
```
**Purpose:** Confirm which forwarders (Slaves) are currently connected and sending data to this Master.

---

## Lab Isolation & Ethics Checklist

- [ ] Port 9997 on the Master is restricted to the Slave's Security Group only — never `0.0.0.0/0`.
- [ ] Both VMs are in a private subnet with no unnecessary public exposure.
- [ ] Admin credentials for both Splunk Enterprise and the Universal Forwarder are not shared outside the training environment.

---

### End of Lab Document
