# SQLMap -- Installation & Practical Implementation

SQLMap is an open-source penetration testing tool used to detect and demonstrate SQL injection vulnerabilities in database-backed web applications.

Environment: AWS EC2 running Amazon Linux 2023. Use a dedicated training VM and synthetic data only. Run the scanner on the same VM as the lab. The vulnerable application is bound to localhost; do not expose port 5000 publicly.

## 1. Docker and SQL Injection Lab Deployment

Copy the complete block into your terminal. This replaces any existing container named `sqli-lab` and resets its sample database.

```bash
bash <<'SETUP_SCRIPT'
set -euo pipefail
sudo dnf install -y docker
# Amazon Linux 2023 ships with curl-minimal; keep it if present.
if ! command -v curl >/dev/null; then
    sudo dnf install -y curl-minimal
fi
sudo systemctl enable --now docker
mkdir -p "$HOME/sqli-lab"
cd "$HOME/sqli-lab"
cat > app.py <<'PY'
from flask import Flask, request, render_template_string
import sqlite3

app = Flask(__name__)

def init_db():
    with sqlite3.connect('users.db') as conn:
        conn.execute('CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, username TEXT, email TEXT)')
        conn.execute('DELETE FROM users')
        conn.executemany('INSERT INTO users(username,email) VALUES (?,?)', [
            ('admin', 'admin@lab.local'),
            ('student', 'student@lab.local'),
            ('trainer', 'trainer@lab.local')
        ])

HTML = '''<!DOCTYPE html>
<html><head><title>SQL Injection Lab</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
body {font-family:Arial;background:#f4f6f8;padding:24px}
main {max-width:760px;margin:auto;background:white;padding:24px;border-radius:12px}
input,button {padding:10px} table {width:100%;border-collapse:collapse;margin-top:20px}
th,td {padding:12px;border-bottom:1px solid #ddd;text-align:left}
</style></head><body><main>
<h1>SQL Injection Lab</h1><p>Search users by ID</p>
<form method="GET"><input name="id" value="{{ value }}" placeholder="Enter User ID"><button>Search</button></form>
{% if results %}<table><tr><th>ID</th><th>Username</th><th>Email</th></tr>
{% for row in results %}<tr>{% for item in row %}<td>{{ item }}</td>{% endfor %}</tr>{% endfor %}</table>{% endif %}
{% if error %}<p>{{ error }}</p>{% endif %}
</main></body></html>'''

@app.route('/')
def index():
    value = request.args.get('id', '1')
    results, error = [], ''
    try:
        with sqlite3.connect('users.db') as conn:
            # Intentionally vulnerable: isolated training lab only.
            query = 'SELECT id, username, email FROM users WHERE id = ' + value
            results = conn.execute(query).fetchall()
    except sqlite3.Error as exc:
        error = str(exc)
    return render_template_string(HTML, value=value, results=results, error=error)

if __name__ == '__main__':
    init_db()
    app.run(host='0.0.0.0', port=5000)
PY
cat > Dockerfile <<'DOCKER'
FROM python:3.12-slim
WORKDIR /app
RUN pip install --no-cache-dir flask
COPY app.py .
EXPOSE 5000
CMD ["python3", "app.py"]
DOCKER
sudo docker build -t sqli-lab .
sudo docker rm -f sqli-lab 2>/dev/null || true
sudo docker stop sqli-lab
sudo docker rm sqli-lab
sudo docker run -d --name sqli-lab -p 5000:5000 sqli-lab
sudo docker ps
echo 'Lab URL: http://:5000/?id=1'
SETUP_SCRIPT
```

### Verify Deployment

```bash
sudo docker ps
sudo docker logs sqli-lab
curl -fsS 'http://127.0.0.1:5000/?id=1'
```

For browser access from your computer, use an SSH tunnel (replace the key, username and host with your EC2 details):

```bash
ssh -i KEY.pem -L 5000:127.0.0.1:5000 ec2-user@EC2-PUBLIC-IP
```

Open `http://localhost:5000` in your browser. Keep the SSH connection running.

## 2. SQLMap Installation

```bash
bash <<'SETUP_SCRIPT'
set -euo pipefail
sudo dnf install -y git python3
if [ ! -d "$HOME/sqlmap" ]; then
    git clone --depth 1 https://github.com/sqlmapproject/sqlmap.git "$HOME/sqlmap"
fi
python3 "$HOME/sqlmap/sqlmap.py" --version
echo 'SQLMap Installation Completed!'
SETUP_SCRIPT
```

## 3. SQLMap Lab Commands

Target: the intentionally vulnerable Flask/SQLite lab deployed above, not OWASP Juice Shop or an external website.

### 3.1 Display Version

```bash
python3 ~/sqlmap/sqlmap.py --version
```

Purpose: Display installed SQLMap version.

### 3.2 Display Help

```bash
python3 ~/sqlmap/sqlmap.py -h
```

Purpose: Display supported command-line options.

### 3.3 Basic SQL Injection Test

```bash
python3 ~/sqlmap/sqlmap.py -u 'http://127.0.0.1:5000/?id=1' --batch
```

Purpose: Identify injectable parameters and database characteristics.

### 3.4 Test Specific Parameter

```bash
python3 ~/sqlmap/sqlmap.py -u 'http://127.0.0.1:5000/?id=1' -p id --batch
```

Purpose: Restrict testing to the `id` parameter.

### 3.5 Identify Database

```bash
python3 ~/sqlmap/sqlmap.py -u 'http://127.0.0.1:5000/?id=1' -p id --current-db --batch
```

Purpose: Request the current database name. SQLite is file-based and may not return a conventional current database name. Expected DBMS: SQLite.

### 3.6 Enumerate Tables

```bash
python3 ~/sqlmap/sqlmap.py -u 'http://127.0.0.1:5000/?id=1' -p id --tables --batch
```

Expected sample table: `users`.

### 3.7 Enumerate Columns

```bash
python3 ~/sqlmap/sqlmap.py -u 'http://127.0.0.1:5000/?id=1' -p id -T users --columns --batch
```

Expected columns: `id`, `username`, `email`.

### 3.8 Dump Synthetic Lab Data

```bash
python3 ~/sqlmap/sqlmap.py -u 'http://127.0.0.1:5000/?id=1' -p id -T users --dump --batch
```

Expected sample data:

| ID | Username | Email |
| --- | --- | --- |
| 1 | admin | admin@lab.local |
| 2 | student | student@lab.local |
| 3 | trainer | trainer@lab.local |

### 3.9 Save Scan Output

```bash
python3 ~/sqlmap/sqlmap.py -u 'http://127.0.0.1:5000/?id=1' -p id --batch | tee ~/sqlmap-report.txt
```

View report:

```bash
cat ~/sqlmap-report.txt
```

### 3.10 Update SQLMap

```bash
git -C "$HOME/sqlmap" pull --ff-only
python3 ~/sqlmap/sqlmap.py --version
```

## 4. Command Reference

| Option | Purpose |
| --- | --- |
| `-u` | Target URL |
| `-p` | Parameter to test |
| `--batch` | Use default answers to prompts |
| `--current-db` | Request current database name |
| `--tables` | List tables |
| `-T` | Select table |
| `--columns` | List columns |
| `--dump` | Retrieve synthetic lab table data |
| `--flush-session` | Clear cached scan session for target |
| `--version` | Display version |
| `-h` | Display help |

## 5. SQL Injection Prevention

Replace the vulnerable query in `app.py` with a parameterized query:

```python
results = conn.execute(
    'SELECT id, username, email FROM users WHERE id = ?',
    (value,)
).fetchall()
```

Also avoid returning database errors to users. Rebuild and restart the lab container after editing the application. Repeat the basic SQLMap test with `--flush-session` to avoid cached results. The patched parameter should no longer be injectable.

## 6. Troubleshooting

- curl-minimal conflict: do not install the full `curl` package alongside `curl-minimal`. Check `curl --version` and rerun the corrected setup script. If curl is missing, run `sudo dnf install -y curl-minimal`. No package removal is required for the normal setup.

- Docker not running: `sudo systemctl start docker`.
- Connection refused: verify the container is running and inspect `sudo docker logs sqli-lab`.
- Port conflict: stop the conflicting lab service or choose another localhost port and update the target URL.
- Browser cannot connect: verify the SSH tunnel and EC2 SSH security group rule.
- SQLMap missing: verify `~/sqlmap/sqlmap.py` exists.
- Cached findings: use `--flush-session` when retesting after changes.
- Current database unavailable: SQLite does not use conventional named databases like MySQL.
- Findings and output may vary by SQLMap version; validate results manually.

## 7. Lab Cleanup

```bash
sudo docker rm -f sqli-lab
```

This removes the vulnerable container. Stop the SSH tunnel when finished.

Validation note: Bash blocks were syntax-checked, but Docker deployment and SQLMap scans were not live-tested on EC2. Expected outputs are illustrative.
