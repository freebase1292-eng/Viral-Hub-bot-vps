# ⚡ NexusBot VPS Edition

High-performance Telegram bot + web admin panel optimized for a single VPS.
**No domain, no SSL, and no DNS required.**

The bot uses SQLite in WAL mode for fast local storage, long-polling for Telegram updates, and an embedded Flask admin panel. It is designed for simple, low-maintenance deployments while still being safe to expose on a private/VPS network.

---

## Features

- **Zero-domain mode** — long-polling bot; open the panel at `http://YOUR_VPS_IP:8000/admin`.
- **SQLite WAL storage** — no Firebase, no external database, no network round-trips.
- **General + demo content** — keep onboarding content separate from the demo sequence.
- **Rich content support** — text, image, video, animation/GIF, sticker, voice, audio, video note, document, link, APK.
- **APK manager** — upload a new APK by file ID, auto-increment versions, archive old builds, and broadcast updates.
- **Broadcast engine** — text/media broadcasts with APK buttons, link buttons, live progress, retries, and banned-user filtering.
- **Admin panel** — users, content, APK, broadcasts, settings, sub-admins, CSRF protection, and login throttling.
- **Sub-admins** — hashed passwords, super-admin-only admin management, and Telegram access.
- **Maintenance mode + banned-user blocking**.
- **High-load ready** — concurrent update processing, background media delivery, a global Telegram rate limiter, and automatic pruning of users who blocked the bot.

---

## Quickstart (Ubuntu VPS)

### 1. Install system packages

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y python3 python3-pip python3-venv git openssl nano
```

### 2. Clone and install

```bash
sudo mkdir -p /opt/nexusbot-vps
sudo chown "$(id -u):$(id -g)" /opt/nexusbot-vps
git clone https://github.com/freebase1292-eng/Viral-Hub-bot-vps.git /opt/nexusbot-vps
cd /opt/nexusbot-vps

python3 -m venv venv
source venv/bin/activate
python3 -m pip install --upgrade pip
pip install -r requirements.txt
```

> `git clone` needs `/opt/nexusbot-vps` to be empty. If you are re-running this on an existing install, use `cd /opt/nexusbot-vps && git pull` instead.

### 3. Create the `.env` file

Copy the example and fill in your own values. **Never commit `.env`.**

```bash
cd /opt/nexusbot-vps
cp .env.example .env
nano .env
```

Generate strong secrets:

```bash
openssl rand -base64 32   # ADMIN_SECRET
openssl rand -hex 32      # SECRET_KEY
```

Your `.env` should look like:

```dotenv
BOT_TOKEN=123456789:your-real-bot-token
ADMIN_TELEGRAM_ID=123456789
ADMIN_USERNAME=admin
ADMIN_SECRET=<output of openssl rand -base64 32>
SECRET_KEY=<output of openssl rand -hex 32>
PORT=8000
COOKIE_SECURE=false
ENABLE_JOIN_ALERTS=true
```

`BOT_TOKEN` must be replaced with the token from [@BotFather](https://t.me/BotFather). `ADMIN_TELEGRAM_ID` is your numeric Telegram user ID (for example, get it from [@userinfobot](https://t.me/userinfobot)).

`COOKIE_SECURE=false` is required when accessing the panel over plain HTTP on an IP address. Set it to `true` only behind HTTPS.

### 4. Start the service

The included unit file expects a dedicated `nexusbot` user:

```bash
cd /opt/nexusbot-vps

if ! id -u nexusbot >/dev/null 2>&1; then
    sudo useradd --system --user-group --home /opt/nexusbot-vps --shell /usr/sbin/nologin nexusbot
fi

sudo chown -R nexusbot:nexusbot /opt/nexusbot-vps
sudo chmod 600 /opt/nexusbot-vps/.env

sudo cp nexusbot.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now nexusbot
sudo systemctl status nexusbot --no-pager
```

Open `http://YOUR_VPS_IP:8000/admin` and log in with `ADMIN_USERNAME` / `ADMIN_SECRET`.

Check the health endpoint and logs:

```bash
curl http://127.0.0.1:8000/health
sudo journalctl -u nexusbot -f
```

> If you prefer to run as your own user, edit `User=` and `Group=` in `nexusbot.service` and make sure that user owns `/opt/nexusbot-vps`.

### Updating an existing install

```bash
cd /opt/nexusbot-vps
sudo systemctl stop nexusbot
sudo -u nexusbot git pull --ff-only
sudo -u nexusbot venv/bin/pip install -r requirements.txt
sudo systemctl start nexusbot
curl http://127.0.0.1:8000/health
```

If `nexusbot.service` itself changed, also run:

```bash
sudo cp /opt/nexusbot-vps/nexusbot.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl restart nexusbot
```

---

## Optional: Nginx + HTTPS

The panel works directly on port 8000, but a reverse proxy is recommended if you have a domain.

1. Install Nginx and Certbot:

```bash
sudo apt install -y nginx certbot python3-certbot-nginx
```

2. Replace `yourbotdomain.com` in `nginx.conf` with your real domain, then install it:

```bash
cd /opt/nexusbot-vps
sudo cp nginx.conf /etc/nginx/sites-available/nexusbot
sudo ln -sf /etc/nginx/sites-available/nexusbot /etc/nginx/sites-enabled/nexusbot
sudo nginx -t
sudo systemctl reload nginx
```

3. Request a certificate (replace the domain with your own):

```bash
sudo certbot --nginx -d yourbotdomain.com
```

4. Set `COOKIE_SECURE=true` in `.env`, then restart the service:

```bash
sudo systemctl restart nexusbot
```

---

## Firewall

If you access the panel directly by IP, allow only your admin IP. Replace `YOUR_ADMIN_IP` with your real IP:

```bash
sudo apt install -y ufw
sudo ufw allow OpenSSH
sudo ufw allow from YOUR_ADMIN_IP to any port 8000 proto tcp
sudo ufw enable
```

If you use Nginx, allow HTTP/HTTPS instead and keep port 8000 blocked externally:

```bash
sudo ufw allow 'Nginx Full'
```

---

## One-time Firebase migration (optional)

The old Firebase importer is still available, but it now requires credentials from the environment. Run it as the `nexusbot` service user so it can write the SQLite database:

```bash
sudo systemctl stop nexusbot

sudo -u nexusbot bash -c 'cd /opt/nexusbot-vps && \
    FIREBASE_URL="https://your-project-default-rtdb.firebaseio.com" \
    FIREBASE_SECRET="your-firebase-database-secret" \
    venv/bin/python migrate_firebase.py'

sudo systemctl start nexusbot
```

Remove the Firebase secret from your shell/history after migrating. The bot itself no longer uses Firebase.

---

## Admin panel notes

- **Content Manager** — add/edit general and demo content, links, documents, GIFs, stickers, and APKs.
- **Demo toggle** — turning demo off hides only demo content; general onboarding content still works.
- **Broadcast** — the Telegram admin panel supports multi-media sequences, direct APK sending, APK buttons, and link buttons.
- **Sub-admins** — created from the web panel or by forwarding a user to the bot. Passwords are hashed with Werkzeug.
- **CSRF** — all admin POST forms include a token automatically.
- **Login throttling** — repeated failures are temporarily blocked per IP.

---

## Security checklist

- [ ] Rotate any bot token, admin password, `SECRET_KEY`, or Firebase secret that was ever committed to git.
- [ ] Keep `.env` out of git (`.gitignore` already covers it).
- [ ] Use a long random `ADMIN_SECRET` and `SECRET_KEY`.
- [ ] Run the service as a non-root user.
- [ ] Restrict port 8000 to your own IP, or put the panel behind HTTPS.
- [ ] Remove old secrets from git history if they were previously pushed (BFG Repo-Cleaner or `git filter-repo`).

---

## Local development / testing

Create a separate development clone so you do not overwrite the production `.env` or database:

```bash
git clone https://github.com/freebase1292-eng/Viral-Hub-bot-vps.git nexusbot-dev
cd nexusbot-dev

python3 -m venv venv
source venv/bin/activate
pip install -r requirements-dev.txt

cp .env.example .env
export NEXUSBOT_SKIP_BOT=1
export PORT=8001   # avoid clashing with the production service on port 8000
python3 main.py
```

The development panel runs at `http://127.0.0.1:8001/admin`.

Useful checks (the dev dependencies include `pyflakes`):

```bash
source venv/bin/activate
python3 -m py_compile *.py
python3 -m pyflakes *.py
```

---

## Project layout

| File | Purpose |
| --- | --- |
| `main.py` | Flask admin panel, webhook/polling startup, CSRF, auth |
| `bot.py` | Telegram handlers, content delivery, admin bot panel |
| `db.py` | SQLite models, query layer, sessions, migrations |
| `broadcast.py` | Background broadcast worker |
| `templates.py` | Embedded Jinja templates (zero-folder deploy) |
| `nexusbot.service` | systemd unit |
| `nginx.conf` | Optional reverse-proxy config |
| `requirements.txt` | Production Python dependencies |
| `requirements-dev.txt` | Production dependencies plus `pyflakes` |
| `migrate_firebase.py` | Optional one-time Firebase importer |
