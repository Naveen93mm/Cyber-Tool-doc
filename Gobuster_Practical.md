# Gobuster – Installation & Practical Implementation

## 1. Website Installation and Deployment

Copy each complete Bash block using the code block copy button. Wait for the shell prompt before pasting the next block. The setup blocks run in isolated Bash processes and can be repeated.

The following script installs Apache and Git, downloads the website from GitHub, and deploys it to Apache on Amazon Linux. It also supports redeployment.

**Warning:** Redeployment deletes existing files in `/var/www/html`. Use a dedicated lab instance.

```bash
bash <<'SETUP_SCRIPT'
set -euo pipefail
REPO_URL="https://github.com/Naveen93mm/snake.git"
WEB_DIR="/var/www/html"

# Step 1: Update system
sudo dnf makecache
# Step 2: Install packages
sudo dnf install -y httpd git
if ! command -v curl >/dev/null 2>&1; then
    sudo dnf install -y curl-minimal
fi
# Step 3: Start Apache
sudo systemctl enable --now httpd
# Step 4: Download website
TEMP_DIR=$(mktemp -d)
trap 'rm -rf "$TEMP_DIR"' EXIT
git clone "$REPO_URL" "$TEMP_DIR"
# Step 5: Validate website
if [ ! -f "$TEMP_DIR/index.html" ]; then
    echo "ERROR: index.html not found!"
    exit 1
fi
# Step 6: Remove existing website files
sudo mkdir -p "$WEB_DIR"
sudo find "$WEB_DIR" -mindepth 1 -delete
# Step 7: Deploy website
rm -rf "$TEMP_DIR/.git"
sudo cp -a "$TEMP_DIR/." "$WEB_DIR/"
# Step 8: Configure permissions
sudo chown -R apache:apache "$WEB_DIR"
sudo find "$WEB_DIR" -type d -exec chmod 755 {} \;
sudo find "$WEB_DIR" -type f -exec chmod 644 {} \;
if command -v restorecon >/dev/null 2>&1; then
    sudo restorecon -RF "$WEB_DIR"
fi
# Step 9: Restart Apache
sudo systemctl restart httpd
# Step 10: Verify website
curl -fsS http://localhost/ -o /dev/null
# Step 11: Get public IP
PUBLIC_IP=$(curl -fsS --max-time 10 https://checkip.amazonaws.com || true)
echo "Website Deployment Successful!"
echo "Apache Status: $(systemctl is-active httpd)"
if [ -n "$PUBLIC_IP" ]; then
    echo "Website URL: http://$PUBLIC_IP"
else
    echo "Public IP unavailable; check EC2 console."
fi
SETUP_SCRIPT
```

### Verify Apache Status

```bash
sudo systemctl status httpd --no-pager
```

### Access the Website

`http://YOUR-PUBLIC-IP`

Allow inbound TCP port 80 from your authorized lab client in the EC2 security group.

## 2. Gobuster Installation

Gobuster is an open-source enumeration tool used to discover directories, files, DNS subdomains and virtual hosts.

### Installation Script – Amazon Linux

```bash
bash <<'SETUP_SCRIPT'
set -euo pipefail
# Step 1: Install packages
sudo dnf install -y wget tar gzip
# Step 2: Configure version
VERSION="3.8.2"
# Step 3: Detect architecture
case "$(uname -m)" in
    x86_64) ARCH="x86_64" ;;
    aarch64) ARCH="arm64" ;;
    *) echo "ERROR: Unsupported Architecture"; exit 1 ;;
esac
# Step 4: Create temporary directory
TEMP_DIR=$(mktemp -d)
trap 'rm -rf "$TEMP_DIR"' EXIT
cd "$TEMP_DIR"
# Step 5: Download Gobuster
wget -q --show-progress \
"https://github.com/OJ/gobuster/releases/download/v${VERSION}/gobuster_Linux_${ARCH}.tar.gz"
# Step 6: Extract Gobuster
tar -xzf "gobuster_Linux_${ARCH}.tar.gz"
# Step 7: Install Gobuster
sudo install -m 755 gobuster /usr/local/bin/gobuster
# Step 8: Verify installation
/usr/local/bin/gobuster version
echo "Gobuster Installation Successful!"
SETUP_SCRIPT
```

### Verify Installation

```bash
gobuster version
```

## 3. Create Directory and File Wordlist

A wordlist contains possible directory and file names used during enumeration.

```bash
cat > ~/wordlist.txt <<EOF_WORDLIST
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
EOF_WORDLIST
```

### Verify Wordlist

```bash
cat ~/wordlist.txt
```

## 4. Create Subdomain Wordlist

A subdomain wordlist contains common DNS subdomain names used during DNS enumeration.

```bash
cat > ~/subdomains.txt <<EOF_WORDLIST
www
mail
ftp
api
dev
test
admin
blog
vpn
portal
staging
demo
support
app
dashboard
EOF_WORDLIST
```

### Verify Subdomain Wordlist

```bash
cat ~/subdomains.txt
```

## 5. Gobuster Commands and Practical Implementation

Use your own AWS VM or an explicitly authorized website. Local commands run directly on the EC2 instance hosting Apache. For a separate scanning VM, replace 127.0.0.1 with the lab server IP. Replace YOUR-AUTHORIZED-DOMAIN before running external examples. Example results are illustrative, not actual scan results.

### 5.1 Directory Enumeration

**Purpose:** Discover directories available on a web server.

Own AWS VM (run on the same EC2 instance):

```bash
gobuster dir -u http://127.0.0.1 -w ~/wordlist.txt
```

Authorized live website:

```bash
gobuster dir -u https://YOUR-AUTHORIZED-DOMAIN -w ~/wordlist.txt
```

Example results: `/admin`, `/login`, `/backup`, `/images`.

### 5.2 File Enumeration

**Purpose:** Discover files using specific file extensions.

Own AWS VM (run on the same EC2 instance):

```bash
gobuster dir -u http://127.0.0.1 -w ~/wordlist.txt -x php,html,txt,zip
```

Authorized live website:

```bash
gobuster dir -u https://YOUR-AUTHORIZED-DOMAIN -w ~/wordlist.txt -x php,html,txt
```

Example results: `/config.php`, `/backup.zip`, `/index.html`, `/robots.txt`.

### 5.3 Display Specific Status Codes

**Purpose:** Display responses matching specified HTTP status codes.

```bash
gobuster dir -u http://127.0.0.1 -w ~/wordlist.txt -s 200,301,403 -b ""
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

### 5.4 Ignore Specific Status Codes

**Purpose:** Exclude unwanted HTTP responses.

```bash
gobuster dir -u http://127.0.0.1 -w ~/wordlist.txt -b 404
gobuster dir -u https://YOUR-AUTHORIZED-DOMAIN -w ~/wordlist.txt -b 404
```

### 5.5 Configure Threads

**Purpose:** Control concurrent scanning threads.

```bash
gobuster dir -u http://127.0.0.1 -w ~/wordlist.txt -t 10
gobuster dir -u https://YOUR-AUTHORIZED-DOMAIN -w ~/wordlist.txt -t 5
```

Use modest thread counts in controlled lab environments.

### 5.6 Save Scan Output

**Purpose:** Save results for analysis and reporting.

```bash
gobuster dir -u http://127.0.0.1 -w ~/wordlist.txt -o ~/results.txt
gobuster dir -u https://YOUR-AUTHORIZED-DOMAIN -w ~/wordlist.txt -o ~/website-results.txt
cat ~/results.txt
cat ~/website-results.txt
```

### 5.7 DNS Subdomain Enumeration

**Purpose:** Discover DNS subdomains associated with an authorized domain.

Basic enumeration:

```bash
gobuster dns --domain YOUR-AUTHORIZED-DOMAIN -w ~/subdomains.txt
```

Example results:

```text
www.example.com
mail.example.com
api.example.com
dev.example.com
```

Configure threads:

```bash
gobuster dns --domain YOUR-AUTHORIZED-DOMAIN -w ~/subdomains.txt -t 5
```

Display discovered IP addresses:

```bash
gobuster dns --domain YOUR-AUTHORIZED-DOMAIN -w ~/subdomains.txt --show-ips
```

Save and view results:

```bash
gobuster dns --domain YOUR-AUTHORIZED-DOMAIN -w ~/subdomains.txt -o ~/dns-results.txt
cat ~/dns-results.txt
```

Display available options:

```bash
gobuster dns --help
gobuster dir --help
```

DNS enumeration requires a domain name with DNS records. An EC2 public IP alone is not sufficient.

## 6. Difference Between Directory and Subdomain Enumeration

| Feature | Directory Enumeration | Subdomain Enumeration |
|---|---|---|
| Mode | dir | dns |
| Target | Website URL | Domain name |
| Protocol | HTTP / HTTPS | DNS |
| Wordlist | wordlist.txt | subdomains.txt |
| Purpose | Discover directories and files | Discover DNS subdomains |
| Example | example.com/admin | admin.example.com |

## 7. Gobuster Command Reference

| Command / Flag | Purpose |
|---|---|
| `dir` | Directory and file enumeration |
| `dns` | DNS subdomain enumeration |
| `-u` | Target website URL |
| `-w` | Wordlist path |
| `-x` | File extensions |
| `-s` | Include specific HTTP status codes |
| `-b` | Exclude specific HTTP status codes |
| `-t` | Number of concurrent threads |
| `-o` | Save output to a file |
| `--domain` | Target DNS domain |
| `--show-ips` | Display resolved IP addresses |
| `--help` | Display available options |
| `version` | Display installed version |

## 8. Troubleshooting

The reported Amazon Linux 2023 error was caused by installing curl alongside the existing curl-minimal package. The revised setup preserves the existing curl executable and installs curl-minimal only if needed. Do not use --allowerasing for this lab.

If a previous pasted script left the terminal in a continuation prompt, press Ctrl+C and reconnect if necessary. Copy the entire setup block including the final SETUP_SCRIPT line.

Check the installed version and available options with gobuster version and gobuster dns --help. If the website uses a custom 404 response, inspect it before changing scan filters.

The setup scripts were checked for Bash syntax, but were not executed on EC2. GitHub availability, release asset names and version-specific flags are not live verified. Perform enumeration only against owned or explicitly authorized infrastructure.
