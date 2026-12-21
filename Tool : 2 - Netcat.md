# Netcat (Ncat) — Installation & Practical Commands
### Amazon Linux 2023 Practical Training Guide

> **Scope & Authorization Notice:** This lab is for **authorized, isolated training environments only**. Only scan or connect to your own lab VMs, or publicly intended test targets such as `scanme.nmap.org` (Nmap's official, permission-granted scan target).

---

## 1. Update Package Repository

**Command**
```bash
sudo dnf update -y
```
**Purpose:** Updates the system package repository to ensure the latest package information is available before installing software.

---

## 2. Install Netcat (Ncat)

**Command**
```bash
sudo dnf install -y nmap-ncat
```
**Purpose:** Installs Ncat, the Netcat implementation included with the Nmap package.
**Note:** In Amazon Linux 2023, the `nc` package is not available separately. The `nc` command is provided by the `nmap-ncat` package.

---

## 3. Verify Installation

**Command**
```bash
nc --help
```
or
```bash
ncat --help
```
**Purpose:** Displays the help menu and available command-line options, confirming that Netcat is installed correctly.

---

## 4. Check Binary Location

**Command**
```bash
which nc
```
**Purpose:** Shows the location of the Netcat executable installed on the system.
**Expected Output:**
```
/usr/bin/nc
```

---

## 5. Check Version

**Command**
```bash
ncat --version
```
**Purpose:** Displays the installed version of Ncat.
**Example Output:**
```
Ncat: Version 7.xx
```

---

# Practical Commands

## 1. Connect to a Server

**Command**
```bash
nc besanttechnologies.com 80
```
**Purpose:** Creates a TCP connection to `besanttechnologies.com` on port 80 (HTTP). After the connection is established, Netcat waits for you to send data manually.
**Use Case:**
- Test network connectivity.
- Verify that a web server is reachable.

---

## 2. Check Whether a Port Is Open

**Command**
```bash
nc -zv besanttechnologies.com 80
```
**Purpose:** Checks whether port 80 is open on the remote server.
- `-z` → Scan mode (do not send data)
- `-v` → Verbose output

**Use Case:**
- Verify if a web server or application is listening on a specific port.
- Test firewall and security group rules.

---

## 3. Scan Multiple Ports

**Command**
```bash
nc -zv localhost 20-100
```
**Purpose:** Scans ports 20 through 100 on the local machine and reports which ports are open.
**Use Case:**
- Identify running services.
- Verify that required ports are available.

---

## 4. Start a Listener

**Command**
```bash
nc -lvnp 4444
```
**Purpose:** Starts Netcat in listening mode on port 4444.
- `-l` → Listen for incoming connections
- `-v` → Verbose mode
- `-n` → Do not resolve DNS names
- `-p` → Specify the listening port

**Use Case:**
- Accept incoming connections.
- Receive files.
- Test client-server communication.

---

## 5. Connect to the Listener (Open a New Terminal)

**Command**
```bash
nc localhost 4444
```
Type:
```
Hello Students
```
**Purpose:** Creates a connection to the listener running on port 4444. Any text typed in one terminal appears in the other terminal.
**Use Case:**
- Demonstrate TCP communication.
- Test connectivity between client and server.

---

## 6. Banner Grabbing

**Command**
```bash
nc scanme.nmap.org 22
```
**Purpose:** Connects to the SSH service on port 22 and displays the server banner, which often includes the service name and version.
**Example Output:**
```
SSH-2.0-OpenSSH_8.2p1 Ubuntu
```
**Use Case:**
- Identify running services.
- Determine software versions during authorized security assessments.

---

## 7. Send a Manual HTTP Request

**Command**
```bash
nc besanttechnologies.com 80
```
Then type:
```
GET / HTTP/1.1
Host: besanttechnologies.com

```
Press Enter twice after the `Host:` line.

**Purpose:** Creates a connection to the web server and manually sends an HTTP GET request.
**Use Case:**
- Understand how the HTTP protocol works.
- Test web servers without using a browser.
- Debug HTTP responses.

---

## 8. Send a Message

**Command**
```bash
echo "Hello" | nc localhost 4444
```
**Purpose:** Sends the message "Hello" to the application listening on port 4444.
**Use Case:**
- Test applications that receive TCP messages.
- Verify that a service can receive data.

---

## 9. File Transfer

**Sender**
```bash
nc -lvnp 4444 < file.txt
```
**Receiver**
```bash
nc <SERVER-IP> 4444 > file.txt
```
**Purpose:** The sender listens on port 4444 and sends the contents of `file.txt`. The receiver connects and saves the received data into a file.
**Use Case:**
- Transfer files between Linux systems.
- Share logs or configuration files over a network.

---

## 10. Test a UDP Connection

**Command**
```bash
nc -u localhost 53
```
**Purpose:** Attempts to connect to UDP port 53, commonly used by DNS services.
- `-u` → Use the UDP protocol instead of TCP.

**Use Case:**
- Test DNS servers.
- Verify UDP-based services.

---

## Complete Lab Flow

```bash
sudo dnf update -y
sudo dnf install -y nmap-ncat
nc --help
which nc
ncat --version
nc besanttechnologies.com 80
nc -zv besanttechnologies.com 80
nc -zv localhost 20-100
nc -lvnp 4444
nc localhost 4444
echo "Hello Students" | nc localhost 4444
nc scanme.nmap.org 22
nc -u localhost 53
```

---

## Worked File-Transfer Example (Two Terminals)

This mirrors a real run-through of Section 9, step by step:

**On the sender (listener) terminal:**
```bash
sudo dnf update -y
sudo dnf install -y nmap-ncat
echo "Welcome to Netcat Lab" > notes.txt
ls
nc -lvnp 4444 < notes.txt
```

**On the receiver terminal (another machine on the same lab network):**
```bash
nc <SENDER-PRIVATE-IP> 4444 > notes.txt
```

**Topic Name:** Verify Port Reachability Before Transfer
**Command**
```bash
nc -zv <SENDER-PRIVATE-IP> 4444
```
**Purpose:** Confirm the listener's port is reachable from the receiver before attempting the actual file transfer.

---

## Lab Isolation & Ethics Checklist

- [ ] Listeners and port scans are run **only** against your own lab VMs.
- [ ] `scanme.nmap.org` is the only external target used — it is Nmap's official, permission-granted test host.
- [ ] Listeners (`nc -lvnp`) are closed after the exercise so the port isn't left open unnecessarily.

---

### End of Lab Document
