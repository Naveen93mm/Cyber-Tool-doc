# Gobuster – Installation & Practical Implementation
### Practical Training Guide (Amazon Linux)

> **Scope & Authorization Notice:** This lab is for **authorized, isolated training environments only**. Only run Gobuster against your own AWS VM or a website you have explicit written permission to test.

---

## 1. Website Installation and Deployment

This script installs Apache and Git, downloads a sample website from GitHub, and deploys it to the Apache web server — giving you a real target to practice Gobuster against. It is safe to re-run on an existing EC2 instance (redeploys cleanly).

**Command**
```bash
chmod +x deploy_website.sh
sudo bash deploy_website.sh
```

```bash
#!/bin/bash
set -e

echo "==========================================="
echo " Apache Website Deployment"
echo "==========================================="

REPO_URL="https://github.com/Naveen93mm/snake.git"
WEB_DIR="/var/www/html"

# Step 1: Update System
sudo yum update -y

# Step 2: Install Required Packages
sudo yum install -y httpd git curl

# Step 3: Enable and Start Apache
sudo systemctl enable httpd
sudo systemctl start httpd

# Step 4: Download Website
TEMP_DIR=$(mktemp -d)
trap 'rm -rf "$TEMP_DIR"' EXIT
git clone "$REPO_URL" "$TEMP_DIR"

# Step 5: Validate Website
if [ ! -f "$TEMP_DIR/index.html" ]; then
    echo "ERROR: index.html not found!"
    exit 1
fi

# Step 6: Remove Existing Website Files
sudo mkdir -p "$WEB_DIR"
sudo find "$WEB_DIR" -mindepth 1 -delete

# Step 7: Deploy Website
rm -rf "$TEMP_DIR/.git"
sudo cp -a "$TEMP_DIR/." "$WEB_DIR/"

# Step 8: Configure Permissions
sudo chown -R apache:apache "$WEB_DIR"
sudo find "$WEB_DIR" -type d -exec chmod 755 {} \;
sudo find "$WEB_DIR" -type f -exec chmod 644 {} \;

# Restore SELinux Context
if command -v restorecon >/dev/null 2>&1; then
    sudo restorecon -RF "$WEB_DIR"
fi

# Step 9: Restart Apache
sudo systemctl restart httpd

# Step 10: Verify Website
curl -fsS http://localhost/ -o /dev/null

# Step 11: Get Public IP
PUBLIC_IP=$(curl -fsS --max-time 10 https://checkip.amazonaws.com || true)

echo "==========================================="
echo " Website Deployment Successful!"
echo " Apache Status: $(systemctl is-active httpd)"
echo " Website URL: http://$PUBLIC_IP"
echo "==========================================="
```

**Purpose:**
- Update the system and install Apache (`httpd`) and Git.
- Deploy a sample website to be used as the Gobuster practice target.
- Set correct ownership/permissions and restore SELinux context.
- Confirm Apache is serving the site and print the public URL.

**Expected Output (end of script):**
```
===========================================
 Website Deployment Successful!
 Apache Status: active
 Website URL: http://<PUBLIC_IP>
===========================================
```

---

**Topic Name:** Verify Apache Status
**Command**
```bash
sudo systemctl status httpd
```
**Purpose:** Confirm Apache is running.

**Topic Name:** Access the Website
**Command**
```
http://YOUR-PUBLIC-IP
```
**Purpose:** Open the deployed site in a browser to confirm it loaded correctly.

---

## 2. Gobuster Installation

Gobuster is an open-source enumeration tool used to discover directories, files, DNS subdomains, and virtual hosts.

**Command**
```bash
chmod +x install_gobuster.sh
sudo bash install_gobuster.sh
```

```bash
#!/bin/bash
set -e

echo "==========================================="
echo " Installing Gobuster - Amazon Linux"
echo "==========================================="

# Step 1: Install Required Packages
sudo yum install -y wget tar gzip

# Step 2: Configure Gobuster Version
VERSION="3.8.2"

# Step 3: Detect System Architecture
case "$(uname -m)" in
    x86_64)
        ARCH="x86_64"
        ;;
    aarch64)
        ARCH="arm64"
        ;;
    *)
        echo "ERROR: Unsupported Architecture"
        exit 1
        ;;
esac

# Step 4: Create Temporary Directory
TEMP_DIR=$(mktemp -d)
trap 'rm -rf "$TEMP_DIR"' EXIT
cd "$TEMP_DIR"

# Step 5: Download Gobuster
echo "Downloading Gobuster..."
wget -q --show-progress \
"https://github.com/OJ/gobuster/releases/download/v${VERSION}/gobuster_Linux_${ARCH}.tar.gz"

# Step 6: Extract Gobuster
echo "Extracting Gobuster..."
tar -xzf "gobuster_Linux_${ARCH}.tar.gz"

# Step 7: Install Gobuster
echo "Installing Gobuster..."
sudo install -m 755 gobuster /usr/local/bin/gobuster

# Step 8: Verify Installation
/usr/local/bin/gobuster version

echo "==========================================="
echo " Gobuster Installation Successful!"
echo "==========================================="
```

**Purpose:**
- Download the correct Gobuster release for the system's architecture (x86_64 or arm64).
- Install it to `/usr/local/bin` so it's available system-wide.
- Verify the install by printing the version.

**Expected Output (end of script):**
```
Gobuster v3.8.2
===========================================
 Gobuster Installation Successful!
===========================================
```

**Topic Name:** Verify Installation
**Command**
```bash
gobuster version
```
**Purpose:** Confirm Gobuster is installed and runnable from anywhere (not just the temp folder).

---

## 3. Create Directory and File Wordlist

A wordlist contains possible directory and file names that Gobuster uses during enumeration.

**Command**
```bash
cat > ~/wordlist.txt <<EOF
admin
login
backup
uploads
images
css
js
config
config.php
index.html
index.php
robots.txt
test
dev
api
dashboard
user
assets
EOF
```
**Purpose:** Create a small, fixed wordlist of common directory/file names for the lab.

**Topic Name:** Verify Wordlist
**Command**
```bash
cat ~/wordlist.txt
```
**Purpose:** Confirm the wordlist was written correctly.

---

## 4. Create Subdomain Wordlist

A subdomain wordlist contains common DNS subdomain names used during DNS enumeration.

**Command**
```bash
cat > ~/subdomains.txt <<EOF
www
mail
ftp
api
dev
test
admin
blog
vpn
EOF
```
**Purpose:** Create a small, fixed wordlist of common subdomain names for DNS enumeration.

**Topic Name:** Verify Subdomain Wordlist
**Command**
```bash
cat ~/subdomains.txt
```
**Purpose:** Confirm the subdomain wordlist was written correctly.

---

## 5. Gobuster Commands and Practical Implementation

> Use your own AWS VM or an explicitly authorized website for the following practical exercises.

### 5.1 Directory Enumeration
**Purpose:** Discover directories available on a web server.

**Own AWS VM**
```bash
gobuster dir -u http://PUBLIC-IP -w ~/wordlist.txt
```
**Authorized Live Website**
```bash
gobuster dir -u https://YOUR-AUTHORIZED-DOMAIN -w ~/wordlist.txt
```
**Example Results (simulated):**
```
/admin
/login
/backup
/images
```

---

### 5.2 File Enumeration
**Purpose:** Discover files using specific file extensions.

**Own AWS VM**
```bash
gobuster dir -u http://PUBLIC-IP -w ~/wordlist.txt -x php,html,txt,zip
```
**Authorized Live Website**
```bash
gobuster dir -u https://YOUR-AUTHORIZED-DOMAIN -w ~/wordlist.txt -x php,html,txt
```
**Example Results (simulated):**
```
/config.php
/backup.zip
/index.html
/robots.txt
```

---

### 5.3 Display Specific Status Codes
**Purpose:** Display only responses matching the specified HTTP status codes.

**Own AWS VM**
```bash
gobuster dir -u http://PUBLIC-IP -w ~/wordlist.txt -s 200,301,403 -b ""
```
**Authorized Live Website**
```bash
gobuster dir -u https://YOUR-AUTHORIZED-DOMAIN -w ~/wordlist.txt -s 200,301,403 -b ""
```

| Status Code | Description |
|---|---|
| 200 | OK |
| 301 | Moved Permanently |
| 302 | Found |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

---

### 5.4 Ignore Specific Status Codes
**Purpose:** Exclude unwanted HTTP responses from the scan results.

**Own AWS VM**
```bash
gobuster dir -u http://PUBLIC-IP -w ~/wordlist.txt -b 404
```
**Authorized Live Website**
```bash
gobuster dir -u https://YOUR-AUTHORIZED-DOMAIN -w ~/wordlist.txt -b 404
```

---

### 5.5 Configure Threads
**Purpose:** Control the number of concurrent scanning threads.

**Own AWS VM**
```bash
gobuster dir -u http://PUBLIC-IP -w ~/wordlist.txt -t 50
```
**Authorized Live Website**
```bash
gobuster dir -u https://YOUR-AUTHORIZED-DOMAIN -w ~/wordlist.txt -t 5
```
> Use higher thread counts only in controlled lab environments — a live, authorized website should be scanned gently (low thread count) to avoid disruption.

---

### 5.6 Save Scan Output
**Purpose:** Save enumeration results to a text file for further analysis and reporting.

**Own AWS VM**
```bash
gobuster dir -u http://PUBLIC-IP -w ~/wordlist.txt -o ~/results.txt
```
**Authorized Live Website**
```bash
gobuster dir -u https://YOUR-AUTHORIZED-DOMAIN -w ~/wordlist.txt -o ~/website-results.txt
```

**Topic Name:** View Results
**Command**
```bash
cat ~/results.txt
```

---

### 5.7 DNS Subdomain Enumeration
**Purpose:** Discover DNS subdomains associated with an authorized domain.

**Command**
```bash
gobuster dns --domain YOUR-AUTHORIZED-DOMAIN -w ~/subdomains.txt
```
**Example Results (simulated):**
```
www.example.com
mail.example.com
api.example.com
dev.example.com
```

**Topic Name:** Save DNS Enumeration Results
**Command**
```bash
gobuster dns --domain YOUR-AUTHORIZED-DOMAIN -w ~/subdomains.txt -o ~/dns-results.txt
```

**Topic Name:** View Results
**Command**
```bash
cat ~/dns-results.txt
```

---

## Gobuster Command Reference

| Command / Flag | Purpose |
|---|---|
| `dir` | Directory and file enumeration |
| `dns` | DNS subdomain enumeration |
| `-u` | Target website URL |
| `-w` | Wordlist path |
| `-x` | File extensions |
| `-s` | Include specific status codes |
| `-b` | Exclude specific status codes |
| `-t` | Number of threads |
| `-o` | Save output to a file |
| `--domain` | Target DNS domain |
| `--help` | Display available options |
| `version` | Display installed version |

---

## Lab Isolation & Ethics Checklist

- [ ] Gobuster is run **only** against your own AWS VM or a domain you have explicit written permission to test.
- [ ] Thread counts are kept low (`-t 5` or similar) when testing anything outside your own lab VM.
- [ ] Scan output files are reviewed and cleaned up after the lab session.

---

### End of Lab Document
