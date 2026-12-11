# Hydra — OWASP Juice Shop Authentication Security Lab

Platform: Amazon Linux 2023. Use only an isolated, authorized training environment.

## 1. Docker + OWASP Juice Shop setup (VM 1)

```bash
#!/bin/bash
set -e
sudo dnf install -y docker
sudo systemctl enable --now docker
sudo docker pull bkimminich/juice-shop
sudo docker rm -f juice-shop 2>/dev/null || true
sudo docker run -d --name juice-shop -p 3000:3000 bkimminich/juice-shop
sudo docker ps
```

Purpose: Deploy the training website on port 3000. Restrict inbound traffic to the training security group; do not expose this intentionally vulnerable application to the public internet.

Expected output: A running container named `juice-shop`.

## 2. Check website connectivity (VM 2)

```bash
curl -I http://VM1-PRIVATE-IP:3000
```

Purpose: Verify HTTP connectivity.

Expected output: HTTP 200 OK when the application is ready.

## 3. Hydra tool overview

Hydra is a password-testing tool. It illustrates why weak passwords, unlimited login attempts and predictable usernames are risky. If Hydra is already installed on the training machine, inspect its help:

```bash
hydra -h
```

Purpose: Display supported options and protocols.

Expected output: Help text and supported modules.

## 4. Password list demonstration

```bash
printf '%s\n' 'TrainingExample1' 'TrainingExample2' 'TrainingExample3' > ~/password.txt
```

Purpose: Create a synthetic list for classroom discussion, not for automated login attempts.

```bash
wc -l ~/password.txt
```

Expected output: `3` followed by the file path.

## 5. Hydra options reference

| Option | Purpose |
|---|---|
| `-l` | Specify a username |
| `-P` | Specify a password list |
| `-s` | Specify a service port |
| `-t` | Configure parallel tasks |
| `-f` | Stop after a successful result |
| `-o` | Specify an output file |

## 6. Authentication testing — manual demonstration

Register a dedicated student account through the Juice Shop UI. Try one incorrect password, then the correct password for that account.

Expected output: Invalid credentials for the first attempt; successful login for the second.

Purpose: Understand authentication responses without targeting administrator credentials.

## 7. Simulated results and reporting

```bash
printf '%s\n' 'SIMULATED TRAINING REPORT' 'Invalid login: rejected' 'Valid student login: accepted' 'Recommendation: rate limiting and MFA' > hydra-results.txt
```

```bash
cat hydra-results.txt
```

Expected output:

```text
SIMULATED TRAINING REPORT
Invalid login: rejected
Valid student login: accepted
Recommendation: rate limiting and MFA
```

## 8. Prevention

- Use strong unique passwords and MFA.
- Apply login rate limits and progressive delays.
- Monitor repeated failed logins.
- Use generic authentication error messages.

## 9. Cleanup (VM 1)

```bash
sudo docker rm -f juice-shop
```

Purpose: Stop and remove the training application.

Note: This document uses manual authentication checks and simulated reporting rather than automated administrator password guessing. Commands have not been live-tested on EC2.
