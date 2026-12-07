# StreamPulse Installation Guide (Ubuntu 24.04 LTS)

StreamPulse supports three distinct installation paths. **Choose ONE path and do not run host-level Nginx or PostgreSQL on the same ports (`80`, `443`, `1935`, `5432`) as Docker containers.**

- **Option A:** Automated Docker Compose Deployment (`vps-deployment/install.sh`) — *Recommended starting point for fresh VPS setups, with post-install verification notes*
- **Option B:** Manual Docker Compose Deployment
- **Option C:** Manual Native Ubuntu 24.04 Host Installation (`node dist/server.cjs` + systemd)

> **Important Fact Check:** `vps-deployment/install.sh` is a **Docker Compose VPS installer**, not a native host installer. No automated native Ubuntu host installer script exists in this repository.

---

## Prerequisites

- **OS:** Ubuntu 24.04 LTS (x86_64 recommended) with root or `sudo` access
- **Hardware:** 2+ vCPUs (4+ vCPUs recommended for multi-bitrate 1080p/720p/480p/360p FFmpeg transcoding), 2+ GB RAM, 20+ GB SSD
- **Firewall / Cloud Security Group Ports:**
  - `22/tcp` (SSH)
  - `80/tcp` (HTTP web UI, HLS, Let's Encrypt ACME)
  - `443/tcp` (HTTPS when SSL is enabled)
  - `1935/tcp` (RTMP ingest from OBS / encoders)
  - `3000/tcp` (**Keep blocked externally** — bound to `127.0.0.1:3000:3000` in Compose; proxied through Nginx on `80`/`443`)
  - `5432/tcp` (**Keep blocked externally** — bound to `127.0.0.1:5432:5432` in Compose)

---

## Option A: Automated Docker Compose Deployment (`vps-deployment/install.sh`)

`vps-deployment/install.sh` automates Ubuntu updates, UFW (`22, 80, 443, 1935`) & Fail2Ban hardening, Docker Engine + Compose plugin installation, port conflict checks, `.env` generation (`chmod 600` with randomized `JWT_SECRET`, `DB_PASSWORD`, and initial `ADMIN_PASSWORD`, plus `vps-deployment/.env` symlink), Nginx HTTP/HTTPS + RTMP configuration (`on_publish`, `on_publish_done`, `exec_publish`, `no-cache` HLS), optional standalone Let's Encrypt certificate provisioning, and `docker compose --env-file ../.env up -d`.

### Step 1: Clone Repository and Run Installer

```bash
sudo apt update && sudo apt install -y git curl
git clone <YOUR_REPOSITORY_URL> /opt/streampulse-src
cd /opt/streampulse-src
sudo bash vps-deployment/install.sh
```

During interactive prompts, select:
1. **IP / Public IP Mode** or **Domain Name Mode** (requires DNS `A` record pointing to the VPS IP before running Certbot).
2. Confirmation to stop conflicting host services (such as host Nginx or PostgreSQL) or remap Compose ports if conflicts exist.

### Step 2: Post-Install Verification Checklist

1. **Verify RTMP Hooks & HLS No-Cache Rules:**
   ```bash
   docker exec streampulse_manager grep -n -A 15 "application ingest" /etc/nginx/nginx.conf
   docker exec streampulse_manager nginx -t
   ```
   Confirm `on_publish http://127.0.0.1:3000/api/rtmp/publish;`, `on_publish_done http://127.0.0.1:3000/api/rtmp/publish_done;`, `push rtmp://127.0.0.1/live;`, and `exec_publish /usr/local/bin/transcode.sh $name;` are active.
2. **OBS Ingest URL:** Always publish OBS to **`rtmp://<HOST>:1935/ingest`** with your configured stream key.
3. **Persistent Host Directories:** `docker-compose.yml` mounts `../data:/app/data` and `../backups:/app/backups` alongside `hls_storage`, `postgres_data`, `certbot_conf`, and `certbot_www`.
4. **Initial Bootstrap Admin Credentials:** `install.sh` writes a randomized initial `ADMIN_PASSWORD` into `/opt/streampulse-src/.env` (`chmod 600`) with `ADMIN_PASSWORD_RESET=false`. Open `http://<YOUR_SERVER_IP>` (or `https://<YOUR_DOMAIN>`) immediately to complete the Setup Wizard and rotate credentials.

---

## Option B: Manual Docker Compose Deployment

Use this path when provisioning containers explicitly without running `install.sh`.

### Step 1: Install Docker Engine & Compose Plugin on Ubuntu 24.04

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### Step 2: Configure `.env` for Docker Compose

`vps-deployment/docker-compose.yml` loads `../.env` via `env_file` and binds `../data:/app/data`, `../backups:/app/backups`, `"127.0.0.1:3000:3000"`, and `"127.0.0.1:5432:5432"` by default.

1. Copy `.env.example` to `.env` in the repository root (`chmod 600 .env`) and set strong random `JWT_SECRET` (`openssl rand -hex 32`), `DB_PASSWORD`, and initial `ADMIN_PASSWORD` (with `DB_HOST=postgres_db` and `ADMIN_PASSWORD_RESET=false`).
2. Create a symlink or pass `--env-file ../.env` so Compose substitutes `${DB_NAME}`, `${DB_USER}`, and `${DB_PASSWORD}` into `postgres_db`:
   ```bash
   ln -sf ../.env /opt/streampulse-src/vps-deployment/.env
   ```

### Step 3: Build and Start the Stack

```bash
cd /opt/streampulse-src/vps-deployment
sudo docker compose --env-file ../.env up -d --build
sudo docker compose --env-file ../.env ps
```

Verify the 3 services start (`streampulse_manager`, `streampulse_db`, `streampulse_certbot`).

---

## Option C: Manual Native Ubuntu 24.04 Host Installation

Use this path to run Express directly on Ubuntu 24.04 via `systemd` without Docker.

### Step 1: Install System Packages (Node.js 20, PostgreSQL 16, Nginx + RTMP, FFmpeg)

```bash
sudo apt update
sudo apt install -y curl git build-essential ffmpeg nginx libnginx-mod-rtmp postgresql postgresql-contrib
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

### Step 2: Create PostgreSQL Database and User

```bash
sudo -u postgres psql <<'EOF'
CREATE USER streampulse_admin WITH PASSWORD 'YOUR_STRONG_DB_PASSWORD';
CREATE DATABASE streampulse OWNER streampulse_admin;
GRANT ALL PRIVILEGES ON DATABASE streampulse TO streampulse_admin;
EOF
```

### Step 3: Clone, Configure `.env`, and Build Production Artifacts

```bash
sudo mkdir -p /opt/streampulse-app /var/www/hls
sudo chown -R "$USER:$USER" /opt/streampulse-app
git clone <YOUR_REPOSITORY_URL> /opt/streampulse-app
cd /opt/streampulse-app
cp .env.example .env
```

Edit `/opt/streampulse-app/.env`:

```env
NODE_ENV=production
JWT_SECRET=<REPLACE_WITH_OPENSSL_RAND_HEX_32>

# Allowed values ONLY: 'postgres' or 'json' ('auto' throws a fatal error!)
STORAGE_MODE=postgres

# All 4 DB_* variables are strictly required when STORAGE_MODE=postgres
DB_HOST=127.0.0.1
DB_PORT=5432
DB_USER=streampulse_admin
DB_PASSWORD=YOUR_STRONG_DB_PASSWORD
DB_NAME=streampulse

ADMIN_USERNAME=admin
ADMIN_PASSWORD=REPLACE_WITH_STRONG_INITIAL_PASSWORD
ADMIN_PASSWORD_RESET=true

AI_ENABLED=false
GEMINI_API_KEY=
DOMAIN_NAME=
IS_LOCAL_ENV=false
```

> **Note:** `server.ts` hardcodes port **`3000`** (`PORT` env var is ignored).

Build the frontend and compiled backend (`dist/server.cjs`):

```bash
npm ci
npm run build
```

### Step 4: Configure Nginx + RTMP and Transcoder Script

```bash
sudo cp vps-deployment/nginx.conf /etc/nginx/nginx.conf
sudo cp vps-deployment/transcode.sh /usr/local/bin/transcode.sh
sudo chmod +x /usr/local/bin/transcode.sh
sudo chown -R www-data:www-data /var/www/hls
sudo chmod -R 755 /var/www/hls
sudo nginx -t && sudo systemctl restart nginx
```

### Step 5: Create `systemd` Service

Create `/etc/systemd/system/streampulse.service`:

```ini
[Unit]
Description=StreamPulse Express Backend & Dashboard
After=network.target postgresql.service

[Service]
Type=simple
WorkingDirectory=/opt/streampulse-app
EnvironmentFile=/opt/streampulse-app/.env
ExecStart=/usr/bin/node /opt/streampulse-app/dist/server.cjs
Restart=always
RestartSec=5
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now streampulse
sudo systemctl status streampulse
```

---

## Post-Installation Verification

1. **Check Backend Health Endpoint:**
   ```bash
   curl -s http://127.0.0.1:3000/api/health
   # Expected exact JSON output:
   # {"status":"ok"}
   ```
2. **Check Setup Status:**
   ```bash
   curl -s http://127.0.0.1:3000/api/setup/status
   # Expected: {"completed":false} on fresh install, {"completed":true} after wizard
   ```
3. **Verify Nginx Reverse Proxy & RTMP Listening:**
   ```bash
   curl -I http://127.0.0.1/
   ss -tulpn | grep -E ':80|:1935|:3000'
   ```
4. **Complete Setup Wizard Immediately:**
   Open `http://<YOUR_SERVER_IP>` (or `https://<YOUR_DOMAIN>`) and complete the Setup Wizard. Once completed, `POST /api/setup/complete` automatically locks and returns HTTP `403` on subsequent unauthenticated attempts.
