# Fail2Ban — Brute-Force Protection Lab
### Two-VM Practical Training Guide (Ubuntu Server 24.04 LTS)

> **Concept:** Fail2Ban = *"Which IP should be temporarily blocked after repeated failed attempts?"* Fail2Ban watches log files for repeated failed logins and automatically, temporarily bans the offending IP using the firewall.

> **Scope & Authorization Notice:** This lab is for **authorized, isolated training environments only**. Only attempt logins against your own lab Target VM.

---

## Lab Topology

| VM | Role | OS | Installs |
|---|---|---|---|
| Machine 1 | Attacker VM | Ubuntu Server 24.04 LTS | `openssh-client` only |
| Machine 2 | Target / Server VM | Ubuntu Server 24.04 LTS | `openssh-server`, `fail2ban`, `ufw` |

```
AWS
│
├── Machine 1
│   └── Ubuntu Server 24.04 LTS
│       └── SSH Client
│
└── Machine 2
    └── Ubuntu Server 24.04 LTS
        ├── SSH Server
        ├── Fail2Ban
        └── UFW
```

---

# Part A — Fail2Ban Reference (Core Commands)

## 1. Fail2Ban Installation

**Command**
```bash
sudo apt update
sudo apt install fail2ban -y
```
**Purpose:** Install Fail2Ban.
**Expected Output:**
```
Setting up fail2ban (1.0.x) ...
```

---

**Topic Name:** Check Status
**Command**
```bash
sudo systemctl status fail2ban
```
**Purpose:** Confirm the Fail2Ban service state.

---

**Topic Name:** Enable and Start
**Command**
```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```
**Purpose:** Make Fail2Ban start automatically on boot, and start it now.

---

## 2. Check Fail2Ban

**Command**
```bash
sudo fail2ban-client status
```
**Purpose:** List all active jails (protected services).
**Expected Output:**
```
Status
|- Number of jail:      1
`- Jail list:   sshd
```

---

**Topic Name:** Check SSH Jail
**Command**
```bash
sudo fail2ban-client status sshd
```
**Purpose:** View details of the SSH-specific jail.

---

## 3. Configure SSH Protection

**Command**
```bash
sudo nano /etc/fail2ban/jail.local
```
**Content to add:**
```ini
[sshd]
enabled = true
port = ssh
logpath = %(sshd_log)s
maxretry = 3
findtime = 10m
bantime = 10m
```
**Purpose:** Define the SSH jail — ban an IP after `maxretry` (3) failed attempts within `findtime` (10 minutes), for a `bantime` of 10 minutes.

**Topic Name:** Apply the Configuration
**Command**
```bash
sudo systemctl restart fail2ban
```
**Purpose:** Reload Fail2Ban with the new jail configuration.

---

## 4. Check SSH Jail

**Command**
```bash
sudo fail2ban-client status sshd
```
**Purpose:** Confirm the jail is active and currently has no failures or bans.
**Expected Output:**
```
Status for the jail: sshd

|- Filter
|  |- Currently failed: 0
|  |- Total failed:     0
|
`- Actions
   |- Currently banned: 0
   |- Total banned:     0
```

---

## 5. Test Failed Login Detection

**Command (from another lab machine)**
```bash
ssh testuser@SERVER-IP
```
**Purpose:** Attempt an SSH login with an incorrect password several times. After `maxretry` (3) failures, Fail2Ban should temporarily ban the source IP.

---

## 6. Check Banned IPs

**Command**
```bash
sudo fail2ban-client status sshd
```
**Purpose:** View ban counts.

**Topic Name:** List Currently Banned IPs
**Command**
```bash
sudo fail2ban-client get sshd banip
```
**Purpose:** Show the exact list of IPs currently banned in the sshd jail.

---

## 7. Manually Ban an IP

**Command**
```bash
sudo fail2ban-client set sshd banip 192.168.1.100
```
**Purpose:** Manually ban a specific IP without waiting for failed attempts (for testing).

**Topic Name:** Check
**Command**
```bash
sudo fail2ban-client status sshd
```
**Purpose:** Confirm the IP now appears in the banned list.

---

## 8. Unban an IP

**Command**
```bash
sudo fail2ban-client set sshd unbanip 192.168.1.100
```
**Purpose:** Remove a ban so that IP can connect again.

**Topic Name:** Check Again
**Command**
```bash
sudo fail2ban-client status sshd
```
**Purpose:** Confirm the IP no longer appears in the banned list.

---

## 9. Important Fail2Ban Commands (Quick Reference)

```bash
sudo systemctl start fail2ban
sudo systemctl stop fail2ban
sudo systemctl restart fail2ban
sudo systemctl status fail2ban
sudo fail2ban-client status
sudo fail2ban-client status sshd
sudo fail2ban-client get sshd banip
sudo fail2ban-client set sshd banip 192.168.1.100
sudo fail2ban-client set sshd unbanip 192.168.1.100
```

---

## 10. Final Student Exercise

Configure Fail2Ban so that:
```
Service       → SSH
Max Retry     → 3 attempts
Find Time     → 10 minutes
Ban Time      → 10 minutes
```

**Final Check**
```bash
sudo fail2ban-client status sshd
```

---

# Part B — Full Two-VM Lab Procedure

## Step 1 — Update Both Machines

**Command (on Machine 1 AND Machine 2)**
```bash
sudo apt update
sudo apt upgrade -y
```
**Purpose:** Make sure both VMs start from an up-to-date base.

---

## Step 2 — Machine 1: Attacker VM

**Command**
```bash
sudo apt install openssh-client -y
```
**Purpose:** Install the SSH client needed to connect to the target.

**Topic Name:** Verify
**Command**
```bash
ssh -V
```
**Purpose:** Confirm the SSH client is installed. Machine 1 is now ready.

---

## Step 3 — Machine 2: Target Server

**Command**
```bash
sudo apt install openssh-server -y
```
**Purpose:** Install the SSH server so Machine 1 can connect to it.

**Topic Name:** Verify SSH Server
**Command**
```bash
sudo systemctl status ssh
```
**Purpose:** Confirm the SSH service is running.

**Topic Name:** Install Fail2Ban
**Command**
```bash
sudo apt install fail2ban -y
```

**Topic Name:** Install UFW
**Command**
```bash
sudo apt install ufw -y
```
**Purpose:** Install the firewall that Fail2Ban will use to apply bans.

---

## Step 4 — Find the Target Server IP

**Command (on Machine 2)**
```bash
hostname -I
```
**Purpose:** Get Machine 2's private IP (e.g. `10.0.1.20`) — Machine 1 will use this to connect.

---

## Step 5 — Configure UFW (Target Machine Only)

**Command**
```bash
sudo ufw allow ssh
sudo ufw enable
sudo ufw status
```
**Purpose:** Allow SSH through the firewall before enabling it, then confirm it's active.

---

## Step 6 — Start Fail2Ban (Target Machine)

**Command**
```bash
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
sudo systemctl status fail2ban
```
**Purpose:** Enable Fail2Ban to start on boot, start it now, and confirm it's running.

---

## Step 7 — Configure Fail2Ban

**Command**
```bash
sudo nano /etc/fail2ban/jail.local
```
**Content to add:**
```ini
[sshd]
enabled = true
port = ssh
maxretry = 3
findtime = 10m
bantime = 10m
```
Save the file, then restart:
```bash
sudo systemctl restart fail2ban
```

---

## Step 8 — Check the SSH Jail

**Command**
```bash
sudo fail2ban-client status
sudo fail2ban-client status sshd
```
**Purpose:** Confirm the jail is active before simulating an attack. You should see: Currently failed, Total failed, Currently banned, Total banned, Banned IP list.

---

## Step 9 — Simulate the SSH Attack

**Command (from Machine 1 → Machine 2)**
```bash
ssh wronguser@TARGET_PRIVATE_IP
```
Example:
```bash
ssh wronguser@10.0.1.20
```
**Purpose:** Generate multiple failed login attempts (wrong password, repeated) in the authorized lab environment to trigger Fail2Ban's detection.

---

## Step 10 — Check Target Server Logs

**Command (on Machine 2)**
```bash
sudo tail -f /var/log/auth.log
```
**Purpose:** Watch the authentication log live as failed attempts come in.

---

## Step 11 — Check Whether Fail2Ban Banned the IP

**Command (on Machine 2)**
```bash
sudo fail2ban-client status sshd
```
**Purpose:** Confirm the attacker's IP got banned.
**Expected Output (relevant lines):**
```
Currently banned: 1
Banned IP list: <Machine-1-IP>
```

---

## Step 12 — Unban the IP

**Command**
```bash
sudo fail2ban-client set sshd unbanip ATTACKER_PRIVATE_IP
```
Example:
```bash
sudo fail2ban-client set sshd unbanip 10.0.1.10
```
**Purpose:** Restore Machine 1's access after the demonstration is complete.

---

## Lab Isolation & Ethics Checklist

- [ ] Both VMs are in a private subnet with no public internet exposure.
- [ ] Only the lab's own Attacker VM is used to generate failed logins.
- [ ] The attacker IP is unbanned at the end of the session so the lab can be reused.

---

### End of Lab Document
