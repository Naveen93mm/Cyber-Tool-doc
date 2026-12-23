# Greenbone (OpenVAS / GVM) Vulnerability Scanning Lab
### Three-VM Practical Training Guide

> **Scope & Authorization Notice:** This lab is for **authorized, isolated training environments only**. Only scan VMs you own. Place all three VMs in a private subnet / security group with no public internet exposure beyond trainer-controlled access.

---

## Lab Topology

| VM | Role | Software | Port |
|---|---|---|---|
| VM 1 | Test Server | Website (Nginx), running company site | 80 |
| VM 2 | Production Server | Website (Nginx), running company site | 80 |
| VM 3 | Vulnerability Scanner | Greenbone Community Edition (GVM/OpenVAS) | 9392 (web UI) |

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

Greenbone Community Edition is distributed as a set of containers, so Docker is installed first.

**Command**
```bash
sudo dnf update -y && sudo dnf install -y docker && sudo systemctl enable docker --now && sudo dnf install -y docker-compose-plugin
```
**Purpose:** Install Docker and the Docker Compose plugin needed to run Greenbone's multi-container stack.
**Expected Output:**
```
Complete!
```

---

## 2.2 Install Greenbone Community Edition

**Command**
```bash
git clone https://github.com/greenbone/docker-compose.git ~/greenbone-ce && cd ~/greenbone-ce && sudo docker compose pull
```
**Purpose:** Download the official Greenbone Docker Compose setup and pull all required container images (scanner, manager, web UI, vulnerability feeds).
**Expected Output:**
```
Pulling gvmd ... done
Pulling gsa ... done
Pulling ospd-openvas ... done
```

**Topic Name:** Start Greenbone
**Command**
```bash
cd ~/greenbone-ce && sudo docker compose up -d
```
**Purpose:** Start all Greenbone containers in the background.
**Expected Output:**
```
[+] Running 7/7
 ✔ Container gvmd       Started
 ✔ Container gsa         Started
 ✔ Container ospd-openvas Started
```

> First startup downloads vulnerability feed data and can take 15–30+ minutes. Check progress with `sudo docker compose logs -f notus-scanner`.

---

## 2.3 Get the Admin Password

**Command**
```bash
sudo docker compose exec gvmd su -c "gvmd --get-users --verbose" gvmd
```
**Purpose:** Greenbone auto-generates an `admin` account on first start; this confirms the account exists.
**Expected Output:**
```
admin 8ac...-uuid... Admin
```

> If a password was not printed during first startup, reset it with:
> `sudo docker compose exec gvmd su -c "gvmd --user=admin --new-password=ChangeMe123!" gvmd`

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
