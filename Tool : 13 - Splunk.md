# Splunk Centralized Log Monitoring Lab (SOC Lab)

**Architecture:** Slave (Universal Forwarder) → TCP 9997 → Master (Splunk Enterprise, Web UI :8000)

> For authorized, isolated training environments only.

> **Warning:** Both scripts are re-runnable. If Splunk is already installed, it is **removed completely** (indexed data, dashboards, alerts, users) and installed fresh.

## 1. Create the cloud VMs (AWS EC2)

| Setting | Splunk-Master | Splunk-Slave |
|---|---|---|
| AMI | Amazon Linux 2023 (x86_64) | Amazon Linux 2023 (x86_64) |
| Instance type | t3.large (2 vCPU, 8 GB RAM) | t3.large (2 vCPU, 8 GB RAM) |
| Root storage | 50 GB gp3 | 20 GB gp3 |
| Network | Same VPC and subnet | Same VPC and subnet |
| Public IP | Enabled | Enabled |

Steps: **EC2 → Launch instance** → name it → choose the AMI and instance type → select a key pair → set the security group → set storage → **Launch**.

These instances cost money while running. Stop or terminate them after the lab.

### Security groups

Create `splunk-slave-sg` first, then `splunk-master-sg`.

| Group | Port | Source | Purpose |
|---|---|---|---|
| splunk-slave-sg | 22 | Your IP | SSH |
| splunk-master-sg | 22 | Your IP | SSH |
| splunk-master-sg | 8000 | Your IP | Splunk Web |
| splunk-master-sg | 9997 | splunk-slave-sg | Log receiving |

Never open 9997 to `0.0.0.0/0`.

## 2. Master setup

Paste this whole block on the **Master**:

```bash
cat > master.sh <<'EOF'
#!/bin/bash
set -euo pipefail
[ "$(id -u)" -eq 0 ] || { echo "Run with: sudo bash master.sh"; exit 1; }

HOME_DIR=/opt/splunk
PASS='ChangeMe@123'
URL="https://download.splunk.com/products/splunk/releases/10.9.0.3/linux/splunk-10.9.0.3-ea9017c935fa.x86_64.rpm"
RPM=/root/splunk.rpm

dnf install -y wget

# Remove any old installation
if rpm -q splunk >/dev/null 2>&1 || [ -d "$HOME_DIR" ]; then
    echo "Old Splunk found. Removing..."
    systemctl stop Splunkd 2>/dev/null || true
    [ -x "$HOME_DIR/bin/splunk" ] && runuser -u splunk -- "$HOME_DIR/bin/splunk" stop || true
    [ -x "$HOME_DIR/bin/splunk" ] && "$HOME_DIR/bin/splunk" disable boot-start || true
    pkill -u splunk 2>/dev/null || true
    rpm -q splunk >/dev/null 2>&1 && rpm -e splunk
    rm -rf "$HOME_DIR"
fi

# Download (reuse the file only if it is complete)
if ! rpm -K --nosignature "$RPM" >/dev/null 2>&1; then
    rm -f "$RPM"
    wget -O "$RPM" "$URL"
fi

rpm -i "$RPM"
id splunk >/dev/null 2>&1 || useradd -m splunk

# Enable receiving on 9997
cat > "$HOME_DIR/etc/system/local/inputs.conf" <<CONF
[splunktcp://9997]
disabled = 0
CONF
chown -R splunk:splunk "$HOME_DIR"

# First start sets the admin password, then hand over to systemd
runuser -u splunk -- "$HOME_DIR/bin/splunk" start --accept-license --answer-yes --no-prompt --seed-passwd "$PASS"
runuser -u splunk -- "$HOME_DIR/bin/splunk" stop
"$HOME_DIR/bin/splunk" enable boot-start -user splunk -systemd-managed 1 --accept-license --answer-yes --no-prompt
systemctl daemon-reload
systemctl start Splunkd

echo "DONE. Master private IP: $(hostname -I | awk '{print $1}')"
echo "Web: https or http://<MASTER_PUBLIC_IP>:8000  (admin / $PASS)"
EOF
sudo bash master.sh
```

Open `http://MASTER_PUBLIC_IP:8000` (HTTP is the default) and log in with `admin` / `ChangeMe@123`.

## 3. Slave setup

Paste this whole block on the **Slave**:

```bash
cat > slave.sh <<'EOF'
#!/bin/bash
set -euo pipefail
[ "$(id -u)" -eq 0 ] || { echo "Run with: sudo bash slave.sh MASTER_PRIVATE_IP"; exit 1; }
MASTER_IP="${1:?Usage: sudo bash slave.sh MASTER_PRIVATE_IP}"

HOME_DIR=/opt/splunkforwarder
PASS='ChangeMe@123'
URL="https://download.splunk.com/products/universalforwarder/releases/10.9.0.3/linux/splunkforwarder-10.9.0.3-ea9017c935fa.x86_64.rpm"
RPM=/root/splunkforwarder.rpm

# rsyslog creates /var/log/secure and /var/log/messages on AL2023
dnf install -y wget rsyslog
systemctl enable --now rsyslog

# Remove any old installation
if rpm -q splunkforwarder >/dev/null 2>&1 || [ -d "$HOME_DIR" ]; then
    echo "Old forwarder found. Removing..."
    systemctl stop SplunkForwarder 2>/dev/null || true
    [ -x "$HOME_DIR/bin/splunk" ] && runuser -u splunkfwd -- "$HOME_DIR/bin/splunk" stop || true
    [ -x "$HOME_DIR/bin/splunk" ] && "$HOME_DIR/bin/splunk" disable boot-start || true
    pkill -u splunkfwd 2>/dev/null || true
    rpm -q splunkforwarder >/dev/null 2>&1 && rpm -e splunkforwarder
    rm -rf "$HOME_DIR"
fi

if ! rpm -K --nosignature "$RPM" >/dev/null 2>&1; then
    rm -f "$RPM"
    wget -O "$RPM" "$URL"
fi

rpm -i "$RPM"
id splunkfwd >/dev/null 2>&1 || useradd -m splunkfwd

# Where to send
cat > "$HOME_DIR/etc/system/local/outputs.conf" <<CONF
[tcpout]
defaultGroup = master

[tcpout:master]
server = $MASTER_IP:9997
CONF

# What to monitor
cat > "$HOME_DIR/etc/system/local/inputs.conf" <<CONF
[monitor:///var/log]
disabled = 0

[monitor:///var/log/secure]
sourcetype = linux_secure
disabled = 0
CONF
chown -R splunkfwd:splunkfwd "$HOME_DIR"

runuser -u splunkfwd -- "$HOME_DIR/bin/splunk" start --accept-license --answer-yes --no-prompt --seed-passwd "$PASS"
runuser -u splunkfwd -- "$HOME_DIR/bin/splunk" stop
"$HOME_DIR/bin/splunk" enable boot-start -user splunkfwd -systemd-managed 1 --accept-license --answer-yes --no-prompt

# Let the non-root forwarder read protected log files
mkdir -p /etc/systemd/system/SplunkForwarder.service.d
cat > /etc/systemd/system/SplunkForwarder.service.d/read-logs.conf <<CONF
[Service]
AmbientCapabilities=CAP_DAC_READ_SEARCH
CONF
systemctl daemon-reload
systemctl start SplunkForwarder

runuser -u splunkfwd -- "$HOME_DIR/bin/splunk" list forward-server -auth "admin:$PASS"
echo "DONE."
EOF
sudo bash slave.sh 10.0.1.10   # replace with the Master's private IP
```

## 4. Verify

On the **Slave**, create a test event:

```bash
sudo logger -p authpriv.info "Failed password for invalid user test from 10.0.0.5 port 22 ssh2"
```

In Splunk Web on the **Master** (Search & Reporting):

```spl
index=main sourcetype=linux_secure "Failed password"
```

If the forwarder shows as inactive, check the Master's private IP and the 9997 security group rule, then run `list forward-server` again after a minute.

## 5. Search practice

```spl
index=*
index=main "Failed password" | stats count
index=main "Failed password" | timechart count
index=main "Failed password"
| rex "for (invalid user )?(?<user>\S+) from (?<src_ip>\S+)"
| stats count by src_ip, user
| sort -count
```

## 6. Dashboards and alerts

- **Dashboard:** run a search → **Save As → Dashboard Panel** → New Dashboard `SOC Overview`. Add more panels using Existing Dashboard.
- **Report:** run a search → **Save As → Report**.
- **Alert:** run a search → **Save As → Alert** → set a schedule and a trigger condition.
- **Connected forwarders:** **Settings → Forwarder Management**.

## 7. Checklist

- [ ] Port 9997 is open only to the Slave's security group.
- [ ] Ports 22 and 8000 are open only to your IP.
- [ ] `ChangeMe@123` is changed if the lab stays running.
- [ ] Instances are stopped or terminated after class.
