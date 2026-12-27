# Greenbone (OpenVAS / GVM) Vulnerability Scanning Lab
### Three-VM Practical Training Guide
 
> **Scope & Authorization Notice:** This lab is for **authorized, isolated training environments only**. Only scan VMs you own. Place all three VMs in a private subnet / security group with no public internet exposure beyond trainer-controlled access.
 
---
 
## Lab Topology
 
| VM | Role | Software | Port | RAM | Storage |
|---|---|---|---|---|---|
| VM 1 | Test Server | Website (Nginx), running company site | 80 | 2 GB | 8 GB |
| VM 2 | Production Server | Website (Nginx), running company site | 80 | 2 GB | 8 GB |
| VM 3 | Vulnerability Scanner | Greenbone Community Edition (GVM/OpenVAS) | 9392 (web UI) | 8 GB (minimum) | 60 GB (vulnerability feed data is large) |
 
> **Note on VM3 sizing:** Greenbone's containers (gvmd, ospd-openvas, the vulnerability feed sync, PostgreSQL) are memory- and disk-hungry compared to the other labs in this series. 8 GB RAM is the practical minimum — anything less risks the same kind of OOM kill seen during the John the Ripper compile. 30 GB storage leaves room for the feed data, which grows over time.
 
```
          ┌───────────────┐        ┌───────────────┐
          │  VM1 - Test   │        │ VM2 - Prod    │
          │  Nginx :80    │        │ Nginx :80     │
          └───────▲───────┘        └───────▲───────┘
                  │                        │
                  └──────────┬─────────────┘
                             │  scans both
                      ┌──────┴───────┐
                      │  VM3         │
                      │  Greenbone   │
                      │  :9392 (web) │
                      └──────────────┘
```
 
---
 
# PART 1 — VM 1 & VM 2: Website Servers
 
The same script deploys the company website on both VM1 (Test Server) and VM2 (Production Server) — run it once on each VM.
 
## 1.1 Install & Deploy Website (Nginx)
 
Save as `setup_webserver.sh` and run on **both** VM1 and VM2:
 
```bash
chmod +x setup_webserver.sh
sudo bash setup_webserver.sh
```
 
```bash
#!/bin/bash
# Deploy company website on port 80 (Nginx)
# Safe to re-run: removes old site content before redeploying.
set -e
 
echo "[1/4] Updating system..."
sudo dnf update -y
 
echo "[2/4] Installing Nginx..."
sudo dnf install -y nginx
 
echo "[3/4] Deploying a sample website..."
sudo rm -rf /usr/share/nginx/html/*
echo "<h1>Company Website - $(hostname)</h1><p>Server role: set me in /etc/hostname</p>" | sudo tee /usr/share/nginx/html/index.html
 
echo "[4/4] Starting Nginx..."
sudo systemctl enable nginx
sudo systemctl start nginx
 
IP=$(hostname -I | awk '{print $1}')
echo "=========================================="
echo "Website deployed. Visit: http://${IP}"
echo "=========================================="
```
 
**Purpose:**
- Install Nginx and deploy a simple placeholder site on port 80.
- Confirm each VM (Test and Production) is independently reachable, so Greenbone has two real targets to scan.
 
**Expected Output (end of script):**
```
==========================================
Website deployed. Visit: http://172.31.x.x
==========================================
```
 
---
 
## 1.2 Verify in Browser
 
Open each VM's URL separately:
```
http://<VM1-Private-IP>   (Test Server)
http://<VM2-Private-IP>   (Production Server)
```
Both should show the "Company Website" placeholder page.
 
---
 
# PART 2 — VM 3: Greenbone Vulnerability Scanner
 
## 2.1 One Script: Install Docker + Deploy Greenbone + Set Admin Password
 
Everything VM3 needs — Docker, Git, the Compose plugin, Greenbone itself, and a known admin password — in a single script. It is safe to paste and re-run any number of times without breaking anything.
 
> **Why one script:** Earlier revisions of this lab had the trainer manually find the compose file and store it in a shell variable (`COMPOSE_FILE=...`). That variable disappears the moment you close the terminal, switch from `root` back to `ec2-user`, or reconnect — and every command after that fails with confusing errors like `compose file "/home/ec2-user" is invalid`. This script avoids that entirely: it installs a small permanent helper command, `gvm-compose`, that re-locates the real compose file **fresh, every single time it's run** — so you never have to set or remember a variable again, in this session or any future one.
 
Save as `setup_greenbone.sh` and run:
```bash
chmod +x setup_greenbone.sh
sudo bash setup_greenbone.sh
```
 
```bash
#!/bin/bash
# VM3 - One-shot Greenbone (GVM/OpenVAS) setup on Amazon Linux 2023
# Installs Docker, Git, Compose plugin, deploys Greenbone, and sets
# a known admin password. Safe to re-run any number of times.
set -uo pipefail
 
echo "[1/6] Updating system..."
sudo dnf update -y
 
echo "[2/6] Installing Docker and Git..."
sudo dnf install -y docker git
 
echo "[3/6] Enabling and starting Docker..."
sudo systemctl enable docker --now
 
echo "[4/6] Installing Docker Compose plugin (manual binary — not packaged for AL2023)..."
PLUGIN_DIR="/usr/libexec/docker/cli-plugins"
sudo mkdir -p "$PLUGIN_DIR"
if [ -x "$PLUGIN_DIR/docker-compose" ]; then
    echo "Docker Compose plugin already installed, skipping download."
else
    sudo curl -fsSL https://github.com/docker/compose/releases/latest/download/docker-compose-linux-x86_64 -o "$PLUGIN_DIR/docker-compose"
    sudo chmod +x "$PLUGIN_DIR/docker-compose"
fi
 
echo "[5/6] Installing permanent 'gvm-compose' helper command..."
# This wrapper re-finds the compose file every time it's called, so no
# shell variable ever needs to be set or remembered, in any session.
sudo tee /usr/local/bin/gvm-compose > /dev/null <<'WRAPPER'
#!/bin/bash
COMPOSE_FILE=$(find /root /home -maxdepth 4 \( -iname "docker-compose.yml" -o -iname "compose.yaml" \) 2>/dev/null | grep -i -E "greenbone|openvas" | head -n1)
if [ -z "$COMPOSE_FILE" ]; then
    echo "ERROR: Could not find the Greenbone compose file under /root or /home." >&2
    exit 1
fi
exec docker compose -f "$COMPOSE_FILE" "$@"
WRAPPER
sudo chmod +x /usr/local/bin/gvm-compose
 
echo "[6/6] Downloading and running the official Greenbone setup script..."
mkdir -p ~/greenbone-ce && cd ~/greenbone-ce
if [ ! -f setup-and-start-greenbone-community-edition.sh ]; then
    curl -fsSL -O https://greenbone.github.io/docs/latest/_static/setup-and-start-greenbone-community-edition.sh
    chmod u+x setup-and-start-greenbone-community-edition.sh
fi
./setup-and-start-greenbone-community-edition.sh
 
echo "Waiting for gvmd to be ready before setting the password..."
sleep 20
 
echo "Setting a known admin password..."
sudo gvm-compose exec gvmd su -c "gvmd --user=admin --new-password=ChangeMe123!" gvmd
 
IP=$(hostname -I | awk '{print $1}')
echo "=========================================="
echo " Greenbone setup complete."
echo " Web UI:   https://${IP}:9392"
echo " Username: admin"
echo " Password: ChangeMe123!"
echo " (feed data may still be loading for a while — see the script's own message above)"
echo "=========================================="
```
 
**Purpose:**
- Install Docker, Git, and the Docker Compose plugin (none of which ship by default on Amazon Linux 2023).
- Install a permanent `gvm-compose` helper command, so every future `docker compose` command for Greenbone — in *any* terminal session, today or next week — just works, with no variable to set first.
- Run Greenbone's official setup script to pull and start all containers.
- Set the admin password to a known value directly, instead of trying to read it off the install output (which often gets jumbled with other log lines and becomes unreadable).
 
**Expected Output (end of script):**
```
==========================================
 Greenbone setup complete.
 Web UI:   https://172.31.x.x:9392
 Username: admin
 Password: ChangeMe123!
 (feed data may still be loading for a while — see the script's own message above)
==========================================
```
 
---
 
## 2.2 Everyday Commands (After Install)
 
From now on, in any terminal, on this VM, use `gvm-compose` exactly like `docker compose` — it finds the right file automatically every time.
 
**Topic Name:** Check Container Status
**Command**
```bash
sudo gvm-compose ps
```
**Purpose:** See which Greenbone containers are running.
 
**Topic Name:** View Logs (All Containers)
**Command**
```bash
sudo gvm-compose logs -f
```
**Purpose:** Watch live logs, e.g. to see feed-loading progress. Press `Ctrl+C` to stop watching (this does not stop the containers).
 
**Topic Name:** Restart Everything (e.g. After a Reboot)
**Command**
```bash
sudo gvm-compose up -d
```
**Purpose:** Start all containers again — works from any directory, any session.
 
**Topic Name:** Reset the Admin Password Again (If Needed)
**Command**
```bash
sudo gvm-compose exec gvmd su -c "gvmd --user=admin --new-password=NewPassword123!" gvmd
```
**Purpose:** Change the admin password at any time.
 
---
 
## 2.3 Access the Web Interface (GSA)
 
**Command**
```
https://<VM3-Public-IP>:9392
```
**Purpose:** Open Greenbone Security Assistant (the web UI) in a browser and log in with `admin` / `ChangeMe123!` (set automatically by the script in Step 2.1).
**Expected Output:** Greenbone dashboard loads, showing Tasks, Scans, and Reports menus.
 
> **If the page won't load ("refused to connect"):** Run `sudo gvm-compose ps` and check the `nginx` container's PORTS column. By default, Greenbone binds the web UI to `127.0.0.1:9392` — reachable only from inside VM3 itself, not from outside, no matter what the security group allows. Fix it by exposing it to all interfaces:
> ```bash
> COMPOSE_FILE=$(sudo find /root /home -maxdepth 4 \( -iname "docker-compose.yml" -o -iname "compose.yaml" \) 2>/dev/null | grep -i -E "greenbone|openvas" | head -n1)
> sudo sed -i 's/127.0.0.1:9392:9392/0.0.0.0:9392:9392/' "$COMPOSE_FILE"
> sudo gvm-compose up -d
> ```
> Then confirm the security group allows inbound TCP 9392 from your IP, and re-check `sudo gvm-compose ps` — the port should now show `0.0.0.0:9392->9392/tcp`.
 
---
 
## 2.4 Basic Scan Workflow
 
### Step 1 — Create a Target (Test Server)
In the GSA web UI: **Configuration → Targets → New Target**
- Name: `Test-Server`
- Hosts: `<VM1-Private-IP>`
 
**Purpose:** Tell Greenbone which host to scan.
 
---
 
### Step 2 — Create a Task
**Scans → Tasks → New Task**
- Name: `Test-Server-Scan`
- Scan Targets: `Test-Server`
- Scan Config: `Full and fast`
 
**Purpose:** Define what scan to run and against which target.
 
---
 
### Step 3 — Start the Scan
Click the ▶ (start) icon next to the task.
 
**Purpose:** Launch the vulnerability scan against VM1.
**Expected Output:** Task status changes from `Requested` → `Running` → `Done`.
 
---
 
### Step 4 — View the Report
**Scans → Reports** → open the completed report.
 
**Purpose:** See every finding Greenbone identified, each tagged with a severity level.
**Expected Output (simulated):**
```
Severity    Vulnerability
High        Outdated Nginx version (CVE-xxxx)
Medium      Missing security headers
Log         Open port 80/tcp detected
```
 
---
 
### Step 5 — Repeat for VM2 (Production Server)
Repeat Steps 1–4 with:
- Target name: `Prod-Server`
- Host: `<VM2-Private-IP>`
- Task name: `Prod-Server-Scan`
 
**Purpose:** Compare findings between the Test and Production servers side by side.
 
---
 
## 2.5 Understanding Severity Levels
 
| Severity | Meaning |
|---|---|
| Critical | Immediate, high-impact risk — patch urgently |
| High | Serious vulnerability, should be fixed soon |
| Medium | Moderate risk, fix in normal patch cycle |
| Low | Minor risk, low priority |
| Log | Informational only — not a vulnerability by itself |
 
---
 
## Lab Isolation & Ethics Checklist
 
- [ ] Greenbone (VM3) only scans VM1 and VM2 — both owned by the trainer.
- [ ] All three VMs are in a private subnet with no public internet exposure.
- [ ] Scan reports are reviewed with students to explain severity, not just to list findings.
 
---
 
### End of Lab Document
 
