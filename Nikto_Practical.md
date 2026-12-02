# Nikto -- Installation & Practical Implementation

Nikto is an open-source web server security scanner used to identify potential vulnerabilities, outdated software and insecure configurations.

Environment: Ubuntu 24.04 LTS on AWS EC2. Use only your own lab or explicitly authorized websites. Copy each complete Bash block into the terminal. Run as the same user throughout.

## 1. Website Installation and Deployment

This script installs Apache and Git and deploys the training website. Repeated execution replaces the previous website. Use a dedicated lab VM: existing files in `/var/www/html` will be deleted after the repository is downloaded and validated.

``` bash
bash <<'SETUP_SCRIPT'
set -euo pipefail
sudo apt-get update
sudo apt-get install -y apache2 git curl
REPO_URL="https://github.com/Naveen93mm/cls.git"
WEB_DIR="/var/www/html"
TEMP_DIR=$(mktemp -d)
trap 'rm -rf "$TEMP_DIR"' EXIT
git clone --depth 1 "$REPO_URL" "$TEMP_DIR/site"
test -f "$TEMP_DIR/site/index.html" || { echo 'ERROR: index.html missing'; exit 1; }
rm -rf "$TEMP_DIR/site/.git"
sudo mkdir -p "$WEB_DIR"
sudo find "$WEB_DIR" -mindepth 1 -delete
sudo cp -a "$TEMP_DIR/site/." "$WEB_DIR/"
sudo chown -R root:root "$WEB_DIR"
sudo find "$WEB_DIR" -type d -exec chmod 755 {} \;
sudo find "$WEB_DIR" -type f -exec chmod 644 {} \;
sudo systemctl enable --now apache2
sudo apache2ctl configtest
sudo systemctl restart apache2
curl -fsS http://localhost/ -o /dev/null
PUBLIC_IP=$(curl -fsS --max-time 10 https://checkip.amazonaws.com || true)
echo 'Website Deployment Completed!'
echo "Local URL: http://localhost"
echo "Public IP: ${PUBLIC_IP:-Check EC2 console}"
SETUP_SCRIPT
```

### Verify Apache

``` bash
sudo systemctl status apache2 --no-pager
curl -I http://localhost
```

For access from another VM, allow TCP port 80 in the EC2 security group from the authorized lab client only. HTTPS and port 8080 require separate server configuration.

## 2. Nikto Installation -- Ubuntu

``` bash
bash <<'SETUP_SCRIPT'
set -euo pipefail
sudo apt-get update
sudo apt-get install -y nikto
command -v nikto
nikto -Version
echo 'Nikto Installation Completed!'
SETUP_SCRIPT
```

If the package is unavailable, enable the Ubuntu Universe repository and retry:

``` bash
sudo apt-get install -y software-properties-common
sudo add-apt-repository -y universe
sudo apt-get update
sudo apt-get install -y nikto
```

## 3. Nikto Lab Commands

The localhost examples assume Nikto and Apache run on the same VM. For a separate scanner VM, replace localhost with your lab server IP. For authorized live websites, replace the example domain with your approved target. Example findings are illustrative, not verified vulnerabilities.

### 3.1 Basic HTTP Scan

Purpose: Identify common web server security issues, missing headers, default files and possible directory listing.

Own AWS VM:

``` bash
nikto -h http://localhost
```

Authorized website:

``` bash
nikto -h https://www.besanttechnologies.com
```

### 3.2 HTTPS Scan

Purpose: Scan HTTPS-enabled servers and inspect available TLS-related findings. The server must already support HTTPS.

``` bash
nikto -h https://YOUR-LAB-HOST
```

Authorized website:

``` bash
nikto -h https://www.besanttechnologies.com
```

### 3.3 Scan Specific Port

Purpose: Scan a web service running on a specified port. Port 8080 must already be configured.

``` bash
nikto -h http://localhost:8080
```

Authorized website:

``` bash
nikto -h https://www.besanttechnologies.com:443
```

### 3.4 Save HTML Report

``` bash
nikto -h http://localhost -output ~/report.html -Format htm
```

Authorized website:

``` bash
nikto -h https://www.besanttechnologies.com -output ~/website-report.html -Format htm
```

Verify report:

``` bash
ls -lh ~/report.html
```

### 3.5 Save TXT Report

``` bash
nikto -h http://localhost -output ~/report.txt -Format txt
```

Authorized website:

``` bash
nikto -h https://www.besanttechnologies.com -output ~/website-report.txt -Format txt
```

View report:

``` bash
cat ~/report.txt
```

### 3.6 Limit Scan Time

Purpose: Limit the scan duration per host.

``` bash
nikto -h http://localhost -maxtime 10m
```

Authorized website:

``` bash
nikto -h https://www.besanttechnologies.com -maxtime 5m
```

### 3.7 Display Version

``` bash
nikto -Version
```

### 3.8 Display Help

``` bash
nikto -Help
```

### 3.9 Update Nikto Database

Update the Ubuntu-managed package using the package manager:

``` bash
sudo apt-get update
sudo apt-get install --only-upgrade -y nikto
```

Older Nikto versions may support `-update`, but it is not reliable across releases. Check `nikto -Help` before using it. Package updates depend on the Ubuntu repository version.

### 3.10 Scan Using Hostname

Purpose: Scan using a hostname instead of an IP address. The hostname must resolve to the lab server.

``` bash
nikto -h http://localhost
```

For a configured lab hostname:

``` bash
nikto -h http://server.local
```

Authorized website:

``` bash
nikto -h https://www.besanttechnologies.com
```

## 4. Command Reference

  Option          Purpose
  --------------- ----------------------------
  `-h`            Target host or URL
  `-p`            Target port
  `-ssl`          Force SSL/TLS
  `-output`       Save report
  `-Format htm`   HTML report
  `-Format txt`   Text report
  `-maxtime`      Maximum scan time per host
  `-Version`      Display version
  `-Help`         Display help

## 5. Troubleshooting

-   Package not found: enable Universe and retry installation.
-   Connection refused: check Apache status and the target port.
-   HTTPS error: verify that TLS is configured on the target.
-   Hostname error: check DNS or local hostname configuration.
-   Report missing: check the output path and write permissions.
-   Repeated deployment: the script clones into a fresh temporary directory, avoiding the Git non-empty directory error.
-   Findings require manual validation; a scanner result is not proof of exploitability.

The scripts are syntax-checked, not live-tested on Ubuntu EC2. Repository availability and installed Nikto options must be verified in the lab.
