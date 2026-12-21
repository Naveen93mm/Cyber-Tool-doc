# UFW — Uncomplicated Firewall
### Practical Training Guide

> **Concept:** UFW = *"Which traffic should be allowed or denied?"* UFW is a host-based firewall — it controls which network traffic is allowed in or out of the machine it's running on.

---

## 1. UFW Installation

**Command**
```bash
sudo apt update
sudo apt install ufw -y
```
**Purpose:** Install UFW on the system.
**Expected Output:**
```
Setting up ufw (0.36.x) ...
```

---

**Topic Name:** Check Listening Ports (Before Enabling)
**Command**
```bash
sudo ss -tulpn
```
**Purpose:** See which ports are currently open/listening, so you know what to allow before turning the firewall on.
**Expected Output:**
```
Netid  State   Local Address:Port
tcp    LISTEN  0.0.0.0:22
tcp    LISTEN  0.0.0.0:80
```

---

**Topic Name:** Enable UFW
**Command**
```bash
sudo ufw enable
```
**Purpose:** Turn the firewall on.
**Expected Output:**
```
Firewall is active and enabled on system startup
```

---

**Topic Name:** Check Status
**Command**
```bash
sudo ufw status
```
**Purpose:** View a simple list of current rules.
**Expected Output:**
```
Status: active
```

---

**Topic Name:** Check Detailed Status
**Command**
```bash
sudo ufw status verbose
```
**Purpose:** View rules along with default policies and logging level.
**Expected Output:**
```
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
```

---

## 2. Allow SSH Before Enabling UFW

> **Important:** Always allow SSH *before* enabling UFW on a remote server — otherwise you will lock yourself out.

**Command**
```bash
sudo ufw allow 22/tcp
```
**Purpose:** Permit SSH connections so remote access stays open.
**Expected Output:**
```
Rules updated
Rules updated (v6)
```

---

**Topic Name:** Enable UFW
**Command**
```bash
sudo ufw enable
```
**Purpose:** Turn the firewall on now that SSH is already allowed.
**Expected Output:**
```
Firewall is active and enabled on system startup
```

---

**Topic Name:** Check Status
**Command**
```bash
sudo ufw status verbose
```
**Purpose:** Confirm SSH (port 22) shows as ALLOW.
**Expected Output:**
```
To                         Action      From
22/tcp                     ALLOW       Anywhere
```

---

## 3. Allow Web Traffic

**Topic Name:** Allow HTTP
**Command**
```bash
sudo ufw allow 80/tcp
```
**Purpose:** Permit standard web traffic (HTTP).
**Expected Output:**
```
Rules updated
```

---

**Topic Name:** Allow HTTPS
**Command**
```bash
sudo ufw allow 443/tcp
```
**Purpose:** Permit secure web traffic (HTTPS).
**Expected Output:**
```
Rules updated
```

---

**Topic Name:** Check Rules
**Command**
```bash
sudo ufw status numbered
```
**Purpose:** View all current rules with index numbers (needed later for deleting specific rules).
**Expected Output:**
```
[1] 22/tcp    ALLOW IN   Anywhere
[2] 80/tcp    ALLOW IN   Anywhere
[3] 443/tcp   ALLOW IN   Anywhere
```

---

## 4. Allow Custom Application Port

Example: an application running on port 5000.

**Command**
```bash
sudo ufw allow 5000/tcp
```
**Purpose:** Permit traffic to a custom application port.
**Expected Output:**
```
Rules updated
```

---

**Topic Name:** Check
**Command**
```bash
sudo ufw status
```
**Purpose:** Confirm port 5000 now shows as ALLOW.
**Expected Output:**
```
5000/tcp                   ALLOW       Anywhere
```

---

## 5. Deny a Port

Example: blocking Telnet (an insecure, legacy protocol).

**Command**
```bash
sudo ufw deny 23/tcp
```
**Purpose:** Explicitly block a known-insecure port.
**Expected Output:**
```
Rules updated
```

---

**Topic Name:** Check
**Command**
```bash
sudo ufw status numbered
```
**Purpose:** Confirm port 23 shows as DENY.
**Expected Output:**
```
[4] 23/tcp    DENY IN    Anywhere
```

---

## 6. Delete a Firewall Rule

**Topic Name:** Check Rules
**Command**
```bash
sudo ufw status numbered
```
**Purpose:** Find the rule number you want to remove.

---

**Topic Name:** Delete by Number
**Command**
```bash
sudo ufw delete 3
```
**Purpose:** Remove the rule at that index.
**Expected Output:**
```
Rule deleted
```

---

**Topic Name:** Delete Directly (by Rule Text)
**Command**
```bash
sudo ufw delete deny 23/tcp
```
**Purpose:** Remove a rule by specifying it exactly, instead of by number.
**Expected Output:**
```
Rule deleted
```

---

## 7. Allow Traffic from a Specific IP

**Command**
```bash
sudo ufw allow from 192.168.1.100
```
**Purpose:** Allow all traffic from one trusted IP address.
**Expected Output:**
```
Rules updated
```

---

**Topic Name:** Allow a Specific IP to SSH Only
**Command**
```bash
sudo ufw allow from 192.168.1.100 to any port 22 proto tcp
```
**Purpose:** Restrict SSH access to a single trusted IP, instead of allowing it from anywhere.
**Expected Output:**
```
Rules updated
```

---

## 8. Deny a Specific IP

**Command**
```bash
sudo ufw deny from 192.168.1.100
```
**Purpose:** Block all traffic from a specific IP address.
**Expected Output:**
```
Rules updated
```

---

## 9. Default Firewall Policy

**Topic Name:** Deny Incoming Traffic by Default
**Command**
```bash
sudo ufw default deny incoming
```
**Purpose:** Block all inbound traffic unless explicitly allowed — the safe default for a server.
**Expected Output:**
```
Default incoming policy changed to 'deny'
```

---

**Topic Name:** Allow Outgoing Traffic by Default
**Command**
```bash
sudo ufw default allow outgoing
```
**Purpose:** Let the server freely make outbound connections (updates, API calls, etc.).
**Expected Output:**
```
Default outgoing policy changed to 'allow'
```

---

**Topic Name:** Check
**Command**
```bash
sudo ufw status verbose
```
**Purpose:** Confirm the default policy line reads `deny (incoming), allow (outgoing)`.

---

## 10. UFW Practical Lab

**Objective:** Configure a basic Linux firewall from scratch.

**Topic Name:** Step 1 — Set Default Policy
**Command**
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```
**Purpose:** Start from a secure baseline — block everything in, allow everything out.

---

**Topic Name:** Step 2 — Allow SSH
**Command**
```bash
sudo ufw allow 22/tcp
```
**Purpose:** Keep remote management access open.

---

**Topic Name:** Step 3 — Allow HTTP
**Command**
```bash
sudo ufw allow 80/tcp
```
**Purpose:** Allow the web server's HTTP port.

---

**Topic Name:** Step 4 — Allow HTTPS
**Command**
```bash
sudo ufw allow 443/tcp
```
**Purpose:** Allow the web server's HTTPS port.

---

**Topic Name:** Step 5 — Deny Telnet
**Command**
```bash
sudo ufw deny 23/tcp
```
**Purpose:** Explicitly block the insecure Telnet port.

---

**Topic Name:** Step 6 — Enable UFW
**Command**
```bash
sudo ufw enable
```
**Purpose:** Apply all the rules configured above.

---

**Topic Name:** Step 7 — Verify
**Command**
```bash
sudo ufw status verbose
```
**Purpose:** Confirm the default policies and all rules are active.

---

**Topic Name:** Step 8 — View Rules
**Command**
```bash
sudo ufw status numbered
```
**Purpose:** See the final numbered rule set for review.
**Expected Output:**
```
[1] 22/tcp    ALLOW IN   Anywhere
[2] 80/tcp    ALLOW IN   Anywhere
[3] 443/tcp   ALLOW IN   Anywhere
[4] 23/tcp    DENY IN    Anywhere
```

---

## 11. Important UFW Commands (Quick Reference)

```bash
sudo ufw status
sudo ufw status verbose
sudo ufw status numbered
sudo ufw enable
sudo ufw disable
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 5000/tcp
sudo ufw deny 23/tcp
sudo ufw delete deny 23/tcp
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw reset
```

**Purpose:** `sudo ufw reset` disables UFW and removes every rule, returning the firewall to its original, un-configured state — useful to start a fresh lab run.

---

## 12. Final Student Exercise

Configure UFW so that:

```
SSH       → ALLOW
HTTP      → ALLOW
HTTPS     → ALLOW
Telnet    → DENY

Incoming  → DENY by default
Outgoing  → ALLOW by default
```

**Final Check**
```bash
sudo ufw status verbose
```

**Expected Concept:**
> UFW = Host-Based Firewall. UFW controls which network traffic is allowed or denied, directly on the machine it protects.

---

### End of Lab Document
