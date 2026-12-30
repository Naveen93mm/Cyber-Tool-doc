# Splunk Centralized Log Monitoring Lab (SOC Lab)
### Two-VM Practical Training Guide (Amazon Linux 2023)

> **Architecture:** Splunk Slave (Universal Forwarder) → TCP 9997 → Splunk Master (Enterprise, Web UI :8000)

> **Scope & Authorization Notice:** This lab is for **authorized, isolated training environments only**. Both VMs should be in the same VPC/subnet, with port 9997 restricted to the Slave's Security Group — never open to the whole internet.

---

## Lab Topology

| | Machine 1 — MASTER | Machine 2 — SLAVE |
|---|---|---|
| OS | Amazon Linux 2023 | Amazon Linux 2023 |
| Role | Splunk Enterprise Server | Log Source / Forwarder |
| Software | Splunk Enterprise | Splunk Universal Forwarder |
| Key Ports | 8000 (Web), 9997 (Receiving) | — (outbound to 9997 only) |

---

# PART 1 — Setup

## Step 1 — Launch Two EC2 Instances

- `Splunk-Master` — Amazon Linux 2023
- `Splunk-Slave` — Amazon Linux 2023
- Both in the same VPC (ideally same subnet).

---

## Step 2 — Security Group (on Master)

| Port | Protocol | Purpose | Source |
|---|---|---|---|
| 22 | TCP | SSH | Your IP |
| 8000 | TCP | Splunk Web | Your IP |
| 9997 | TCP | Splunk Receiving | Slave's Security Group ID (**not** `0.0.0.0/0`) |

> Never open 9997 to the whole internet — restrict the source to the Slave's SG only.

---

## Step 3 — Update Both Machines

**Command (on both Master and Slave)**
```bash
sudo dnf update -y
cat /etc/os-release
```
**Purpose:** Update packages and confirm the OS version before installing Splunk.

---

## Step 4 — Get Master's Private IP

**Command (on the Master)**
```bash
hostname -I
```
**Purpose:** Note the output as `MASTER_PRIVATE_IP` (e.g. `10.0.1.10`) — the Slave will use this to send logs.

---

## Step 5 — Install Splunk Enterprise (on Master)

**Command**
```bash
sudo wget -O splunk.rpm "https://download.splunk.com/products/splunk/releases/10.9.0.3/linux/splunk-10.9.0.3-ea9017c935fa.x86_64.rpm"
sudo rpm -i splunk.rpm
```
**Purpose:** Download and install Splunk Enterprise (version 10.9.0.3, current as of this writing).

> **If this link no longer works (Splunk releases new versions over time):** Go to [splunk.com/download/splunk-enterprise](https://www.splunk.com/en_us/download/splunk-enterprise.html) → **Linux** tab → find the **.rpm** row (not `.deb` — that's for Ubuntu/Debian, not Amazon Linux) → click **Copy wget link** → paste and run that *entire* copied command as-is. Do not try to hand-edit a version number into the URL yourself — each release has a unique build hash (like `ea9017c935fa` above) that can't be guessed, so copy the real link instead of typing a placeholder.

> **Important — Splunk 10.9 removed `--run-as-root` entirely:** Starting with version 10.9, Splunk Enterprise refuses to run as the `root` user at all (`--run-as-root` is accepted as a flag but silently ignored, then startup fails with "Running Splunk Enterprise as root is not supported"). A dedicated non-root user is now required. The steps below create one and run everything as that user instead — this is not optional on 10.9+.

**Topic Name:** Create a Dedicated Splunk User and Fix Ownership
**Command**
```bash
sudo useradd -m splunk
sudo chown -R splunk:splunk /opt/splunk
```
**Purpose:** Create the non-root account Splunk now requires, and give it ownership of the install directory (it was installed as root via `rpm -i`, so ownership needs correcting).

**Topic Name:** Start Splunk (Fully Non-Interactive, as the splunk User)
**Command**
```bash
sudo su - splunk -c "/opt/splunk/bin/splunk start --accept-license --answer-yes --no-prompt --seed-passwd 'ChangeMe123!'"
```
**Purpose:** Start Splunk for the first time, as the `splunk` user, with zero interactive prompts:
- `--accept-license` + `--answer-yes` + `--no-prompt` together skip the entire page-by-page EULA walkthrough (no more pressing `y` a dozen times).
- `--seed-passwd 'ChangeMe123!'` sets a known admin password directly, instead of typing it twice at a hidden prompt (where a typo causes "Passwords did not match" and makes you start over). The username stays the default, `admin`.

**Topic Name:** Verify
**Command**
```bash
sudo su - splunk -c "/opt/splunk/bin/splunk status"
```
**Purpose:** Confirm `splunkd is running`.

**Topic Name:** Enable Auto-Start on Boot
**Command**
```bash
sudo /opt/splunk/bin/splunk enable boot-start -user splunk
```
**Purpose:** Make Splunk survive a VM reboot, running as the `splunk` user (not root) — the `-user splunk` flag is required here for the same reason as above.

---

## Step 6 — Open Splunk Web

**Command**
```
https://MASTER_PUBLIC_IP:8000
```
**Purpose:** Log in with `admin` / `ChangeMe123!` (set non-interactively in Step 5 — change this to your own password if you used a different one).

---

## Step 7 — Enable the Receiving Port (on Master)

**Command**
```bash
sudo su - splunk -c "/opt/splunk/bin/splunk enable listen 9997 -auth admin:ChangeMe123!"
sudo su - splunk -c "/opt/splunk/bin/splunk display listen"
```
**Purpose:** Open port 9997 so the Master can receive forwarded logs.
**Expected Output:**
```
9997
```

---

## Step 8 — Install Universal Forwarder (on Slave)

**Command**
```bash
wget -O splunkforwarder.rpm "https://download.splunk.com/products/universalforwarder/releases/10.9.0.3/linux/splunkforwarder-10.9.0.3-ea9017c935fa.x86_64.rpm"
sudo rpm -i splunkforwarder.rpm
sudo useradd -m splunkfwd
sudo chown -R splunkfwd:splunkfwd /opt/splunkforwarder
sudo su - splunkfwd -c "/opt/splunkforwarder/bin/splunk start --accept-license --answer-yes --no-prompt --seed-passwd 'ChangeMe123!'"
sudo su - splunkfwd -c "/opt/splunkforwarder/bin/splunk status"
sudo /opt/splunkforwarder/bin/splunk enable boot-start -user splunkfwd
```
**Purpose:** Install the Universal Forwarder (version 10.9.0.3, current as of this writing), then start it the same non-root way as Splunk Enterprise in Step 5 — the same `--run-as-root` removal applies here too, since it's the same underlying splunkd. A separate user (`splunkfwd`, distinct from the Master's `splunk` user) keeps the two roles cleanly separated if you ever run both on one box.

> **If this link no longer works:** Go to [splunk.com/download/universal-forwarder](https://www.splunk.com/en_us/download/universal-forwarder.html) → **Linux** tab → the **.rpm** row → **Copy wget link** → run that copied command as-is, same as the note in Step 5.

---

## Step 9 — Point Slave at Master

**Command (on the Slave — replace with your actual Master private IP)**
```bash
sudo su - splunkfwd -c "/opt/splunkforwarder/bin/splunk add forward-server 10.0.1.10:9997 -auth admin:ChangeMe123!"
```
**Purpose:** Tell the forwarder where to send logs, authenticating as the forwarder's own `admin` user (set in Step 8) rather than being prompted interactively.

---

## Step 10 — Verify Forwarding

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

## Step 11 — Configure Log Monitoring on the Slave

> **Permission gotcha with the non-root user:** Now that the forwarder runs as `splunkfwd` instead of root, it can't actually read protected files like `/var/log/secure` by default (those are normally `root`-only, mode `600`). Without the fix below, `add monitor /var/log` appears to succeed, but the forwarder silently can't read the one log file this whole lab cares about most. Grant read access first:

**Command**
```bash
sudo setfacl -R -m u:splunkfwd:rX /var/log
sudo setfacl -d -R -m u:splunkfwd:rX /var/log
```
**Purpose:** Give `splunkfwd` read (and directory-traverse) access across `/var/log`, and make that the *default* ACL too — so log rotation (which creates new files) doesn't quietly break access again tomorrow.

**Topic Name:** Add the Monitor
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

## Step 12 — Restart the Universal Forwarder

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

**Topic Name:** Verify Data Is Arriving (in Splunk Web on Master)
**Command**
```
Search & Reporting → index=*
```
**Purpose:** If events appear, the forwarder is successfully sending data to the Master. This is the moment the whole pipeline (Slave → 9997 → Master) is confirmed working end to end.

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
