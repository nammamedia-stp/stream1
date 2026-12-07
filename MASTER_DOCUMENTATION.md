# StreamPulse Master Technical Documentation

This consolidated manual aligns 100% with the source-verified individual documentation files (`README.md`, `ARCHITECTURE.md`, `INSTALLATION.md`, `DEPLOYMENT.md`, `DATABASE.md`, `API_DOCUMENTATION.md`, `USER_GUIDE.md`, `MAINTENANCE.md`, `TROUBLESHOOTING.md`, `SECURITY.md`, and `DOCUMENTATION_AUDIT.md`).

---

## 1. Platform Overview & Verified Technology Stack

**StreamPulse** is a live RTMP ingest management, multi-bitrate HLS transcoding, and Raspberry Pi digital signage control platform designed for **Ubuntu 24.04 LTS**.

| Layer | Verified Implementation |
|---|---|
| **Frontend SPA** | React (`^19.2.4` in `package.json`), TypeScript (`~5.8.2`), Vite (`^6.2.0`), Lucide Icons (`^0.563.0`), Tailwind CSS (CDN), `hls.js@1.5.8` (CDN), `dashjs@4.7.1` (CDN) |
| **Backend Server** | Node.js 20+, Express (`^5.2.1`), `ws` (`^8.23.1`), `jsonwebtoken` (`^9.0.3`), `bcryptjs` (`^3.0.3`), bundled via `esbuild` -> `dist/server.cjs`, hardcoded port **`3000`** |
| **Database** | PostgreSQL (`postgres:16-alpine` in Docker Compose; `pg ^8.22.0`) with 10 tables, OR explicit `./data/db.json` when `STORAGE_MODE=json` |
| **Media Engine** | Nginx + `libnginx-mod-rtmp`, FFmpeg (`libx264` + `-c:a copy` -> HLS `.m3u8` + `.ts`), OBS Studio (`rtmp://<HOST>:1935/ingest`) |
| **Container Runtime** | Ubuntu 24.04 (`vps-deployment/Dockerfile`), 3 Compose services (`streampulse`, `postgres_db`, `certbot`) |
| **Raspberry Pi Kiosk** | Wayland Chromium (`--ozone-platform=wayland --kiosk`) running `file:///opt/streampulse/logo/player.html`, `streampulse-universal-installer/` (v`2.4.1`) |
| **Optional AI** | `@google/genai` (`^1.40.0`, `gemini-3.5-flash` server-side routes when `AI_ENABLED=true`) |

---

## 2. Verified Repository File Tree

```text
/
├── App.tsx, index.tsx, index.html, index.css, types.ts
├── server.ts                       # Authoritative Express + WebSocket server (PORT=3000 hardcoded)
├── package.json, vite.config.ts, tsconfig.json, .env.example, metadata.json
├── streampulse-agent.py            # Lightweight Linux device pairing & telemetry agent
├── components/                     # AdminProfile, AuditLogs, BackupRecovery, CopyButton,
│                                   # DashboardHeader, DeploymentGuide, DeviceManager, RaspberryPlayer,
│                                   # SettingsPage, SetupWizard, StreamPlayer, StreamTestHub,
│                                   # ToastContainer, UserProfile
├── server/
│   ├── db.ts                       # STORAGE_MODE ('postgres'|'json'), 60-retry pool, 10 tables
│   ├── backupSystem.ts             # .spb tar/gzip backup & scheduler engine
│   ├── rpiPlayerSystem.ts          # RPi config & script delivery
│   └── rpiUniversalTemplates.ts    # Embedded RPi fallback templates (used inside Docker)
├── services/geminiService.ts
├── utils/ (clipboard.ts, toast.ts)
├── scripts/sync-installer.js
├── streampulse-universal-installer/ (VERSION=2.4.1, full-install.sh, bin/, config/, logo/, systemd/, ...)
└── vps-deployment/
    ├── Dockerfile                  # node:20-alpine builder -> ubuntu:24.04 runtime
    ├── docker-compose.yml          # 3 services: streampulse, postgres_db, certbot
    ├── entrypoint.sh               # Starts nginx -c /etc/nginx/nginx.conf + exec npm run start
    ├── install.sh                  # Automated Docker Compose VPS installer (NOT native)
    ├── nginx.conf, nginx-rtmp.conf # Checked-in RTMP/HTTP configs
    ├── transcode.sh                # FFmpeg HLS ABR transcoder (libx264 + -c:a copy)
    ├── schema.sql                  # Legacy 2-table seed (users, streams)
    └── backup.sh, restore.sh, update.sh, repair.sh, uninstall.sh
```

---

## 3. System Architecture & Streaming Pipeline

### Docker Compose Topology (`vps-deployment/docker-compose.yml`)

There are **3 unconditional services** (no Compose profiles):
1. **`streampulse` (`streampulse_manager`)**: Single `ubuntu:24.04` container running Nginx + `libnginx-mod-rtmp`, FFmpeg, and Express (`node dist/server.cjs` via `npm run start`). Exposes `1935:1935`, `80:80`, `443:443`, `127.0.0.1:3000:3000`. Mounts `hls_storage:/var/www/hls`, `certbot_conf:/etc/letsencrypt`, `certbot_www:/var/www/certbot`, `../data:/app/data`, and `../backups:/app/backups`, loading `../.env` via `env_file`. *(Note: does NOT copy `streampulse-universal-installer/` into the image; uses embedded templates.)*
2. **`postgres_db` (`streampulse_db`)**: `postgres:16-alpine` bound to `127.0.0.1:5432:5432` with volume `postgres_data:/var/lib/postgresql/data` and `pg_isready` healthcheck.
3. **`certbot` (`streampulse_certbot`)**: `certbot/certbot` (`restart: always`) running a 12-hour `certbot renew` loop.

### Verified RTMP-to-HLS Workflow

```text
OBS Studio -> rtmp://<HOST>:1935/ingest/<stream_key>
  └─ Nginx RTMP (application ingest)
       ├─ on_publish       -> POST http://127.0.0.1:3000/api/rtmp/publish
       ├─ on_publish_done  -> POST http://127.0.0.1:3000/api/rtmp/publish_done
       ├─ push             -> rtmp://127.0.0.1/live
       └─ exec_publish     -> /usr/local/bin/transcode.sh $name
                                └─ Fetches GET http://127.0.0.1:3000/api/rtmp/transcode-config/${KEY}
                                └─ Reads rtmp://127.0.0.1:1935/live/${KEY}
                                └─ Outputs HLS ONLY -> /var/www/hls/${KEY}/master.m3u8 + %v/index.m3u8
```

- **OBS Ingest Rule:** Always publish to **`/ingest`** (never `/live`).
- **Transcoder Reality:** `transcode.sh` outputs **HLS only** using **`libx264`** (`main`, `4.1`, `yuv420p`) and **`-c:a copy`**. It produces **no MPEG-DASH (`.mpd`)** and ignores UI fields for H.265/AV1, `isOriginal`, and `audioNormalize` (`loudnorm`). Checked-in `nginx.conf` defines no `/dash/` location.

### Runtime Endpoint Resolution (`resolveRuntimeEndpoint`)

Supports `deploymentMode` values `'auto'`, `'lan'`, `'public'`, and `'domain'`, plus override headers `x-deployment-mode`, `x-custom-domain`, and `x-manual-ip`.

---

## 4. Environment Variables & Database Architecture (`server/db.ts`)

### Valid `STORAGE_MODE` & Environment Variables

- **`STORAGE_MODE`**: Strictly **`'postgres'`** (default) or **`'json'`**. Any other value (such as `'auto'`) throws a fatal error on startup.
- **Required in `postgres` mode:** `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` (`DB_PORT` defaults to `'5432'`). Retries up to **60 attempts** with exponential backoff before throwing fatally.
- **Security & Auth:** `JWT_SECRET` (fallback `'streampulse_default_secret_key_98451023'`), `ADMIN_USERNAME` (`'admin'`), `ADMIN_PASSWORD` (`'admin123'` initial seed fallback only; rotated passwords persist across restarts), `ADMIN_PASSWORD_RESET` (`'false'` in `install.sh`, `'true'` only for manual recovery).
- **Network & AI:** `NODE_ENV`, `PUBLIC_HOST`, `PUBLIC_IP`, `DOMAIN_NAME`/`DOMAIN`/`SERVER_DOMAIN`, `DEPLOYMENT_MODE`, `IS_LOCAL_ENV`, `AI_ENABLED`, `GEMINI_API_KEY`.
- **Ignored Vars:** `PORT` (hardcoded `3000`), `DB_FALLBACK`, `DATABASE_URL`, `DATABASE_SSL`, `DISABLE_DB`.

### 10 PostgreSQL Tables (`server/db.ts`)

1. `users` (`id SERIAL PK`, `username`, `password_hash`, `role`, `created_at`, `status`, `assigned_stream_id`, `login_history`, `display_name`; drops legacy `email`; forced resets stored in `./data/forced_resets.json`)
2. `streams` (`id VARCHAR(50) PK`, `user_id INTEGER FK -> users(id) ON DELETE CASCADE`, `stream_key UNIQUE`, `channel_id`, status, video/audio metadata, `profiles_json`)
3. `devices` (`id PK`, `token`, `pairing_code`, `paired`, `online_status`, `screenshot_url`, `screenshot_time`, `client_version`, `player_version`, hardware telemetry)
4. `device_groups` (`id PK`, `name`, `description`)
5. `device_group_members` (`group_id FK`, `device_id FK`, composite PK)
6. `playback_history` (`id PK`, `device_id FK`, `stream_id`, `stream_url`, `action`, `timestamp`)
7. `device_logs` (`id PK`, `device_id FK`, `level`, `message`, `timestamp`)
8. `device_schedules` (`id PK`, `device_id FK`, `group_id FK`, `time`, `action`, `stream_id`, `stream_url`, `enabled`)
9. `app_settings` (`key VARCHAR(100) PK`, `value TEXT NOT NULL`, `updated_at`; keys: `server_settings`, `dashboard_preferences`, `audit_retention_days`, `backup_schedule_frequency`, `backup_retention_count`, `backup_last_run`, `backup_next_run`)
10. `audit_logs` (`id PK`, `timestamp`, `username`, `user_role`, `action`, `module`, `ip_address`, `user_agent`, `result`, `details`, plus 5 indexes on `timestamp`, `username`, `module`, `action`, `result`)

---

## 5. Installation Paths (Separated Strictly)

1. **Automated Docker Compose (`sudo bash vps-deployment/install.sh`):** Installs Docker Engine + Compose, UFW (`22, 80, 443, 1935`), Fail2Ban, `.env` (`chmod 600` with randomized secrets + `vps-deployment/.env` symlink), Nginx RTMP (`on_publish`/`on_publish_done`/`exec_publish`/`no-cache` HLS), and runs `docker compose --env-file ../.env up -d`.
2. **Manual Docker Compose:** Create root `.env` (`chmod 600`), link `vps-deployment/.env -> ../.env`, and run `docker compose --env-file ../.env up -d --build`.
3. **Manual Native Ubuntu 24.04 Host:** Install Node.js 20, PostgreSQL 16, Nginx + `libnginx-mod-rtmp`, FFmpeg; configure `.env` (`STORAGE_MODE=postgres`, all `DB_*` vars); run `npm ci && npm run build`; copy `vps-deployment/nginx.conf` and `transcode.sh`; run `node dist/server.cjs` via `systemd`.

Verification check: `curl -s http://127.0.0.1:3000/api/health` returns `{"status":"ok"}`.

---

## 6. Operations, Maintenance & Raspberry Pi Summary

- **Docker Compose Service Names:** Use `streampulse`, `postgres_db`, and `certbot` (`streampulse_manager`, `streampulse_db`, `streampulse_certbot`).
- **Backups:** Use **Backup & Recovery** (`/api/admin/backups`, `/api/admin/backup/now`, `/api/admin/backup/restore`) or direct `docker exec streampulse_db pg_dump ...`. Do not rely on `SettingsPage.tsx`'s legacy `/api/backup/db` UI buttons.
- **Raspberry Pi Fleet:** Provision via `curl -fsSL http://<HOST>/api/rpi-player/universal-install | sudo bash -s -- --channel channel1 --server http://<HOST>`, update via `/opt/streampulse/bin/streampulse-update.sh`, and validate via `/opt/streampulse/bin/validate.sh`.

---

## 7. Known Codebase Bugs, Risks & Mandatory Production Mitigations

Full remediation details live in [PRODUCTION_FIX_REPORT.md](./PRODUCTION_FIX_REPORT.md), [DOCUMENTATION_AUDIT.md](./DOCUMENTATION_AUDIT.md), and [SECURITY.md](./SECURITY.md). Summary:

1. **REMEDIATED Critical Blockers (see `PRODUCTION_FIX_REPORT.md`):**
   - `POST /api/setup/complete` now locks (`403`) once completed, protects pre-setup rotated systems (`401`/`403`), and updates admins in-place.
   - `server/db.ts` preserves rotated admin password hashes across restarts even when `ADMIN_PASSWORD` is unset.
   - `vps-deployment/install.sh` preserves `on_publish` / `on_publish_done` / `exec_publish` / `no-cache` HLS, omits `3000/tcp` from UFW, and writes `0600` `.env` without baking secrets into YAML.
   - `vps-deployment/docker-compose.yml` mounts `../data` & `../backups`, loads `../.env`, binds `3000` & `5432` to `127.0.0.1`, and sets `restart: always` on `certbot`.
   - `backup.sh`, `restore.sh`, `update.sh`, `repair.sh` target `streampulse_db` with `.env` credentials; `uninstall.sh` / `restore.sh` block non-interactive confirmation bypasses; runtime `npm audit --omit=dev` reports **0 vulnerabilities**.
2. **Remaining Hardening Notes:** Restrict `/api/rtmp/*`, `/stat`, and `/api/devices/:id/screenshot` in Nginx; enforce `currentPassword` on `POST /api/settings/security/update` in future code updates; bundle CDN assets (`tailwindcss`, `hls.js`, `dashjs`) locally for air-gapped networks.
