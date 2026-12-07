# StreamPulse — Final Ubuntu 24.04 VPS Deployment Verification & Runbook

**Date:** 2026-12-07  
**Baseline Reference:** `PRODUCTION_FIX_REPORT.md`  
**Execution Policy:** Zero source-code modifications; zero destructive commands; strict evidence-only reporting (`PASSED` / `FAILED` / `NOT TESTED`); zero credential/secret exposure.

---

## Environment Capability Notice

In the local workspace container used to author and pre-verify this report:
- **Available Tools:** `node`, `npm`, `nginx` (without `libnginx-mod-rtmp`), `ffmpeg`, local Express server on port `3000`.
- **Unavailable Tools / Infrastructure:** `docker`, `psql`, `ssh`, `ufw`, `certbot`, `systemctl`, a live Ubuntu 24.04 VPS host, and a live OBS Studio RTMP publisher.

Accordingly, all static/build/local HTTP+WebSocket verification checks executed in this workspace are recorded below with exact observed outputs as **`PASSED`**, while all remote Ubuntu 24.04 VPS, Docker container, PostgreSQL runtime, OBS RTMP-to-HLS, and VPS reboot tests are honestly classified as **`NOT TESTED`** alongside exact non-destructive commands to run on the target VPS.

---

## PHASE 1: Pre-Deployment Verification Checklist

Inspected directly against `PRODUCTION_FIX_REPORT.md`, `vps-deployment/docker-compose.yml`, `vps-deployment/Dockerfile`, `vps-deployment/nginx.conf`, `vps-deployment/install.sh`, `vps-deployment/transcode.sh`, `vps-deployment/entrypoint.sh`, `vps-deployment/backup.sh`, `vps-deployment/restore.sh`, `server.ts`, `server/db.ts`, and `package-lock.json`:

| Check Area | Pre-Deployment Requirement | Verified File / Configuration State | Status |
|---|---|---|---|
| **Docker Compose Config** | 3 services (`streampulse`, `postgres_db`, `certbot`), `restart: always` on all 3, healthcheck on `postgres_db`, no deprecated `version:` key | `vps-deployment/docker-compose.yml` defines all 3 services cleanly without `version:`; `certbot` has `restart: always`; `pg_isready` healthcheck uses `$${POSTGRES_USER}` / `$${POSTGRES_DB}` | **PASSED (Static)** |
| **Environment Variables** | `env_file: ../.env` loaded without hardcoded fallback secret overrides in YAML; `STORAGE_MODE=postgres` or `json`; `ADMIN_PASSWORD_RESET=false` | `docker-compose.yml` uses `env_file: ../.env`; `install.sh` generates `0600` `.env` + `vps-deployment/.env -> ../.env` symlink; no secrets echoed | **PASSED (Static)** |
| **Database Credentials & Lock** | Strong randomized `DB_PASSWORD` & `JWT_SECRET` in `.env`; admin password NOT reset on restart when `ADMIN_PASSWORD` is unset | `server/db.ts` preserves existing valid admin hashes across restarts in both PostgreSQL & JSON modes unless `ADMIN_PASSWORD_RESET=true` | **PASSED (Static + Isolated JSON)** |
| **Persistent Volumes** | `./data`, `./backups`, Postgres data, HLS cache, and Let's Encrypt certs persist across container rebuilds | `docker-compose.yml` mounts `../data:/app/data`, `../backups:/app/backups`, `postgres_data`, `hls_storage`, `certbot_conf`, `certbot_www` | **PASSED (Static)** |
| **RTMP Configuration** | `:1935` `application ingest` includes `on_publish`, `on_publish_done`, `push rtmp://127.0.0.1/live;`, `exec_publish /usr/local/bin/transcode.sh $name;` | Verified identical in `vps-deployment/nginx.conf` and both Domain/IP modes in `vps-deployment/install.sh`; `bash -n` exited `0` | **PASSED (Static)** |
| **Nginx HTTP & HLS Caching** | `/hls/` uses `root /var/www;`; `.m3u8` and `.ts`/`.m4s` disable caching (`no-cache, no-store, must-revalidate`, `etag off`, `if_modified_since off`) | Verified in `vps-deployment/nginx.conf` and `vps-deployment/install.sh` (`immutable` removed); CORS headers repeated in nested locations | **PASSED (Static)** |
| **Firewall & Port Bindings** | Only `22`, `80`, `443`, `1935` exposed publicly; `3000` and `5432` bound to `127.0.0.1` only | `docker-compose.yml` binds `127.0.0.1:3000:3000` and `127.0.0.1:5432:5432`; `install.sh` omits `ufw allow 3000/tcp` | **PASSED (Static)** |
| **Domain & SSL Configuration** | DNS `A` record resolves to VPS IP (Domain Mode); Certbot mounts shared volumes; Pi clients use `https://` if port 80 redirects `301` | Checked in `install.sh` + `docker-compose.yml`; live ACME issuance/renewal requires live VPS domain DNS | **NOT TESTED (Live)** |
| **Administrator Credentials** | `POST /api/setup/complete` locked (`403`) post-setup; in-place admin update preserves `users.id` & `streams`; `.env` perms `0600` | Verified live (`403` on port `3000`) and isolated `dist/server.cjs` (`200` first setup -> `403` lock -> `401` pre-setup guard) | **PASSED (JSON Runtime)** |
| **Backup & Restore Procedures** | `backup.sh` / `restore.sh` / `update.sh` / `repair.sh` target `streampulse_db` with `.env` DB creds; no non-TTY auto-confirm wipe | Verified via `bash -n` and isolated non-TTY abort tests (`exit 1` without `--yes` / `--confirm-uninstall`) | **PASSED (Guards/Syntax)** |
| **Runtime Dependencies** | `package-lock.json` locks patched `ws@8.23.1`, `proxy-addr@2.0.8`, `body-parser@2.4.0`, `qs@6.17.1`, `protobufjs@7.6.6` (`npm audit --omit=dev`: `0` vulns) | **Note:** Sandbox `node_modules` had stale `proxy-addr@2.0.7`/`body-parser@2.3.0`/`qs@6.15.3`/`protobufjs@7.6.4` while `package-lock.json` is patched; Docker uses `npm ci --only=production` (verify inside container in Phase 2) | **PASSED (Lockfile) / VERIFY IN CONTAINER** |

---

## PHASE 2: Non-Destructive Ubuntu 24.04 VPS Deployment Runbook

Execute these steps on the target Ubuntu 24.04 VPS without deleting existing `data/`, `backups/`, `.env`, or Docker volumes:

### Step 1: Connect to Ubuntu 24.04 VPS via SSH
```bash
ssh <ADMIN_USER>@<VPS_IP_OR_DOMAIN>
```

### Step 2: Back Up Existing Installation (Non-Destructive)
If an existing StreamPulse directory or running `streampulse_db` container already exists, snapshot everything first:
```bash
cd /opt/streampulse-src   # adjust if cloned elsewhere
TS=$(date +%Y%m%d_%H%M%S)
mkdir -p "/root/streampulse-predeploy-backup-$TS"
cp -a .env data backups vps-deployment "/root/streampulse-predeploy-backup-$TS/" 2>/dev/null || true
chmod 700 "/root/streampulse-predeploy-backup-$TS"

# If PostgreSQL container is already running, dump database cleanly using .env credentials
if docker ps --format '{{.Names}}' | grep -qx "streampulse_db"; then
  sudo bash vps-deployment/backup.sh
fi
```

### Step 3: Verify Docker & Docker Compose
```bash
docker --version
docker compose version
sudo systemctl is-active docker
```
*Expected:* Docker Engine active (`24+` / `26+`) and Docker Compose v2 plugin available.

### Step 4: Configure Production `.env` (Without Overwriting Existing Secrets)
```bash
cd /opt/streampulse-src
mkdir -p data backups

if [ ! -f .env ]; then
  umask 077
  cat <<EOF > .env
NODE_ENV=production
STORAGE_MODE=postgres
JWT_SECRET=$(openssl rand -hex 32)
DB_HOST=postgres_db
DB_PORT=5432
DB_USER=streampulse_admin
DB_PASSWORD=$(openssl rand -hex 24)
DB_NAME=streampulse
ADMIN_USERNAME=admin
ADMIN_PASSWORD=$(openssl rand -base64 18 | tr -dc 'a-zA-Z0-9' | head -c 16)
ADMIN_PASSWORD_RESET=false
AI_ENABLED=false
GEMINI_API_KEY=
EOF
fi
chmod 600 .env
ln -sf ../.env vps-deployment/.env
```
*(Or run `sudo bash vps-deployment/install.sh` on a fresh VPS, which configures UFW, Fail2Ban, `.env`, Nginx SSL/IP mode, and Compose automatically.)*

### Step 5: Validate Docker Compose Configuration
```bash
cd /opt/streampulse-src/vps-deployment
docker compose --env-file ../.env config >/dev/null && echo "Compose config valid"
```

### Step 6: Start / Update the Application (Preserving Data & Volumes)
```bash
cd /opt/streampulse-src/vps-deployment
docker compose --env-file ../.env up -d --build
```
*(Do **not** pass `-v` or `--renew-anon-volumes`.)*

### Step 7: Verify All Three Containers & Locked Runtime Dependencies
```bash
docker compose --env-file ../.env ps
docker exec streampulse_manager node -e '
for (const p of ["ws","proxy-addr","body-parser","qs","protobufjs"]) {
  console.log(p, require("/app/node_modules/"+p+"/package.json").version);
}'
```
*Expected:* `streampulse_manager` (`Up`), `streampulse_db` (`Up (healthy)`), `streampulse_certbot` (`Up`); installed package versions `ws 8.23.1`, `proxy-addr 2.0.8`, `body-parser 2.4.0`, `qs 6.17.1`, `protobufjs 7.6.6`.

### Step 8: Verify PostgreSQL Read-Only Connectivity & Schema
```bash
DB_USER=$(grep -E '^DB_USER=' ../.env | cut -d'=' -f2-)
DB_NAME=$(grep -E '^DB_NAME=' ../.env | cut -d'=' -f2-)
docker exec streampulse_db pg_isready -U "$DB_USER" -d "$DB_NAME"
docker exec streampulse_db psql -U "$DB_USER" -d "$DB_NAME" -c "\dt"
docker exec streampulse_db psql -U "$DB_USER" -d "$DB_NAME" -c "SELECT count(*) AS users FROM users; SELECT count(*) AS streams FROM streams;"
```

### Step 9: Verify Backend Health & Security Endpoints
```bash
curl -fsS http://127.0.0.1:3000/api/health
echo ""
curl -fsS http://127.0.0.1:3000/api/setup/status
echo ""
curl -s -o /dev/null -w "UNAUTH_STREAMS_HTTP:%{http_code}\n" http://127.0.0.1:3000/api/streams
```
*Expected:* `{"status":"ok"}`, `{"completed":true}` (after Setup Wizard completion; subsequent `POST /api/setup/complete` returns HTTP `403`), and `UNAUTH_STREAMS_HTTP:401`.

### Step 10: Verify Frontend Availability & Firewall Binding
```bash
curl -sS -o /dev/null -w "NGINX_HTTP:%{http_code}\n" http://127.0.0.1/
sudo ss -tulpn | grep -E ':80 |:443 |:1935 |:3000 |:5432 '
sudo ufw status verbose
```
*Expected:* `NGINX_HTTP:200` (or `301` in Domain HTTPS mode -> `200` on `https://<DOMAIN>/`), `:3000` and `:5432` bound only to `127.0.0.1`, UFW allowing only `22`, `80`, `443`, `1935`.

### Step 11: Verify Nginx RTMP & HLS No-Cache Configuration
```bash
docker exec streampulse_manager nginx -t
docker exec streampulse_manager grep -n -A 16 "application ingest" /etc/nginx/nginx.conf
docker exec streampulse_manager grep -n -A 25 "location /hls/" /etc/nginx/nginx.conf
```
*Expected:* `nginx: configuration file /etc/nginx/nginx.conf test is successful`; `application ingest` contains `on_publish`, `on_publish_done`, `push rtmp://127.0.0.1/live;`, and `exec_publish /usr/local/bin/transcode.sh $name;`; `/hls/` uses `root /var/www;` and `Cache-Control "no-cache, no-store, must-revalidate, max-age=0, s-maxage=0"`.

---

## PHASE 3: Live Streaming Verification Procedure (OBS -> HLS -> React Player)

1. **Create or Identify Test Stream in Dashboard:**
   - Open `http://<VPS_IP>/` (or `https://<DOMAIN>/`), log in as Admin, complete Setup Wizard if fresh, and create/select a test stream to copy its **Stream Key** (`<STREAM_KEY>`).
2. **Configure OBS Studio:**
   - **Settings -> Stream -> Service:** `Custom...`
   - **Server:** `rtmp://<VPS_IP_OR_DOMAIN>:1935/ingest` *(never `/live`)*
   - **Stream Key:** `<STREAM_KEY>`
   - **Settings -> Output:** Encoder `x264` or `NVENC H.264`, Keyframe Interval `2 s`, Audio `AAC 128 kbps / 48 kHz`.
3. **Start OBS Streaming & Observe Every Hop:**
   - Start streaming in OBS and verify OBS reports a stable green bitrate indicator.
   - Monitor Express RTMP webhook logs:
     ```bash
     docker compose --env-file ../.env logs --tail=50 -f streampulse
     ```
     *Verify:* `POST /api/rtmp/publish` receives `200 OK` and stream transitions to `LIVE`.
   - Verify FFmpeg transcoding process and logs:
     ```bash
     docker exec streampulse_manager ps aux | grep -E "ffmpeg|transcode.sh" | grep -v grep
     docker exec streampulse_manager tail -n 30 "/var/log/nginx/transcode_<STREAM_KEY>.log"
     ```
   - Verify HLS master playlist, variant playlists, and `.ts` segments + `no-cache` headers:
     ```bash
     docker exec streampulse_manager ls -la "/var/www/hls/<STREAM_KEY>/"
     curl -fsS "http://127.0.0.1/hls/<STREAM_KEY>/master.m3u8"
     curl -I "http://127.0.0.1/hls/<STREAM_KEY>/master.m3u8" | grep -iE "HTTP/|Cache-Control|Access-Control"
     # Check TS segment generation and incrementing sequence numbers over 4 seconds:
     curl -fsS "http://127.0.0.1/hls/<STREAM_KEY>/v0/index.m3u8"
     sleep 4
     curl -fsS "http://127.0.0.1/hls/<STREAM_KEY>/v0/index.m3u8"
     ```
   - Verify React Dashboard Player:
     - Stream status badge turns **`LIVE`**, video/audio play smoothly inside `StreamPlayer`, and browser DevTools Network tab shows `200 OK` on `.m3u8` and `.ts` requests with `Cache-Control: no-cache, no-store...`.

---

## PHASE 4: Recovery & Resilience Test Procedure

Execute in exact sequence during an approved test/maintenance window:

1. **Stop OBS Streaming:** Click **Stop Streaming** in OBS.
2. **Verify Offline Transition & HLS Cleanup:**
   - Observe Express logs for `/api/rtmp/publish_done`.
   - Confirm dashboard updates stream badge to **`OFFLINE`**.
   - Confirm `/var/www/hls/<STREAM_KEY>` is cleaned up:
     ```bash
     docker exec streampulse_manager ls -la "/var/www/hls/<STREAM_KEY>" 2>&1 || echo "HLS dir cleaned up"
     ```
3. **Restart OBS Streaming:** Click **Start Streaming** in OBS immediately (`rtmp://<VPS_HOST>:1935/ingest`).
4. **Verify Re-Live Transition & Fresh Segments:**
   - Confirm dashboard switches back to **`LIVE`** and `master.m3u8` + `file00001.ts` regenerate cleanly:
     ```bash
     curl -I "http://127.0.0.1/hls/<STREAM_KEY>/v0/file00001.ts" | grep -iE "HTTP/|Cache-Control"
     ```
5. **Verify Automatic Player Reconnection:** Keep the React Dashboard browser tab open across Steps 1–4 (do **not** refresh manually); verify `StreamPlayer` automatically reconnects and resumes live video without stale chunk errors.
6. **Restart Application Containers:**
   ```bash
   cd /opt/streampulse-src/vps-deployment
   docker compose --env-file ../.env restart
   docker compose --env-file ../.env ps
   ```
7. **Verify Database & Password Persistence After Restart:**
   - Log in with the rotated admin password (`POST /api/auth/login` -> `200 OK`) and confirm default `admin123` fails.
   - Verify stream list, user accounts, and `./data` / `./backups` files remain intact:
     ```bash
     DB_USER=$(grep -E '^DB_USER=' ../.env | cut -d'=' -f2-)
     DB_NAME=$(grep -E '^DB_NAME=' ../.env | cut -d'=' -f2-)
     docker exec streampulse_db psql -U "$DB_USER" -d "$DB_NAME" -c "SELECT count(*) AS users FROM users; SELECT count(*) AS streams FROM streams;"
     ```
8. **Reboot VPS (Approved Maintenance Window Only):**
   ```bash
   sudo reboot
   ```
9. **Verify Automatic Post-Reboot Recovery:** After ~60–90 seconds, reconnect via SSH and verify:
   ```bash
   cd /opt/streampulse-src/vps-deployment
   docker compose --env-file ../.env ps
   curl -fsS http://127.0.0.1:3000/api/health
   curl -sS -o /dev/null -w "FRONTEND_HTTP:%{http_code}\n" http://127.0.0.1/
   sudo ufw status
   ```
   *Expected:* All 3 containers (`streampulse_manager`, `streampulse_db`, `streampulse_certbot`) auto-started (`Up` / `healthy`), backend health returns `{"status":"ok"}`, frontend responds `200`, and UFW remains active.

---

## PHASE 5: Final Verification Results Matrix

| Phase | Test Item | Command / Check Executed | Observed Result | Classification |
|---|---|---|---|---|
| **Phase 1** | TypeScript compilation (`tsc --noEmit`) | `npm run lint` | Exited `0`, zero type errors | **PASSED** |
| **Phase 1** | Production frontend + backend bundle | `npm run build` | `dist/index.html`, `dist/assets/*`, `dist/server.cjs` (513.3 kb) built with exit `0` | **PASSED** |
| **Phase 1** | Production dependency audit | `npm audit --omit=dev` | `found 0 vulnerabilities`; `package-lock.json` locks `ws@8.23.1`, `proxy-addr@2.0.8`, `body-parser@2.4.0`, `qs@6.17.1`, `protobufjs@7.6.6` | **PASSED** |
| **Phase 1** | Shell script syntax across `vps-deployment/*.sh` | `bash -n vps-deployment/*.sh` | Exited `0` across all 7 scripts | **PASSED** |
| **Phase 1** | Local preview backend health, setup lock, auth & WS | `curl` + `ws` client on `127.0.0.1:3000` | `/api/health` -> `200`, `/api/setup/status` -> `200 {"completed":true}`, unauth `POST /api/setup/complete` -> `403`, unauth `/api/streams` -> `401`, `/` -> `200`, `/api/dashboard-ws` -> `open`, `/api/device-ws` -> `4001` | **PASSED** |
| **Phase 1** | Pre-deployment config inspection (Compose, Nginx, RTMP, `.env`, scripts) | Static inspection against `PRODUCTION_FIX_REPORT.md` & checked-in configs | Bind mounts, loopback ports, `restart: always`, RTMP callbacks, `no-cache` HLS, non-TTY script guards confirmed in source | **PASSED** |
| **Phase 2** | SSH connection & pre-deploy VPS backup | `ssh` + host backup commands | `ssh`, `docker`, `psql` absent in sandbox; no target VPS access | **NOT TESTED** |
| **Phase 2** | Live `docker compose --env-file ../.env config` & `up -d --build` | `docker compose --env-file ../.env ...` | Docker daemon unavailable in sandbox container | **NOT TESTED** |
| **Phase 2** | 3-container startup & installed `node_modules` check inside container | `docker compose ps` + `docker exec streampulse_manager node -e ...` | Docker unavailable in sandbox; **must verify `proxy-addr@2.0.8` etc. inside container** | **NOT TESTED** |
| **Phase 2** | Live PostgreSQL (`streampulse_db`) readiness & schema verification | `docker exec streampulse_db pg_isready / psql` | PostgreSQL / Docker unavailable in sandbox container | **NOT TESTED** |
| **Phase 2** | Live Nginx + `libnginx-mod-rtmp` syntax & UFW check on VPS | `docker exec streampulse_manager nginx -t` & `sudo ufw status` | Local container `nginx` lacks `libnginx-mod-rtmp`; `ufw` absent | **NOT TESTED** |
| **Phase 3** | Live OBS -> RTMP `/ingest` -> Nginx -> `/api/rtmp/publish` -> FFmpeg -> `.m3u8`/`.ts` -> React player | Live OBS stream + curl HLS + browser player check | No live OBS encoder or RTMP Nginx module in sandbox | **NOT TESTED** |
| **Phase 4** | OBS stop -> `OFFLINE` -> OBS restart -> `LIVE` -> player auto-reconnect | Live OBS cycle + DevTools + `curl` | Requires live Phase 3 stream on target VPS | **NOT TESTED** |
| **Phase 4** | Container restart & PostgreSQL/admin-password persistence | `docker compose restart` + login + `psql` row count | Docker/Postgres unavailable in sandbox (JSON mode verified earlier in isolated `/tmp` test) | **NOT TESTED** |
| **Phase 4** | VPS reboot & automatic recovery | `sudo reboot` + post-reboot `docker compose ps` + health curl | Requires live Ubuntu 24.04 VPS maintenance window | **NOT TESTED** |

---

## Remaining Issues & Pre-Cutover Notes

1. **Verify Container `node_modules` Versions After Docker Build (Observed Local Discrepancy):**  
   While `package-lock.json` cleanly locks `ws@8.23.1`, `proxy-addr@2.0.8`, `body-parser@2.4.0`, `qs@6.17.1`, and `protobufjs@7.6.6` (`npm audit --omit=dev` = `0` vulnerabilities), inspecting the sandbox container's local `node_modules` revealed `proxy-addr@2.0.7`, `body-parser@2.3.0`, `qs@6.15.3`, and `protobufjs@7.6.4` due to workspace container dependency caching. Because `vps-deployment/Dockerfile` runs `npm ci --only=production` from `package-lock.json`, the Docker image will install the patched lockfile versions cleanly—confirm with the `docker exec streampulse_manager node -e ...` check in Phase 2 Step 7, and always use `npm ci` (never `npm install`) on native host installs.
2. **Non-Blocker Hardening & Legacy UI Items (Carried from `PRODUCTION_FIX_REPORT.md`):**
   - Restrict `/api/rtmp/*`, `/stat`, and `/api/devices/:id/screenshot` externally at Nginx (`allow 127.0.0.1; deny all;` for RTMP/stats).
   - Keep `GEMINI_API_KEY` empty during `vite build` unless intentionally exposing it client-side (`vite.config.ts` build-time define).
   - Use **Backup & Recovery** (`/api/admin/backups/*`) or `vps-deployment/backup.sh` rather than `SettingsPage.tsx`'s legacy `/api/backup/db` buttons.
   - Dashboard styling/players use external CDNs (`cdn.tailwindcss.com`, `cdn.jsdelivr.net`), requiring client browser internet access.

---

## Final Go-Live Recommendation

**HOLD PUBLIC CUTOVER — COMPLETE REMOTE VPS PHASES 2, 3, AND 4 FIRST**

- **Build & Code Readiness:** **PASSED** (`tsc --noEmit`, `npm run build`, `npm audit --omit=dev` lockfile audit, `bash -n`, and local Express/WebSocket endpoints verified non-destructively without source modifications).
- **Live Infrastructure Readiness:** **NOT TESTED** (remote Ubuntu 24.04 VPS deployment, Docker Compose stack, `streampulse_db` PostgreSQL persistence, Nginx RTMP + FFmpeg transcoding, OBS stop/restart player auto-reconnection, and post-reboot service recovery have not yet been executed on a live VPS).

Execute Phases 2–4 on your Ubuntu 24.04 VPS using the commands above, confirm every `NOT TESTED` row transitions to **`PASSED`**, and confirm zero unexpected `4xx`/`5xx` or stale segment errors before routing production traffic or Raspberry Pi kiosks to the server.
