# John the Ripper – Password Cracking Lab
### Amazon Linux 2023 Practical Training Guide

> **Scope & Authorization Notice**
> This lab is for **authorized, isolated training environments only**. Only crack test accounts, test hashes, and test files that you created yourself for this lab. Do not run John the Ripper against any real account, system, or file you do not own or have explicit written permission to test.

---

# 1. John the Ripper Installation + Basic Commands

## Installation Script

Save as `install_john.sh` and run:

```bash
chmod +x install_john.sh
bash install_john.sh
```

```bash
#!/bin/bash
set -e

echo "======================================"
echo " John the Ripper Fresh Installation"
echo "======================================"

JOHN_DIR="$HOME/john"

echo ""
echo "[1] Updating Amazon Linux..."
sudo dnf update -y

echo ""
echo "[2] Installing Dependencies..."
sudo dnf groupinstall -y "Development Tools"
sudo dnf install -y git openssl-devel zlib-devel

echo ""
echo "[2b] Adding Swap Space (prevents compile from being killed on low-RAM VMs)..."
if ! swapon --show | grep -q '/swapfile'; then
    sudo fallocate -l 2G /swapfile
    sudo chmod 600 /swapfile
    sudo mkswap /swapfile
    sudo swapon /swapfile
    echo '/swapfile swap swap defaults 0 0' | sudo tee -a /etc/fstab
    echo "2G swapfile created and enabled."
else
    echo "Swapfile already active, skipping."
fi

echo ""
echo "[3] Removing Old John Installation..."
if [ -d "$JOHN_DIR" ]; then
    echo "Old John directory found."
    echo "Removing: $JOHN_DIR"
    rm -rf "$JOHN_DIR"
else
    echo "No previous John installation found."
fi

echo ""
echo "[4] Downloading Fresh John the Ripper..."
git clone --depth 1 https://github.com/openwall/john.git "$JOHN_DIR"

echo ""
echo "[5] Configuring John..."
cd "$JOHN_DIR/src"
./configure

echo ""
echo "[6] Compiling John (single-threaded to avoid out-of-memory kills on small VMs)..."
make -s clean
make -sj1

echo ""
echo "======================================"
echo " John Installation Completed!"
echo "======================================"
echo ""
echo "John Location: $JOHN_DIR/run/john"
```

**Purpose:**
- Update Amazon Linux.
- Install the required build tools and dependencies.
- Add 2 GB of swap space so the compile doesn't get killed for running out of memory on a small VM.
- Download John the Ripper.
- Compile John on the Amazon Linux VM, one job at a time (`-j1`) — slower, but avoids the `gcc: fatal error: Killed signal terminated program cc1` out-of-memory crash that can happen with multiple parallel jobs (`-j$(nproc)`) on a low-RAM instance.
- Verify that John is installed correctly.

**Expected Output (end of script):**
```
======================================
 John Installation Completed!
======================================

John Location: /home/ec2-user/john/run/john
```

---

## Basic John the Ripper Commands

### 1. Check John Version
**Command**
```bash
~/john/run/john --list=build-info
```
**Purpose:** Check the installed John the Ripper version and build details. (Note: John jumbo has no `--version` flag — running it gives `Unknown option: "--version"`. `--list=build-info` is the correct way to see the version.)
**Expected Output:**
```
Version: 1.9.0-jumbo-1+bleeding
Build: linux-gnu 64-bit x86_64 AVX-512 AC
```

---

### 2. Display John Help
**Command**
```bash
~/john/run/john --help
```
**Purpose:** Display available John options and commands.
**Expected Output:**
```
Usage: john [OPTIONS] [PASSWORD-FILES]
--single           "single crack" mode
--wordlist=FILE    wordlist mode, read words from FILE
--show             show cracked passwords
```

---

### 3. Display Supported Formats
**Command**
```bash
~/john/run/john --list=formats
```
**Purpose:** Display the password-hash formats supported by the installed John build.
**Expected Output:**
```
descrypt, bsdicrypt, md5crypt, bcrypt, sha256crypt, sha512crypt, pkzip, ZIP, ...
```

---

### 4. Basic Hash Cracking
**Command**
```bash
~/john/run/john ~/hash.txt
```
**Purpose:** Run John directly on a hash file — it tries its default cracking modes automatically (single crack, then wordlist, then incremental).
**Expected Output:**
```
Loaded 1 password hash (sha512crypt)
Press 'q' or Ctrl-C to abort, almost any other key for status
```

---

### 5. Use a Specific Wordlist
**Command**
```bash
~/john/run/john --wordlist=~/pass.txt ~/hash.txt
```
**Purpose:** Use a specific password wordlist and test each candidate password against the hash.
**Expected Output:**
```
Loaded 1 password hash (sha512crypt)
Summer2024!      (john)
1g 0:00:00:00 DONE
```

---

### 6. Show Recovered Password
**Command**
```bash
~/john/run/john --show ~/hash.txt
```
**Purpose:** Display any passwords John has already cracked for this hash file (from its saved session, `~/.john/john.pot`).
**Expected Output:**
```
john:Summer2024!
1 password hash cracked, 0 left
```

---

# LAB 1 — Linux User Password Cracking

**How this works:** Every Linux user's password is not stored as plain text anywhere. When a password is set, Linux runs it through a one-way hash function and saves only that hash in a protected system file: `/etc/shadow`. Nobody — not even root — can "decrypt" a hash back into the password; John the Ripper instead **guesses** candidate passwords from a wordlist, hashes each guess the same way, and checks if it matches the hash stored in `/etc/shadow`. That's what "cracking" actually means here.

### 1. Create a Test User
**Command**
```bash
sudo useradd trainee1
```
**Purpose:** Create a test Linux account used only for this lab — never a real production user.
**Expected Output:** *(no output on success)*

---

### 2. Set a Known Weak Password
**Command**
```bash
sudo passwd trainee1
```
**Purpose:** Set a deliberately weak, known password for the demo (e.g. `Summer2024!`), so the class knows what John should find.
**Expected Output:**
```
passwd: password updated successfully
```

---

### 3. Go to the /etc Directory
**Command**
```bash
cd /etc
```
**Purpose:** `/etc` is where Linux keeps its core system configuration files — including the two files that hold user account and password information.

---

### 4. View the Shadow File
**Command**
```bash
sudo cat shadow
```
**Purpose:** `/etc/shadow` is the file where every user's password **hash** is actually stored (not `/etc/passwd`, which only lists usernames and account info, with an `x` in place of the password). Only root can read this file — that's why `sudo` is needed.
**Expected Output (one line per user; find the line for `trainee1`):**
```
trainee1:$6$abcd1234$LongHashedStringGoesHere1234567890....:19980:0:99999:7:::
```
**Reading this line (fields are separated by `:`):**

| Field | Example Value | Meaning |
|---|---|---|
| 1 | `trainee1` | Username |
| 2 | `$6$abcd1234$Long...` | The password **hash** — `$6$` means it was hashed with SHA-512 |
| 3 | `19980` | Days since the password was last changed |
| 4–8 | `0:99999:7::` | Password aging rules (min/max days, warning period, etc.) |

John the Ripper needs field 1 and field 2 together, in this exact format, to know both *who* the hash belongs to and *how* it was hashed.

---

### 5. Build the Hash File for John
**Command**
```bash
sudo unshadow /etc/passwd /etc/shadow > ~/hash.txt
```
**Purpose:** Instead of manually copying the `trainee1` line out of `/etc/shadow`, `unshadow` merges `/etc/passwd` (usernames) and `/etc/shadow` (hashes) into the single combined format John expects, for every user at once — so `hash.txt` is ready to crack directly.
**Expected Output:** `~/hash.txt` created, containing one line per user, including `trainee1` — in the same `username:hash:...` style you just saw in `/etc/shadow`.

---

### 6. Create the Password Wordlist
**Command**
```bash
nano ~/pass.txt
```
**Content to type (include the password you set in Step 2):**
```
password1
welcome1
Summer2024!
Qwerty123
Admin@123
```
Save and exit: `Ctrl+O`, `Enter`, `Ctrl+X`.

**Purpose:** Build a small candidate password list for John to test.

---

### 7. Crack the Password
**Command**
```bash
~/john/run/john --wordlist=~/pass.txt ~/hash.txt
```
**Purpose:** Test every password in the wordlist against every hash in `hash.txt`.
**Expected Output (simulated):**
```
Loaded 2 password hashes with 2 different salts (sha512crypt)
Summer2024!      (trainee1)
1g 0:00:00:01 DONE
```

---

### 8. Show the Cracked Password
**Command**
```bash
~/john/run/john --show ~/hash.txt
```
**Purpose:** Display the recovered password clearly.
**Expected Output:**
```
trainee1:Summer2024!
1 password hash cracked, 1 left
```

---

# LAB 2 — ZIP Password Cracking

### 1. Create a Sample File
**Command**
```bash
nano secret.txt
```
**Content to type:** any short text, e.g. `This is a training file.`
Save and exit: `Ctrl+O`, `Enter`, `Ctrl+X`.

**Purpose:** Create a file to lock inside a password-protected ZIP.

---

### 2. Create a Password-Protected ZIP
**Command**
```bash
zip -e secret.zip secret.txt
```
**Purpose:** ZIP the file with encryption, setting a password when prompted (e.g. `Qwerty123`).
**Expected Output:**
```
Enter password:
Verify password:
  adding: secret.txt (deflated 10%)
```

---

### 3. Extract the ZIP's Hash
**Command**
```bash
~/john/run/zip2john secret.zip > zip-hash.txt
```
**Purpose:** Convert the ZIP's password protection into a hash format John can crack.
**Expected Output:** `zip-hash.txt` created.

---

### 4. Remove the Original File (Simulate "Forgotten Password")
**Command**
```bash
ls
rm secret.txt
ls
```
**Purpose:** Simulate the scenario — only the locked `secret.zip` remains, the original file is gone.

---

### 5. Create the Password Wordlist
**Command**
```bash
nano pass.txt
```
**Content to type (include the password you set in Step 2):**
```
password1
welcome1
Qwerty123
Summer2024!
Admin@123
```
Save and exit: `Ctrl+O`, `Enter`, `Ctrl+X`.

**Topic Name:** View the Wordlist
**Command**
```bash
cat pass.txt
```
**Purpose:** Confirm the wordlist contents before running John.

---

### 6. Crack the ZIP Password
**Command**
```bash
~/john/run/john --wordlist="pass.txt" "zip-hash.txt"
```
**Purpose:** Test each candidate password in the wordlist against the ZIP's hash.
**Expected Output (simulated):**
```
Loaded 1 password hash (PKZIP)
Qwerty123        (secret.zip)
1g 0:00:00:00 DONE
```

---

### 7. Show the Cracked ZIP Password
**Command**
```bash
~/john/run/john --show "$PWD/zip-hash.txt"
```
**Purpose:** Display the recovered ZIP password clearly.
**Expected Output:**
```
secret.zip:Qwerty123
1 password hash cracked, 0 left
```

---

## Lab Isolation & Ethics Checklist

- [ ] All users, passwords, and files cracked in this lab are created solely for training.
- [ ] `trainee1` and any other test accounts are removed after the session (`sudo userdel -r trainee1`).
- [ ] John the Ripper is never run against real user accounts, real systems, or files you do not own.

---

### End of Lab Document
