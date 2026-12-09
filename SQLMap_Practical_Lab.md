# SQL Injection and SQLMap — Installation & Practical Learning

Environment: Amazon Linux 2023 on AWS EC2. Use synthetic records and a dedicated training VM. Restrict website access to your own client IP in the EC2 security group. Use synthetic data only.

## 1. Learning concepts

SQL injection occurs when untrusted input changes the structure of a database query. SQLMap is a security assessment tool for identifying SQL injection. SQL injection can affect confidentiality, integrity and availability. Common categories include error-based, union-based and blind injection. Parameterized queries separate SQL instructions from data.

## 2. Docker + own SQL website setup

Copy the complete block into the VM. This repeatable deployment replaces the named container but retains the database volume. The application uses parameterized queries for safe training.

```bash
bash <<'SETUP'
set -euo pipefail
sudo dnf install -y docker
if ! command -v curl >/dev/null; then
  sudo dnf install -y curl-minimal
fi
sudo systemctl enable --now docker
mkdir -p "$HOME/sql-learning"
cd "$HOME/sql-learning"
cat > app.py <<'PY'
from flask import Flask, request, render_template_string, redirect, url_for
import sqlite3
from contextlib import closing
app = Flask(__name__)
DB = '/data/users.db'
with closing(sqlite3.connect(DB)) as conn, conn:
    conn.execute('CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, username TEXT NOT NULL, email TEXT NOT NULL)')
    conn.execute('CREATE TABLE IF NOT EXISTS metadata (key TEXT PRIMARY KEY)')
    if not conn.execute("SELECT 1 FROM metadata WHERE key='seeded'").fetchone():
        conn.executemany('INSERT INTO users(username,email) VALUES (?,?)', [('admin','admin@lab.local'),('student','student@lab.local'),('trainer','trainer@lab.local')])
        conn.execute("INSERT INTO metadata VALUES ('seeded')")
HTML = '''<!doctype html><html><head><meta name="viewport" content="width=device-width, initial-scale=1"><title>SQL Learning Lab</title><style>body{font:16px Arial;background:#f4f6f8;color:#222}main{max-width:800px;margin:30px auto;background:white;padding:24px;border-radius:12px}input,button{padding:10px;margin:5px}td,th{padding:10px;text-align:left;border-bottom:1px solid #ddd}table{width:100%}button{background:#b45309;color:white;border:0;border-radius:5px}</style></head><body><main><h1>SQL Learning Lab</h1><p>Synthetic records only</p><h2>Add New User</h2><form method="post" action="/add"><input name="username" required maxlength="80" placeholder="Username"><input name="email" type="email" required maxlength="150" placeholder="Email"><button>Add User</button></form><h2>Search Users</h2><form><input name="id" value="{{ value }}" placeholder="User ID"><button>Search</button><a href="/">View All Users</a></form><p>{{ message }}</p><table><tr><th>ID</th><th>Username</th><th>Email</th></tr>{% for row in rows %}<tr>{% for item in row %}<td>{{ item }}</td>{% endfor %}</tr>{% endfor %}</table></main></body></html>'''
@app.get('/')
def index():
    value = request.args.get('id','')
    message = ''
    with closing(sqlite3.connect(DB)) as conn:
        if not value:
            rows = conn.execute('SELECT id, username, email FROM users ORDER BY id').fetchall()
        elif value.isascii() and value.isdecimal() and len(value) <= 18:
            rows = conn.execute('SELECT id, username, email FROM users WHERE id = ?', (int(value),)).fetchall()
        else:
            rows, message = [], 'Enter a valid numeric ID.'
    return render_template_string(HTML, rows=rows, value=value, message=message)
@app.post('/add')
def add():
    name = request.form.get('username','').strip()
    email = request.form.get('email','').strip()
    if not name or len(name)>80 or '@' not in email or len(email)>150:
        return 'Invalid input', 400
    with closing(sqlite3.connect(DB)) as conn, conn:
        conn.execute('INSERT INTO users(username,email) VALUES (?,?)', (name,email))
    return redirect(url_for('index'))
if __name__ == '__main__':
    app.run(host='0.0.0.0',port=5000)
PY
cat > Dockerfile <<'DOCKER'
FROM python:3.12-slim
WORKDIR /app
RUN pip install --no-cache-dir flask
COPY app.py .
EXPOSE 5000
CMD ["python3", "app.py"]
DOCKER
sudo docker build -t sql-learning .
sudo docker volume create sql-learning-data
sudo docker rm -f sql-learning 2>/dev/null || true
sudo docker run -d --name sql-learning --restart unless-stopped -p 5000:5000 -v sql-learning-data:/data sql-learning
sudo docker ps
TOKEN=$(curl -fsS --max-time 5 -X PUT 'http://169.254.169.254/latest/api/token' -H 'X-aws-ec2-metadata-token-ttl-seconds: 60' || true)
PUBLIC_IP=''
if [ -n "$TOKEN" ]; then
  PUBLIC_IP=$(curl -fsS --max-time 5 -H "X-aws-ec2-metadata-token: $TOKEN" 'http://169.254.169.254/latest/meta-data/public-ipv4' || true)
fi
if [ -n "$PUBLIC_IP" ]; then
  echo "Website URL: http://$PUBLIC_IP:5000"
else
  echo 'Check the EC2 console for the instance public IPv4 address.'
fi
SETUP
```

Verify:

```bash
sudo docker logs sql-learning
curl -fsS 'http://localhost:5000/?id=1'
```

### Browser access using EC2 Public IP

In the EC2 security group, add a Custom TCP inbound rule for port 5000 with source **My IP** (your client public IPv4 /32). Do not use 0.0.0.0/0. Open `http://EC2-PUBLIC-IP:5000` in your browser using the address printed by the script. The instance needs a public IPv4 address and appropriate network routing. This HTTP training website is not intended for production or real personal data.

 Remove the port 5000 inbound rule when finished. The setup is designed for repeat execution; it has not been live-tested on EC2. The website intentionally uses safe queries; automated exploitation and extraction commands are not included.



 ## 2. SQLMap Installation

```bash
bash <<'SETUP_SCRIPT'
set -euo pipefail
if command -v dnf >/dev/null; then
    sudo dnf install -y git python3
else
    sudo apt-get update
    sudo apt-get install -y git python3
fi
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

Validation note: scripts were reviewed and Bash syntax-checked, but Docker deployment and SQLMap scans were not live-tested on EC2. Expected outputs are illustrative.

