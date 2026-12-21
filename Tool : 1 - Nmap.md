# Nmap — Installation & Basic Scanning Commands
### Amazon Linux 2023 Practical Training Guide

> **Scope & Authorization Notice:** This lab is for **authorized, isolated training environments only**. Only scan your own lab VMs, or a website you have explicit written permission to test.

---

## 1. Nmap Installation

**Command**
```bash
sudo dnf update -y
sudo dnf install nmap -y
```
**Purpose:** Update the system and install Nmap.
**Expected Output:**
```
Installed:
  nmap-7.xx-x.amzn2023.x86_64
Complete!
```

---

**Topic Name:** Check Version
**Command**
```bash
nmap --version
```
**Purpose:** Confirm Nmap is installed and check its version.
**Expected Output:**
```
Nmap version 7.xx ( https://nmap.org )
```

---

## 2. Basic Scan

**Command**
```bash
nmap www.besanttechnologies.com
```
**Purpose:** Run a default scan — checks the most common 1,000 ports and reports which are open.
**Expected Output (simulated):**
```
PORT    STATE SERVICE
80/tcp  open  http
443/tcp open  https
```

---

## 3. Scan Common Web Ports

**Command**
```bash
nmap -p 80,443 www.besanttechnologies.com
```
**Purpose:** Scan only the specified ports (80 and 443) instead of the default port list — faster when you already know what you're checking for.
**Expected Output (simulated):**
```
PORT    STATE SERVICE
80/tcp  open  http
443/tcp open  https
```

---

## 4. Service Version Detection

**Command**
```bash
sudo nmap -sV www.besanttechnologies.com
```
**Purpose:** Probe open ports further to identify the software and version running the service (e.g. Apache 2.4.x, nginx 1.2x).
**Expected Output (simulated):**
```
PORT    STATE SERVICE VERSION
80/tcp  open  http    Apache httpd 2.4.x
443/tcp open  https   nginx 1.2x
```

---

## 5. Aggressive Scan (OS, Service, Scripts, Traceroute)

**Command**
```bash
sudo nmap -A www.besanttechnologies.com
```
**Purpose:** Combine OS detection, service/version detection, default Nmap scripts, and a traceroute in a single scan — the most detailed, but also the loudest/slowest option.
**Expected Output (simulated):**
```
PORT    STATE SERVICE VERSION
80/tcp  open  http    Apache httpd 2.4.x
Running: Linux 5.x
TRACEROUTE
```

---

## 6. Fast Scan

**Command**
```bash
nmap -F www.besanttechnologies.com
```
**Purpose:** Scan only the 100 most common ports instead of the default 1,000 — a quicker first look.
**Expected Output (simulated):**
```
PORT    STATE SERVICE
80/tcp  open  http
443/tcp open  https
```

---

## 7. Scan Specific Ports

**Command**
```bash
nmap -p 21,22,25,53,80,443,3306 www.besanttechnologies.com
```
**Purpose:** Check only a hand-picked list of ports — useful when you want to confirm specific services (FTP, SSH, SMTP, DNS, HTTP, HTTPS, MySQL).
**Expected Output (simulated):**
```
PORT     STATE  SERVICE
21/tcp   closed ftp
22/tcp   open   ssh
80/tcp   open   http
443/tcp  open   https
3306/tcp closed mysql
```

---

## 8. Ping Scan (Host Discovery)

**Command**
```bash
nmap -sn www.besanttechnologies.com
```
**Purpose:** Check only whether the host is up (alive) — no port scanning at all. Useful for quickly discovering live hosts on a network.
**Expected Output (simulated):**
```
Host is up (0.045s latency).
```

---

## 9. If ICMP (Ping) Is Blocked

**Command**
```bash
nmap -Pn www.besanttechnologies.com
```
**Purpose:** Skip the initial ping check and scan the host directly — needed when a firewall blocks ICMP but the host is still actually reachable on other ports.
**Expected Output (simulated):**
```
Note: Host seems down. If it is really up, but blocking our ping probes, try -Pn
PORT    STATE SERVICE
80/tcp  open  http
```

---

## Lab Isolation & Ethics Checklist

- [ ] Nmap is run **only** against your own lab VMs or a target you have explicit written permission to scan.
- [ ] Aggressive scans (`-A`) are used sparingly and only in controlled lab environments.
- [ ] Scan results are not used to attempt unauthorized access to any system.

---

### End of Lab Document
