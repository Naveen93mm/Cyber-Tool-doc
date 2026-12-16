# Metasploit Framework – Basic Commands Lab
### Ubuntu Server 26.04 LTS Practical Training Guide

> **Scope & Authorization Notice**
> This lab is for **authorized, isolated training environments only**. Only run Metasploit modules against your own lab VMs (e.g. the Juice Shop VM from earlier labs). Do not scan or target any system you do not own or have explicit written permission to test.

---

## VM Specification

| Item | Value |
|---|---|
| OS | Ubuntu Server 26.04 LTS (HVM), SSD Volume Type |
| AMI | `ami-03db9d0d2480429f1` (x86_64) / `ami-03d38154fc02812f7` (Arm) |
| Virtualization | HVM, ENA enabled |
| RAM | 8 GB |
| Root Device | EBS |

---

# 1. Metasploit Installation

**Command**
```bash
sudo apt update -y && sudo apt install -y curl gnupg && curl https://raw.githubusercontent.com/rapid7/metasploit-omnibus/master/config/templates/metasploit-framework-wrappers/msfupdate.erb > msfinstall && chmod 755 msfinstall && sudo ./msfinstall
```
**Purpose:** Install Metasploit Framework using Rapid7's official installer script (installs the framework, PostgreSQL database, and all dependencies in one step).
**Expected Output:**
```
Metasploit installation complete.
Run 'msfconsole' to get started.
```

---

### Verify Installation
**Command**
```bash
msfconsole -v
```
**Purpose:** Confirm Metasploit Framework is installed and check its version.
**Expected Output:**
```
Framework Version: 6.4.x
```

---

# 2. Basic Metasploit Commands

### 1. Start the Console
**Command**
```bash
msfconsole
```
**Purpose:** Launch the Metasploit interactive console — the main interface for everything else in this lab.
**Expected Output:**
```
       =[ metasploit v6.4.x                          ]
+ -- --=[ 2400+ exploits - 1200+ auxiliary - 400+ post ]
+ -- --=[ 900+ payloads - 45+ encoders - 11 nops       ]

msf6 >
```

---

### 2. Display Help
**Command**
```
help
```
**Purpose:** List all core console commands and their short descriptions.
**Expected Output:**
```
Core Commands
=============
    Command       Description
    -------       -----------
    help          Help menu
    use           Select a module
    search        Search for modules
    show          Show available modules or options
```

---

### 3. Search for a Module
**Command**
```
search type:auxiliary scanner portscan
```
**Purpose:** Find modules by keyword — here, auxiliary scanner modules related to port scanning.
**Expected Output:**
```
Matching Modules
================
   #  Name                                      Disclosure Date  Rank    Description
   -  ----                                      ----------------  ----    -----------
   0  auxiliary/scanner/portscan/tcp                              normal  TCP Port Scanner
```

---

### 4. Select a Module
**Command**
```
use auxiliary/scanner/portscan/tcp
```
**Purpose:** Load a module into the current context so its options can be viewed and configured.
**Expected Output:**
```
msf6 auxiliary(scanner/portscan/tcp) >
```

---

### 5. Show Module Options
**Command**
```
show options
```
**Purpose:** Display the settings a module needs before it can run (target, ports, threads, etc.).
**Expected Output:**
```
Module options (auxiliary/scanner/portscan/tcp):
   Name      Current Setting  Required  Description
   ----      ---------------  --------  -----------
   RHOSTS                     yes       The target address range
   PORTS     1-10000          yes       Ports to scan
   THREADS   1                yes       The number of concurrent threads
```

---

### 6. Set a Module Option
**Command**
```
set RHOSTS <VM1-Private-IP>
```
**Purpose:** Configure the target — here, your own lab VM only.
**Expected Output:**
```
RHOSTS => 172.31.x.x
```

---

### 7. Show Module Info
**Command**
```
info
```
**Purpose:** Display full details about the currently loaded module — author, description, references.
**Expected Output:**
```
       Name: TCP Port Scanner
     Module: auxiliary/scanner/portscan/tcp
    License: Metasploit Framework License (BSD)
```

---

### 8. Run the Module
**Command**
```
run
```
**Purpose:** Execute the currently configured module against the target set in Step 6.
**Expected Output (simulated):**
```
[*] 172.31.x.x:           - 172.31.x.x:3000 - TCP OPEN
[*] 172.31.x.x:           - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

---

### 9. Show Payloads (for a Module)
**Command**
```
show payloads
```
**Purpose:** List payloads compatible with the currently loaded module (relevant for exploit-type modules).
**Expected Output:**
```
Compatible Payloads
====================
   #  Name                        Disclosure Date  Rank    Description
```

---

### 10. Go Back (Exit Module Context)
**Command**
```
back
```
**Purpose:** Return to the main `msf6 >` prompt without closing the console.
**Expected Output:**
```
msf6 >
```

---

### 11. Exit the Console
**Command**
```
exit
```
**Purpose:** Close Metasploit Framework.
**Expected Output:**
```
[*] Shutting down...
```

---

---

# 3. Module Management Commands

### 12. Show All Exploit Modules
**Command**
```
show exploits
```
**Purpose:** List every exploit module available in the framework.
**Expected Output:**
```
Exploits
========
   #  Name                                   Disclosure Date  Rank    Description
   0  exploit/unix/webapp/...                2020-01-01        normal  Sample exploit listing
```

---

### 13. Show All Auxiliary Modules
**Command**
```
show auxiliary
```
**Purpose:** List every auxiliary module (scanners, fuzzers, DoS, admin tools, etc.).
**Expected Output:**
```
Auxiliary
=========
   #  Name                           Rank    Description
   0  auxiliary/scanner/http/http_version  normal  HTTP Version Detection
```

---

### 14. Show All Post-Exploitation Modules
**Command**
```
show post
```
**Purpose:** List modules used after a session is already established (information gathering, privilege checks, etc.).
**Expected Output:**
```
Post
====
   #  Name                        Rank    Description
   0  post/multi/gather/env       normal  Gather Environment Variables
```

---

### 15. Show Encoders and NOPs
**Command**
```
show encoders
show nops
```
**Purpose:** List available payload encoders (used to modify payload encoding) and NOP generators.
**Expected Output:**
```
Encoders
========
   #  Name                        Rank    Description
   0  encoder/x86/shikata_ga_nai  excellent  Polymorphic XOR Additive Feedback Encoder
```

---

### 16. Show Advanced Options
**Command**
```
show advanced
```
**Purpose:** Display advanced (usually hidden) options for the currently loaded module.
**Expected Output:**
```
Module advanced options:
   Name              Current Setting  Description
   ----              ---------------  -----------
   VERBOSE           false            Enable detailed status messages
```

---

### 17. Set a Payload
**Command**
```
set payload payload/generic/shell_reverse_tcp
```
**Purpose:** Choose which payload an exploit module will deliver, once a module supports payloads.
**Expected Output:**
```
payload => generic/shell_reverse_tcp
```

---

### 18. Set a Global Option (setg / unsetg)
**Command**
```
setg RHOSTS <VM1-Private-IP>
unsetg RHOSTS
```
**Purpose:** `setg` applies an option across every module for the session (so you don't retype the target each time); `unsetg` removes it.
**Expected Output:**
```
RHOSTS => 172.31.x.x
Unsetting RHOSTS...
```

---

### 19. Unset a Single Option
**Command**
```
unset RHOSTS
```
**Purpose:** Clear one option from the currently loaded module only.
**Expected Output:**
```
Unsetting RHOSTS...
```

---

### 20. Check if a Target Is Vulnerable
**Command**
```
check
```
**Purpose:** For modules that support it, test whether the target looks vulnerable **without** actually running the exploit.
**Expected Output (simulated):**
```
[*] 172.31.x.x:3000 - The target is not exploitable.
```

---

# 4. Database Commands

### 21. Check Database Status
**Command**
```
db_status
```
**Purpose:** Confirm Metasploit's PostgreSQL database is connected (used to store scan results, hosts, and findings).
**Expected Output:**
```
[*] Connected to msf. Connection type: postgresql.
```

---

### 22. Create / Switch Workspace
**Command**
```
workspace -a juice-shop-lab
workspace juice-shop-lab
```
**Purpose:** Keep this lab's scan results separate from any other project's data.
**Expected Output:**
```
[*] Added workspace: juice-shop-lab
[*] Workspace: juice-shop-lab
```

---

### 23. Run Nmap from Inside Metasploit
**Command**
```
db_nmap -sV <VM1-Private-IP>
```
**Purpose:** Run an Nmap scan and automatically save the results into Metasploit's database.
**Expected Output (simulated):**
```
[*] Nmap: 3000/tcp open  http    Node.js Express framework
```

---

### 24. List Discovered Hosts
**Command**
```
hosts
```
**Purpose:** Show every host Metasploit has recorded in the current workspace.
**Expected Output:**
```
Hosts
=====
address        mac  name  os_name  os_flavor
172.31.x.x                Linux
```

---

### 25. List Discovered Services
**Command**
```
services
```
**Purpose:** Show every open port/service recorded for hosts in the current workspace.
**Expected Output:**
```
Services
========
host         port  proto  name  state  info
172.31.x.x   3000  tcp    http  open
```

---

### 26. List Recorded Vulnerabilities
**Command**
```
vulns
```
**Purpose:** Show any vulnerabilities Metasploit modules have flagged and saved to the database.
**Expected Output:**
```
Vulnerabilities
===============
Timestamp  Host  Name  References
```

---

# 5. Session & Job Management

### 27. List Active Sessions
**Command**
```
sessions
```
**Purpose:** Show any open sessions (e.g. shells) from successfully run exploits.
**Expected Output:**
```
Active sessions
===============
  No active sessions.
```

---

### 28. Interact With a Session
**Command**
```
sessions -i 1
```
**Purpose:** Switch into session number 1 to interact with it directly.
**Expected Output:**
```
[*] Starting interaction with 1...
```

---

### 29. Background the Current Session
**Command**
```
background
```
**Purpose:** Send the current session to the background (keeping it open) and return to `msf6 >`.
**Expected Output:**
```
[*] Backgrounding session 1...
```

---

### 30. List Running Jobs
**Command**
```
jobs
```
**Purpose:** Show modules currently running in the background (e.g. a listener).
**Expected Output:**
```
Jobs
====
  Id  Name
  0   Exploit: multi/handler
```

---

### 31. Kill a Job
**Command**
```
jobs -K
```
**Purpose:** Stop all currently running background jobs at once.
**Expected Output:**
```
Stopping all jobs...
```

---

# 6. Console Utilities

### 32. Show the Banner
**Command**
```
banner
```
**Purpose:** Redisplay the Metasploit startup banner and module count.
**Expected Output:**
```
       =[ metasploit v6.4.x ]
```

---

### 33. Show Framework Version
**Command**
```
version
```
**Purpose:** Display the running Metasploit Framework and console version.
**Expected Output:**
```
Framework: 6.4.x
Console  : 6.4.x
```

---

### 34. Command History
**Command**
```
history
```
**Purpose:** Show every command typed in this console session so far.
**Expected Output:**
```
1  use auxiliary/scanner/portscan/tcp
2  set RHOSTS 172.31.x.x
3  run
```

---

### 35. Run a Resource Script
**Command**
```
resource my_scan.rc
```
**Purpose:** Replay a saved list of console commands from a file — useful for repeating the same lab steps automatically.
**Expected Output:**
```
[*] Processing my_scan.rc for ERB directives.
```

---

### 36. Open the Ruby Interpreter (irb)
**Command**
```
irb
```
**Purpose:** Drop into a live Ruby shell inside Metasploit, for advanced scripting (optional, for curious students).
**Expected Output:**
```
>>
```

---

## Lab Isolation & Ethics Checklist

- [ ] Metasploit is run **only** against your own lab VMs.
- [ ] No scanning or exploitation of systems outside the authorized training environment.
- [ ] VM is kept in a private subnet / security group during the lab.

---

### End of Lab Document
