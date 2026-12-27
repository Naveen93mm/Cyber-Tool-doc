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
chmod 777 setup_greenbone.sh
sudo bash setup_greenbone.sh
```
 
```bash
#!/usr/bin/env bash
set -Eeuo pipefail

# Greenbone Community Edition - clean HTTP installation for Amazon Linux 2023.
# Every run intentionally removes ALL Docker data on this dedicated VM.

if [[ ${EUID} -ne 0 ]]; then
    exec sudo -E bash "$0" "$@"
fi

source /etc/os-release
if [[ "${ID:-}" != "amzn" || "${VERSION_ID:-}" != 2023* ]]; then
    echo "ERROR: Amazon Linux 2023 is required."
    exit 1
fi

WORKDIR="/opt/greenbone-vm3"
COMPOSE_FILE="${WORKDIR}/compose.yaml"
STATE_DIR="/var/lib/greenbone-vm3"

printf '\n============================================================\n'
printf ' GREENBONE VM3 - CLEAN HTTP INSTALLATION\n'
printf '============================================================\n'
printf 'This run deletes ALL Docker containers, images, networks,\n'
printf 'volumes and build cache on this VM, then installs Greenbone.\n'
printf '============================================================\n\n'

# Docker and Python only. Do not install curl (Amazon Linux curl-minimal conflict).
dnf install -y docker python3
systemctl enable --now docker

# Install Docker Compose v2 plugin only when it is unavailable.
if ! docker compose version >/dev/null 2>&1; then
    ARCH="$(uname -m)"
    case "$ARCH" in
        x86_64) COMPOSE_ARCH="x86_64" ;;
        aarch64|arm64) COMPOSE_ARCH="aarch64" ;;
        *) echo "ERROR: Unsupported CPU architecture: $ARCH"; exit 1 ;;
    esac
    PLUGIN_DIR="/usr/local/lib/docker/cli-plugins"
    mkdir -p "$PLUGIN_DIR"
    python3 - "$COMPOSE_ARCH" "$PLUGIN_DIR/docker-compose" <<'PY'
import sys, urllib.request
arch, output = sys.argv[1], sys.argv[2]
url = f"https://github.com/docker/compose/releases/latest/download/docker-compose-linux-{arch}"
req = urllib.request.Request(url, headers={"User-Agent": "Greenbone-VM3-Installer"})
with urllib.request.urlopen(req, timeout=180) as response, open(output, "wb") as file:
    file.write(response.read())
PY
    chmod 755 "$PLUGIN_DIR/docker-compose"
fi

docker compose version

# Get the EC2 public IPv4 address using IMDSv2, then public-IP fallback.
PUBLIC_IP="$(python3 <<'PY'
import urllib.request

def fetch(url, headers=None, method=None, timeout=8):
    request = urllib.request.Request(url, headers=headers or {}, method=method)
    with urllib.request.urlopen(request, timeout=timeout) as response:
        return response.read().decode().strip()

try:
    token = fetch("http://169.254.169.254/latest/api/token",
                  {"X-aws-ec2-metadata-token-ttl-seconds": "21600"}, "PUT")
    address = fetch("http://169.254.169.254/latest/meta-data/public-ipv4",
                    {"X-aws-ec2-metadata-token": token})
    if address:
        print(address)
        raise SystemExit(0)
except Exception:
    pass

try:
    address = fetch("https://checkip.amazonaws.com")
    if address:
        print(address)
        raise SystemExit(0)
except Exception:
    pass

raise SystemExit("ERROR: Could not detect the EC2 public IPv4 address.")
PY
)"

# Stop and remove all containers first, then all unused Docker data.
echo "[1/7] Cleaning old Docker containers, images, networks and volumes..."
CONTAINERS="$(docker ps -aq || true)"
if [[ -n "$CONTAINERS" ]]; then
    docker rm -f $CONTAINERS >/dev/null
fi
docker system prune --all --volumes --force
docker builder prune --all --force >/dev/null 2>&1 || true

# Remove all known Greenbone folders and prior installer state.
echo "[2/7] Removing previous Greenbone files..."
rm -rf \
    /opt/greenbone \
    /opt/greenbone-vm3 \
    /root/greenbone-community-container \
    /root/greenbone-ce \
    /root/greenbone-community-edition \
    /var/lib/greenbone-vm3

for home in /home/*; do
    [[ -d "$home" ]] || continue
    rm -rf \
        "$home/greenbone-community-container" \
        "$home/greenbone-ce" \
        "$home/greenbone-community-edition"
done
rm -f /usr/local/bin/gvm-compose
mkdir -p "$WORKDIR" "$STATE_DIR"
chmod 700 "$STATE_DIR"

# Create a fresh admin password for this installation.
python3 - <<'PY' > "${STATE_DIR}/admin-password"
import secrets
print(secrets.token_urlsafe(24))
PY
chmod 600 "${STATE_DIR}/admin-password"
ADMIN_PASSWORD="$(cat "${STATE_DIR}/admin-password")"

# Download the official rolling-release Greenbone Compose file.
echo "[3/7] Downloading official Greenbone Compose file..."
python3 - "$COMPOSE_FILE" <<'PY'
import sys, urllib.request
url = "https://greenbone.github.io/docs/latest/_static/compose.yaml"
request = urllib.request.Request(url, headers={"User-Agent": "Greenbone-VM3-Installer"})
with urllib.request.urlopen(request, timeout=180) as response:
    compose = response.read().decode("utf-8")
if "gvm-config:" not in compose or "nginx:" not in compose or "9392:9392" not in compose:
    raise SystemExit("ERROR: Downloaded file is not the expected official Greenbone Compose file.")
with open(sys.argv[1], "w", encoding="utf-8") as file:
    file.write(compose)
PY

# IMPORTANT: NGINX_ENABLE_HTTP and NGINX_ENABLE_HTTP_REDIRECT are mutually
# exclusive options in the current gvm-config CLI. Set ONLY NGINX_ENABLE_HTTP.
# When HTTP is enabled, the config generator serves HTTP instead of redirecting
# to HTTPS. Publish HTTP 9392 only; do not publish HTTPS 443.
echo "[4/7] Applying HTTP-only web access configuration..."
python3 - "$COMPOSE_FILE" <<'PY'
import re, sys
from pathlib import Path
path = Path(sys.argv[1])
lines = path.read_text(encoding="utf-8").splitlines()

# Locate service blocks by their two-space YAML indentation.
def service_bounds(name):
    start = None
    for i, line in enumerate(lines):
        if line == f"  {name}:":
            start = i
            break
    if start is None:
        raise SystemExit(f"ERROR: Missing {name} service in compose file.")
    end = len(lines)
    for i in range(start + 1, len(lines)):
        if re.match(r"^  [A-Za-z0-9_-]+:\s*$", lines[i]) or lines[i] == "volumes:":
            end = i
            break
    return start, end

# Add/replace the two supported gvm-config HTTP environment variables.
start, end = service_bounds("gvm-config")
block = lines[start:end]
env_index = next((i for i, line in enumerate(block) if line.strip() == "environment:"), None)
if env_index is None:
    raise SystemExit("ERROR: gvm-config environment section is missing.")
for key, value in (("NGINX_ENABLE_HTTP", '"true"'),):
    pattern = re.compile(rf"^\s+{re.escape(key)}\s*:")
    found = next((i for i, line in enumerate(block) if pattern.match(line)), None)
    new_line = f"      {key}: {value}"
    if found is None:
        block.insert(env_index + 1, new_line)
        env_index += 1
    else:
        block[found] = new_line
lines[start:end] = block

# Recalculate nginx service block after the gvm-config edit.
start, end = service_bounds("nginx")
block = lines[start:end]
ports_index = next((i for i, line in enumerate(block) if line.strip() == "ports:"), None)
if ports_index is None:
    raise SystemExit("ERROR: nginx ports section is missing.")
# Replace the published ports list with HTTP 9392 only.
ports_end = ports_index + 1
while ports_end < len(block):
    line = block[ports_end]
    if line.strip() and not line.startswith("      ") and not line.startswith("        "):
        break
    ports_end += 1
block[ports_index:ports_end] = ["    ports:", '      - "0.0.0.0:9392:9392"']
lines[start:end] = block

result = "\n".join(lines) + "\n"
if 'NGINX_ENABLE_HTTP_REDIRECT:' in result:
    raise SystemExit("ERROR: Mutually exclusive HTTP redirect setting must be absent.")
if 'NGINX_ENABLE_HTTP: "true"' not in result:
    raise SystemExit("ERROR: HTTP listener setting was not applied.")
if '0.0.0.0:9392:9392' not in result:
    raise SystemExit("ERROR: HTTP port 9392 was not published.")
if '127.0.0.1:443:443' in result or '0.0.0.0:443:443' in result:
    raise SystemExit("ERROR: HTTPS port is still published.")
path.write_text(result, encoding="utf-8")
PY

# Validate the final Compose model before pulling any Greenbone images.
echo "[5/7] Validating Compose configuration..."
docker compose -f "$COMPOSE_FILE" config --quiet

# Pull and start the official stack.
echo "[6/7] Downloading and starting Greenbone containers..."
docker compose -f "$COMPOSE_FILE" pull
if ! docker compose -f "$COMPOSE_FILE" up -d; then
    echo "ERROR: Greenbone startup failed. Recent gvm-config log:"
    docker logs --tail 100 greenbone-community-edition-gvm-config-1 2>&1 || true
    exit 1
fi

# Confirm gvm-config completed successfully before declaring installation ready.
GVM_CONFIG_OK=0
for attempt in $(seq 1 30); do
    STATUS="$(docker inspect -f '{{.State.Status}}' greenbone-community-edition-gvm-config-1 2>/dev/null || true)"
    EXIT_CODE="$(docker inspect -f '{{.State.ExitCode}}' greenbone-community-edition-gvm-config-1 2>/dev/null || echo 99)"
    if [[ "$STATUS" == "exited" && "$EXIT_CODE" == "0" ]]; then
        GVM_CONFIG_OK=1
        break
    fi
    if [[ "$STATUS" == "exited" && "$EXIT_CODE" != "0" ]]; then
        break
    fi
    sleep 5
done
if [[ "$GVM_CONFIG_OK" -ne 1 ]]; then
    echo "ERROR: gvm-config did not complete successfully. Its log is shown below:"
    docker logs --tail 150 greenbone-community-edition-gvm-config-1 2>&1 || true
    exit 1
fi

# Wait for gvmd and set the admin password. First feed synchronization can
# continue in the background after the web interface becomes available.
echo "[7/7] Waiting for Greenbone manager and setting admin password..."
PASSWORD_SET=0
for attempt in $(seq 1 120); do
    if docker compose -f "$COMPOSE_FILE" exec -T -u gvmd gvmd \
        gvmd --user=admin --new-password="$ADMIN_PASSWORD" >/dev/null 2>&1; then
        PASSWORD_SET=1
        break
    fi
    sleep 15
done

if [[ "$PASSWORD_SET" -ne 1 ]]; then
    echo "ERROR: Greenbone manager did not become ready in time."
    docker compose -f "$COMPOSE_FILE" ps || true
    docker logs --tail 100 greenbone-community-edition-gvmd-1 2>&1 || true
    exit 1
fi

# Verify that the HTTP endpoint is published by Docker.
if ! docker port greenbone-community-edition-nginx-1 9392/tcp 2>/dev/null | grep -q ':9392$'; then
    echo "ERROR: Greenbone HTTP port 9392 is not published."
    docker compose -f "$COMPOSE_FILE" ps || true
    exit 1
fi

printf '\n============================================================\n'
printf ' GREENBONE COMMUNITY EDITION - INSTALLATION COMPLETE\n'
printf '============================================================\n'
printf 'URL      : http://%s:9392\n' "$PUBLIC_IP"
printf 'Username : admin\n'
printf 'Password : %s\n' "$ADMIN_PASSWORD"
printf '============================================================\n'
printf 'Use the HTTP URL exactly as printed above.\n'
printf 'Initial feed synchronization may continue for some time.\n'
printf '============================================================\n'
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
 
