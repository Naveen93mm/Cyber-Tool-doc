# <span style="color:#EA580C">Gobuster – Installation & Practical Implementation</span>

## <span style="color:#EA580C">1. Website Installation and Deployment</span>

<span style="color:#2563EB">The following script installs Apache and Git, downloads the website from GitHub, and deploys it to Apache. It also supports redeployment on an existing EC2 instance.</span>

**Warning:** Redeployment deletes existing files in `/var/www/html`. Use a dedicated lab instance.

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

### Verify Apache Status

```bash
sudo systemctl status httpd
```

### Access the Website

`http://YOUR-PUBLIC-IP`

## <span style="color:#EA580C">2. Gobuster Installation</span>

<span style="color:#2563EB">Gobuster is an open-source enumeration tool used to discover directories, files, DNS subdomains and virtual hosts.</span>

### Installation Script – Amazon Linux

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
    x86_64) ARCH="x86_64" ;;
    aarch64) ARCH="arm64" ;;
    *) echo "ERROR: Unsupported Architecture"; exit 1 ;;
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

### Verify Installation

```bash
gobuster version
```

## <span style="color:#EA580C">3. Create Directory and File Wordlist</span>

<span style="color:#2563EB">A wordlist contains possible directory and file names that Gobuster uses during enumeration.</span>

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
