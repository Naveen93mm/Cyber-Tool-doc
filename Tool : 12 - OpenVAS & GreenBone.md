# OpenVAS & Greenbone | Day 2 report review and remediation
### Amazon Linux 2023 practical training guide • 3 EC2 instances • 60 minutes

> **What is live?** Students deploy two Apache websites, connect over private IPs, change one web server setting and verify the result from a third machine.
>
> **What is simulated?** The instructor supplies two example findings. VM1 is a review workstation. This lab does not install Greenbone, run OpenVAS or generate a Greenbone report. The checks below verify a specific classroom requirement on two sites you create. Use only disposable lab instances and fictional data.

**Opening question** — Both sites return HTTP 200. Does that mean both meet our configuration requirement?

**Classroom requirement** — Each demo site should return the HTTP response header `X-Content-Type-Options: nosniff`. It tells browsers to respect declared content types for scripts and styles. A missing header alone does not prove a site is exploitable. This exercise has no assigned CVE or CVSS score.

| Machine | EC2 Name tag | Purpose | Type | Storage |
|---|---|---|---|---|
| VM1 | Lab-Review | Review sample findings and verify both sites | t3.micro | 10 GiB gp3 |
| VM2 | Lab-Student | Student portal to update | t3.micro | 10 GiB gp3 |
| VM3 | Lab-Staff | Staff portal for comparison | t3.micro | 10 GiB gp3 |

These sizes are for this lightweight exercise only. The Greenbone container guide lists Ubuntu 24.04 among its example platforms and recommends 8 GB RAM and 60 GB available storage. The small review VM is not sized for that software.

## 1. Before class | Instructor preparation

Allow setup time before the one-hour session. Use a sandbox account with permission to launch EC2 instances, create or pass an EC2 role, manage security groups and start Session Manager sessions. Keep all resources in one region, for example Asia Pacific (Mumbai). EC2, public IPv4 addresses, storage and data transfer may incur charges. Use one shared instructor demo if student accounts have limited permissions.

### 1.1 Create the browser terminal role once

1. In the AWS console, open **IAM → Roles → Create role**.
2. Choose **AWS service → EC2**. Choose the EC2 use case, then **Next**.
3. Find and select **AmazonSSMManagedInstanceCore**. Choose **Next**.
4. Name the role **Lab-EC2-SSM** and choose **Create role**.

This role lets the instance communicate with Systems Manager. The person opening the terminal also needs Session Manager permissions. Do not give students administrator credentials.

### 1.2 Create two security groups

Open **EC2 → Network & Security → Security Groups → Create security group**. Choose the same default VPC for both groups. Enter a short description for each. Create the review group first.

| Group name | Inbound rule | Source | Attach to |
|---|---|---|---|
| Lab-Review-SG | No inbound rules | None | VM1 |
| Lab-Web-SG | HTTP, TCP 80 | Custom → select the group ID of Lab-Review-SG | VM2 and VM3 |

Keep the default outbound rules for this short lab. Use the review **security group ID** as the source, not a public IP range. Do not add SSH or public HTTP access. Remove any extra groups that would allow unintended access.

### 1.3 Launch each machine separately

Open **EC2 → Instances → Launch instances**. Repeat three times using the names and group assignments above.

| Console field | Select |
|---|---|
| Name and tags | Lab-Review, Lab-Student or Lab-Staff |
| Application and OS Images | Quick Start → Amazon Linux → Amazon Linux 2023 AMI, standard x86_64 |
| Instance type | t3.micro, or an available similar x86_64 instance |
| Key pair | Proceed without a key pair for this Session Manager lab |
| Network settings → Edit | Same default VPC and same default public subnet for all three |
| Auto-assign public IP | Enable for outbound package downloads and Systems Manager connectivity in this design |
| Firewall | Select existing security group → only the matching group above |
| Configure storage | 10 GiB gp3, encrypted, delete on termination enabled |
| Advanced details → IAM instance profile | Lab-EC2-SSM |
| Number of instances | 1 per launch |

Choose **Launch instance**. This design assumes a subnet with an internet gateway route and working DNS. The public addresses provide outbound connectivity. The security groups restrict inbound traffic. If your training account has no default VPC, use an instructor-provided subnet with equivalent connectivity.

### 1.4 Open three browser terminals

1. Wait for the instances to pass their status checks.
2. Select one instance → **Connect → Session Manager → Connect**. Repeat in separate tabs.
3. In **EC2 → Instances → select instance → Details**, copy the **Private IPv4 address** of VM2 and VM3. Label each terminal carefully.
4. On each machine run the following commands.

```bash
cd /tmp
cat /etc/os-release | head -n 3
hostname -I
curl --version | head -n 1
```

**Expected output** — Amazon Linux 2023, a private address matching the EC2 console and a curl version. If Session Manager is unavailable, see section 7 before class.

---

## 2. Deploy the websites | Minutes 0–15

**Purpose** — Build two identifiable sites. The staff portal will already meet the classroom requirement. Both sites use the same software to make the comparison easy.

### VM2 only

```bash
export SITE=Student
```

### VM3 only

```bash
export SITE=Staff
```

### Run this same block on VM2 and VM3 in the tabs where you set SITE

```bash
(
set -eu
case "${SITE:-}" in
  Student|Staff) ;;
  *) echo "Set SITE in this terminal first."; exit 1 ;;
esac
echo "[1] Installing Apache for the $SITE portal"
sudo dnf install -y httpd
echo "[2] Creating the website"
sudo tee /var/www/html/index.html >/dev/null <<HTML
<!doctype html>
<html lang="en"><meta charset="utf-8"><title>$SITE Portal</title>
<body style="font:24px sans-serif;margin:8%;color:#182438">
<h1 style="color:#e95200">$SITE Portal</h1>
<p>Amazon Linux 2023 classroom website</p>
</body></html>
HTML
if [ "$SITE" = Staff ]; then
  echo 'Header always set X-Content-Type-Options "nosniff"' |
    sudo tee /etc/httpd/conf.d/classroom-header.conf >/dev/null
fi
echo "[3] Checking the Apache configuration"
sudo apachectl configtest
sudo systemctl enable --now httpd
sudo systemctl reload httpd
sudo systemctl is-active httpd
curl -fsS http://127.0.0.1/ | grep '<h1'
)
```

**Expected output** — Apache reports `Syntax OK` and `active`. The HTML heading identifies the Student Portal on VM2 and the Staff Portal on VM3. Stop if the headings do not match. Repeating this setup does not undo a completed fix.

## 3. Connect from VM1 | Minutes 15–25

On **Lab-Review**, replace both example addresses below with the actual private IPs from the console. Keep this browser tab open.

```bash
export STUDENT_IP=10.0.1.21
export STAFF_IP=10.0.1.22
```

Create a repeatable check for the two classroom homepages. The script requests only the two specified pages and shows their titles, HTTP status and the one header under review.

```bash
cd /tmp
cat > review-portals.sh <<'SCRIPT'
#!/usr/bin/env bash
set -eu
: "${STUDENT_IP:?Set STUDENT_IP}" "${STAFF_IP:?Set STAFF_IP}"
[ "$STUDENT_IP" != "$STAFF_IP" ] || { echo "Use two different addresses"; exit 1; }
work=$(mktemp -d)
trap 'rm -rf "$work"' EXIT
review_site() {
  label=$1
  address=$2
  printf '\n%s portal\n' "$label"
  if ! code=$(curl -sS --connect-timeout 4 --max-time 8 -D "$work/headers" \
      -o "$work/page" -w '%{http_code}' "http://$address/"); then
    echo "UNVERIFIED - connection failed"
    return
  fi
  echo "HTTP $code"
  if [ "$code" != 200 ] || ! grep -Fq "<title>$label Portal</title>" "$work/page"; then
    echo "UNVERIFIED - check the site identity or HTTP response"
    return
  fi
  echo "Title verified: $label Portal"
  if tr -d '\r' < "$work/headers" | grep -Eiq '^X-Content-Type-Options:[[:space:]]*nosniff[[:space:]]*$'; then
    echo "PASS - nosniff present"
  else
    echo "REVIEW - expected nosniff header not observed"
  fi
}
review_site Student "$STUDENT_IP"
review_site Staff "$STAFF_IP"
SCRIPT
bash /tmp/review-portals.sh | tee /tmp/before.txt
```

**Expected output on fresh instances**

```text
Student portal
HTTP 200
Title verified: Student Portal
REVIEW - expected nosniff header not observed

Staff portal
HTTP 200
Title verified: Staff Portal
PASS - nosniff present
```

A timeout is an unverified result. Never treat it as evidence that a header is missing. If both sites already pass, keep the existing protection and discuss the sample findings instead.

## 4. Review two example findings | Minutes 25–35

These fictional training records are deliberately incomplete. They are not Greenbone output. Assume they were written before the latest website deployment.

| Record | Asset | Earlier observation | Suggested action |
|---|---|---|---|
| LAB-01 | Student portal | Expected header absent | Verify the current response and correct the setting if needed |
| LAB-02 | Staff portal | Expected header absent | Compare the current response with the earlier observation |

Ask students to identify the asset, evidence, owner, proposed change and verification result for each record. For an existing Greenbone report, compare these with the host, result name, detection evidence, severity, Quality of Detection and solution fields available in that report.

**Instructor answer** — Under the expected baseline, LAB-01 is confirmed. LAB-02 is not reproducible now. The earlier report may be stale. A current pass does not prove the earlier observation was a false positive. Check the timestamps and change history. Do not change VM3.

## 5. Correct the setting | Minutes 35–45

Run only on **VM2** if the Student portal showed REVIEW. This adds a dedicated Apache configuration file, checks syntax and reloads the service only if validation succeeds.

```bash
(
set -eu
echo 'Header always set X-Content-Type-Options "nosniff"' |
  sudo tee /etc/httpd/conf.d/classroom-header.conf
sudo apachectl configtest
sudo systemctl reload httpd
curl -fsSI http://127.0.0.1/ | grep -i '^X-Content-Type-Options:'
)
```

**Expected output**

```text
Syntax OK
X-Content-Type-Options: nosniff
```

## 6. Verify and document | Minutes 45–55

Return to the original **VM1** tab. If the session expired, export the two addresses again.

```bash
bash /tmp/review-portals.sh | tee /tmp/after.txt
diff -u /tmp/before.txt /tmp/after.txt
```

**Expected result** — Both pages return HTTP 200 and PASS. Only the Student portal changes from REVIEW to PASS. A diff exit status of 1 means the files differ.

**Student submission** — Capture the before and after results and complete this table. Hide AWS account details, IP addresses and session URLs from shared screenshots.

| Record | Before | Action and owner | After | Decision |
|---|---|---|---|---|
| LAB-01 | | | | |
| LAB-02 | | | | |

**Closing question** — Does a PASS mean the whole server is secure? No. It confirms one requirement on one response at a specific time.

## 7. Troubleshooting

| Symptom | Check |
|---|---|
| Session Manager unavailable | Confirm the instance profile, student session permissions, SSM Agent status, DNS and outbound HTTPS connectivity. Allow a few minutes after attaching the role. |
| Package download fails | Confirm the subnet route to an internet gateway, public IPv4 address and outbound access. |
| Local website fails | On the affected web VM, run `sudo systemctl status httpd --no-pager` and `sudo apachectl configtest`. |
| Local page works but VM1 times out | Check the two private IPs, VPC and Lab-Web-SG source. Confirm Lab-Review-SG is attached to VM1. Keep HTTP restricted to that group. |
| Wrong site identity | Compare the EC2 Name tags with the private addresses and verify the page title on each web VM. |
| Apache rejects Header | Check `sudo httpd -M 2>&1 | grep headers_module` on a clean installation before adding the directive. If the new file broke validation, move only that lab file outside conf.d, recheck syntax and investigate the module. |
| VM1 reports an unset variable | Repeat the two export commands in the current VM1 terminal. |

## 8. Cleanup | Minutes 55–60

1. Save the student evidence before terminating the machines.
2. In **EC2 → Instances**, select only Lab-Review, Lab-Student and Lab-Staff. Verify the instance IDs and choose **Instance state → Terminate (delete) instance**.
3. After termination, check **EC2 → Volumes** for any retained lab volumes. Confirm ownership before deleting them.
4. Delete Lab-Web-SG first, then Lab-Review-SG. Remove Lab-EC2-SSM only if it was created for this class and no other instance uses it.
5. Check the selected region for remaining billable resources. For a shared class, the instructor performs cleanup once.

## References

- [EC2 launch settings](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-launch-parameters.html)
- [Connect to EC2 through Session Manager](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-with-systems-manager-session-manager.html)
- [Session Manager instance permissions](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started-instance-profile.html)
- [Amazon Linux 2023 web server tutorial](https://docs.aws.amazon.com/linux/al2023/ug/ec2-lamp-amazon-linux-2023.html)
- [Apache response headers](https://httpd.apache.org/docs/2.4/mod/mod_headers.html)
- [MDN explanation of nosniff](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Content-Type-Options)
