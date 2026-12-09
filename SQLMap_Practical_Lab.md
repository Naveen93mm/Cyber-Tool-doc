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

## 3. SQLMap installation

```bash
sudo dnf install -y git python3
if [ ! -e "$HOME/sqlmap" ]; then
  git clone --depth 1 https://github.com/sqlmapproject/sqlmap.git "$HOME/sqlmap"
fi
python3 "$HOME/sqlmap/sqlmap.py" --version
```

## 4. SQLMap learning commands

### Display version

```bash
python3 ~/sqlmap/sqlmap.py --version
```

### Display help

```bash
python3 ~/sqlmap/sqlmap.py -h
```

Purpose: understand available options. Database identification, table enumeration, column enumeration and data retrieval are concepts covered by SQLMap. For this exercise, learn the same database structure directly through the owned database rather than automated extraction through a web vulnerability.

## 5. Practical database exercises

### Inspect database schema

```bash
sudo docker exec sql-learning python3 -c "import sqlite3; c=sqlite3.connect('/data/users.db'); print(c.execute('PRAGMA table_info(users)').fetchall())"
```

Expected columns: id, username, email.

### View synthetic records directly

```bash
sudo docker exec sql-learning python3 -c "import sqlite3; c=sqlite3.connect('/data/users.db'); print(c.execute('SELECT id,username,email FROM users').fetchall())"
```

Expected initial records: admin, student, trainer. New records appear after adding them through the website.

### Save a local database learning report

```bash
sudo docker exec sql-learning python3 -c "import sqlite3; c=sqlite3.connect('/data/users.db'); print(c.execute('SELECT COUNT(*) FROM users').fetchone())" | tee ~/sql-learning-report.txt
```

## 6. Student tasks

1. Deploy the website and verify the container.
2. Add two synthetic users using the form.
3. Search for their IDs and verify the results.
4. Enter nonnumeric text and verify input validation.
5. Run the setup again and verify records persist.
6. Inspect the schema and explain primary keys.
7. Explain why parameterized queries prevent SQL injection.
8. Explain why raw database errors should not be exposed.

## 7. Troubleshooting

- curl conflict: retain curl-minimal; do not install full curl alongside it.
- Container not running: inspect `sudo docker logs sql-learning` and `sudo systemctl status docker`.
- Port conflict: choose an unused host port and update the security group and browser URL.
- Existing SQLMap folder: verify it contains sqlmap.py before proceeding.
- Old lab data: this uses a separate volume; previous data is not migrated automatically.

## 8. Cleanup

```bash
sudo docker rm -f sql-learning
```

The database volume remains. Remove the port 5000 inbound rule when finished. The setup is designed for repeat execution; it has not been live-tested on EC2. The website intentionally uses safe queries; automated exploitation and extraction commands are not included.
