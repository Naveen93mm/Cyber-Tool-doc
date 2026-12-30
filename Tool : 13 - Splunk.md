# Splunk Centralized Log Monitoring Lab (SOC Lab)
### Two-VM Practical Training Guide (Amazon Linux 2023, 8 GB RAM, 60 GB disk)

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

> Paste one code block at a time and wait for it to finish. Admin password used in this lab: `SplunkLab@123` (no `!`, because `!` causes `-bash: event not found`).

## Before you start — Launch and Security Group

Launch `Splunk-Master` and `Splunk-Slave` in the same VPC. Do **not** use "All traffic": anyone on the internet could log in with the lab password.

| On | Port | Source |
|---|---|---|
| Master | 22 | Your IP |
| Master | 8000 | Your IP |
| Master | 9997 | Slave's Security Group |
| Slave | 22 | Your IP |

---

# A. MASTER MACHINE (run everything here on the Master only)

**Topic Name:** Step 1 — Remove Old Splunk
**Command**
```bash
sudo systemctl disable --now Splunkd.service 2>/dev/null
sudo pkill -9 -f /opt/splunk/
sudo rpm -e splunk 2>/dev/null
sudo rm -rf /opt/splunk /etc/systemd/system/Splunkd.service* /etc/init.d/splunk
sudo systemctl daemon-reload
```
**Purpose:** Start clean, even after a half-finished attempt. **This deletes all old logs, dashboards and alerts.** Errors on a new machine are normal.

**Topic Name:** Step 2 — Download and Install
**Command**
```bash
sudo dnf install -y wget
sudo wget -O /var/tmp/splunk.rpm "https://download.splunk.com/products/splunk/releases/10.9.0.3/linux/splunk-10.9.0.3-ea9017c935fa.x86_64.rpm"
sudo rpm -i /var/tmp/splunk.rpm
id splunk || sudo useradd -m splunk
```
**Purpose:** Install Splunk Enterprise. It must run as the `splunk` user, not root. If the link fails, use **Copy wget link** (.rpm) on the Splunk download page.

**Topic Name:** Step 3 — Configure Password, Port 9997, HTTPS and Fields
**Command**
```bash
sudo mkdir -p /opt/splunk/etc/system/local
sudo tee /opt/splunk/etc/system/local/user-seed.conf >/dev/null <<'EOF'
[user_info]
USERNAME = admin
PASSWORD = SplunkLab@123
EOF
sudo tee /opt/splunk/etc/system/local/inputs.conf >/dev/null <<'EOF'
[splunktcp://9997]
disabled = 0
EOF
sudo tee /opt/splunk/etc/system/local/web.conf >/dev/null <<'EOF'
[settings]
enableSplunkWebSSL = true
EOF
sudo tee /opt/splunk/etc/system/local/props.conf >/dev/null <<'EOF'
[linux_secure]
EXTRACT-src_ip = \bfrom (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})
EXTRACT-user = (?:Failed password for (?:invalid user )?|Accepted \S+ for |Invalid user )(?<user>\S+)
EOF
sudo chown -R splunk:splunk /opt/splunk
```
**Purpose:** Set everything in config files before the first start. The last file creates the `src_ip` and `user` fields used in Part 2.

**Topic Name:** Step 4 — Start and Enable Auto-Start
**Command**
```bash
sudo -H -u splunk /opt/splunk/bin/splunk start --accept-license --answer-yes --no-prompt
sudo -H -u splunk /opt/splunk/bin/splunk stop
sudo /opt/splunk/bin/splunk enable boot-start -systemd-managed 1 -user splunk --accept-license --answer-yes --no-prompt
sudo systemctl enable --now Splunkd.service
```
**Purpose:** Start Splunk with no license prompts and keep it running after a reboot.

**Topic Name:** Step 5 — Verify and Get the Private IP
**Command**
```bash
sleep 30
sudo ss -ltn | grep -E ':8000|:9997'
hostname -I
```
**Purpose:** Both ports 8000 and 9997 should show. Note the first IP as `MASTER_PRIVATE_IP`. Then open `https://MASTER_PUBLIC_IP:8000`, accept the browser warning, and log in as `admin` / `SplunkLab@123`.

---

# B. SLAVE MACHINE (run everything here on the Slave only)

**Topic Name:** Step 1 — Remove Old Forwarder
**Command**
```bash
sudo systemctl disable --now SplunkForwarder.service 2>/dev/null
sudo pkill -9 -f /opt/splunkforwarder/
sudo rpm -e splunkforwarder 2>/dev/null
sudo rm -rf /opt/splunkforwarder /etc/systemd/system/SplunkForwarder.service*
sudo systemctl daemon-reload
```
**Purpose:** Start clean. Errors on a new machine are normal.

**Topic Name:** Step 2 — Enable Login Log File
**Command**
```bash
sudo dnf install -y wget rsyslog
sudo systemctl enable --now rsyslog
```
**Purpose:** Amazon Linux 2023 has no `/var/log/secure` by default. `rsyslog` creates it.

**Topic Name:** Step 3 — Download and Install
**Command**
```bash
sudo wget -O /var/tmp/splunkforwarder.rpm "https://download.splunk.com/products/universalforwarder/releases/10.9.0.3/linux/splunkforwarder-10.9.0.3-ea9017c935fa.x86_64.rpm"
sudo rpm -i /var/tmp/splunkforwarder.rpm
id splunkfwd || sudo useradd -m splunkfwd
```
**Purpose:** Install the Universal Forwarder.

**Topic Name:** Step 4 — Point to Master and Choose Logs
**Command**
```bash
read -p "Enter MASTER PRIVATE IP: " MASTER_IP
```
Type the IP and press Enter, then paste:
```bash
sudo mkdir -p /opt/splunkforwarder/etc/system/local
sudo tee /opt/splunkforwarder/etc/system/local/user-seed.conf >/dev/null <<'EOF'
[user_info]
USERNAME = admin
PASSWORD = SplunkLab@123
EOF
sudo tee /opt/splunkforwarder/etc/system/local/outputs.conf >/dev/null <<EOF
[tcpout]
defaultGroup = lab

[tcpout:lab]
server = $MASTER_IP:9997
EOF
sudo tee /opt/splunkforwarder/etc/system/local/inputs.conf >/dev/null <<'EOF'
[monitor:///var/log/secure]
sourcetype = linux_secure
index = main

[monitor:///var/log/messages]
sourcetype = syslog
index = main
EOF
sudo chown -R splunkfwd:splunkfwd /opt/splunkforwarder
```
**Purpose:** Paste only the `read` line first, type the IP, press Enter. Then paste the rest.

**Topic Name:** Step 5 — Start and Enable Auto-Start
**Command**
```bash
sudo -H -u splunkfwd /opt/splunkforwarder/bin/splunk start --accept-license --answer-yes --no-prompt
sudo -H -u splunkfwd /opt/splunkforwarder/bin/splunk stop
sudo /opt/splunkforwarder/bin/splunk enable boot-start -systemd-managed 1 -user splunkfwd --accept-license --answer-yes --no-prompt
sudo mkdir -p /etc/systemd/system/SplunkForwarder.service.d
sudo tee /etc/systemd/system/SplunkForwarder.service.d/read-logs.conf >/dev/null <<'EOF'
[Service]
AmbientCapabilities=CAP_DAC_READ_SEARCH
EOF
sudo systemctl daemon-reload
sudo systemctl enable --now SplunkForwarder.service
```
**Purpose:** Start the forwarder and let it read root-only logs, even after log rotation.

**Topic Name:** Step 6 — Send Test Events and Verify
**Command**
```bash
for n in 1 2 3 4 5; do logger -t sshd -p authpriv.info "Failed password for invalid user hacker from 203.0.113.5 port 500$n ssh2"; done
sleep 30
sudo ss -tn | grep ':9997'
```
**Purpose:** An `ESTAB` line means the Slave is connected. The test events use a documentation-only IP.

**Topic Name:** Step 7 — Check on the Master (Splunk Web)
**Command**
```spl
index=main sourcetype=linux_secure "Failed password" | stats count by src_ip, user
```
**Purpose:** Run in **Search & Reporting** with **Last 24 hours**. You should see `203.0.113.5` and `hacker`.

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
