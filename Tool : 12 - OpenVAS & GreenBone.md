# Greenbone (OpenVAS / GVM) Vulnerability Scanning Lab
### Three-VM Practical Training Guide

> **Scope & Authorization Notice:** This lab is for **authorized, isolated training environments only**. Only scan VMs you own. Place all three VMs in a private subnet / security group with no public internet exposure beyond trainer-controlled access.

---

## Lab Topology

| VM | Role | Software | Port | RAM | Storage |
|---|---|---|---|---|---|
| VM 1 | Test Server | Website (Nginx), running company site | 80 | 2 GB | 8 GB |
| VM 2 | Production Server | Website (Nginx), running company site | 80 | 2 GB | 8 GB |
| VM 3 | Vulnerability Scanner | Greenbone Community Edition (GVM/OpenVAS) | 9392 (web UI) | 8 GB (minimum) | 30 GB (vulnerability feed data is large) |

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

## 2.1 Install Docker (Prerequisite)

Greenbone Community Edition is distributed as a set of containers, so Docker is installed first. **Amazon Linux 2023 has no `docker-compose-plugin` package in its repos**, and `git` is not installed by default either — both are handled manually below. The script is safe to re-run (paste twice, run it again later) without breaking anything.

Save as `setup_docker.sh` and run:
```bash
chmod +x setup_docker.sh
sudo bash setup_docker.sh
```

```bash
#!/bin/bash
# Install Docker + Git + Docker Compose plugin on Amazon Linux 2023
# Safe to re-run any number of times.
set -uo pipefail

echo "[1/4] Updating system..."
sudo dnf update -y

echo "[2/4] Installing Docker and Git..."
sudo dnf install -y docker git

echo "[3/4] Enabling and starting Docker..."
sudo systemctl enable docker --now

echo "[4/4] Installing Docker Compose plugin (manual binary — not packaged for AL2023)..."
PLUGIN_DIR="/usr/libexec/docker/cli-plugins"
sudo mkdir -p "$PLUGIN_DIR"
if [ -x "$PLUGIN_DIR/docker-compose" ]; then
    echo "Docker Compose plugin already installed, skipping download."
else
    sudo curl -fsSL https://github.com/docker/compose/releases/latest/download/docker-compose-linux-x86_64 -o "$PLUGIN_DIR/docker-compose"
    sudo chmod +x "$PLUGIN_DIR/docker-compose"
fi

echo "=========================================="
docker compose version
echo "Docker + Compose ready."
echo "=========================================="
```

**Purpose:**
- Install Docker and Git (neither assumed to be present on a fresh Amazon Linux 2023 VM).
- Manually install the Docker Compose plugin binary, since Amazon Linux 2023's repos don't carry `docker-compose-plugin`.
- Skip the plugin download if it's already there, so the script can be pasted and re-run safely.

**Expected Output (end of script):**
```
Docker Compose version v2.x.x
Docker + Compose ready.
==========================================
```

---

## 2.2 Install Greenbone Community Edition

> **Correction:** There is no `greenbone/docker-compose` GitHub repository — trying to `git clone` it prompts for GitHub credentials because Git can't tell a 404 apart from a private repo, then just fails. Greenbone's official docs don't use `git clone` at all; they provide a ready-made setup script and compose file, downloaded directly with `curl`. That's the correct method used below.

**Command**
```bash
mkdir -p ~/greenbone-ce && cd ~/greenbone-ce && curl -fsSL -O https://greenbone.github.io/docs/latest/_static/setup-and-start-greenbone-community-edition.sh && chmod u+x setup-and-start-greenbone-community-edition.sh
```
**Purpose:** Download Greenbone's official all-in-one setup script, which fetches the compose file and container images for you.
**Expected Output:** `setup-and-start-greenbone-community-edition.sh` saved into `~/greenbone-ce`.

**Topic Name:** Run the Setup Script
**Command**
```bash
cd ~/greenbone-ce && ./setup-and-start-greenbone-community-edition.sh
```
**Purpose:** Pull all required container images (scanner, manager, web UI, vulnerability feeds) and start them, in one step.
**Expected Output (simulated):**
```
Pulling gvmd ... done
Pulling gsa ... done
Pulling ospd-openvas ... done
[+] Running 7/7
 ✔ Container gvmd       Started
 ✔ Container gsa         Started
 ✔ Container ospd-openvas Started
```

> First startup downloads vulnerability feed data and can take 15–30+ minutes.

> **Important:** The setup script does **not** always put the compose file in the folder you ran it from (`~/greenbone-ce`) — it may save it to its own default location instead (e.g. `$HOME/openvas` or `$HOME/greenbone-community-container`). Running `cd ~/greenbone-ce && sudo docker compose up -d` afterwards then fails with `no configuration file provided: not found`, because there's no compose file in that folder. Locate the real file once, and use its full path with `-f` from then on — don't rely on plain `docker compose` picking it up automatically.

**Topic Name:** Locate the Compose File
**Command**
```bash
COMPOSE_FILE=$(sudo find "$HOME" -maxdepth 3 \( -iname "docker-compose.yml" -o -iname "compose.yaml" \) 2>/dev/null | head -n1)
echo "Compose file found at: $COMPOSE_FILE"
```
**Purpose:** Search the home directory for wherever the setup script actually saved the compose file, and store that path for reuse.
**Expected Output (actual path will vary by install; a common one looks like this):**
```
Compose file found at: /root/greenbone-community-container/compose.yaml
```

> **Note:** `COMPOSE_FILE` is just a shell variable — it only lasts for the current terminal session. If you open a new terminal (or reconnect via SSH) later, re-run the `find` command above first before using `$COMPOSE_FILE` again.

**Topic Name:** Check Progress / View Logs
**Command**
```bash
sudo docker compose -f "$COMPOSE_FILE" logs -f notus-scanner
```
**Purpose:** Watch the vulnerability feed download progress live (press `Ctrl+C` to stop watching, without stopping the container).

**Topic Name:** Re-running Later
**Command**
```bash
sudo docker compose -f "$COMPOSE_FILE" up -d
```
**Purpose:** Once installed, this is the normal command to (re)start the containers — e.g. after a VM reboot. Using `-f "$COMPOSE_FILE"` means it works from any directory, not just the one the script happened to save the file in.

---

## 2.3 Get the Admin Password

The setup script prints a line like `Password for admin user: ...` near the end of its output — but because container log lines keep streaming in at the same time, that password frequently lands jumbled together with other text and becomes unreadable. Don't try to decode it from a garbled line — just set a known password directly instead.

**Command**
```bash
sudo docker compose -f "$COMPOSE_FILE" exec gvmd su -c "gvmd --user=admin --new-password=ChangeMe123!" gvmd
```
**Purpose:** Set the `admin` account to a password you know for certain, instead of relying on the auto-generated one from the install output.
**Expected Output:**
```
md manage:   INFO: Modifying user password.
```

**Topic Name:** Confirm the Account Exists
**Command**
```bash
sudo docker compose -f "$COMPOSE_FILE" exec gvmd su -c "gvmd --get-users --verbose" gvmd
```
**Purpose:** Double-check the `admin` account is present after the password change.
**Expected Output:**
```
admin 8ac...-uuid... Admin
```

---

## 2.4 Access the Web Interface (GSA)

**Command**
```
https://<VM3-Private-IP>:9392
```
**Purpose:** Open Greenbone Security Assistant (the web UI) in a browser and log in with the `admin` account from Step 2.3.
**Expected Output:** Greenbone dashboard loads, showing Tasks, Scans, and Reports menus.

---

## 2.5 Basic Scan Workflow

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

## 2.6 Understanding Severity Levels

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
