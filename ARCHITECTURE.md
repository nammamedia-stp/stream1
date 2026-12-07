# StreamPulse System Architecture

This document describes the verified runtime architecture of **StreamPulse** based on `server.ts`, `server/*.ts`, `vps-deployment/*`, `components/*`, and `streampulse-universal-installer/*`.

---

## 1. High-Level Deployment Topology

In production Docker deployments (`vps-deployment/docker-compose.yml`), **all application components (Node.js backend, compiled React frontend, Nginx HTTP reverse proxy, Nginx RTMP module, and FFmpeg)** run inside **a single Ubuntu 24.04 container (`streampulse` / `streampulse_manager`)**, paired with a PostgreSQL 16 database container (`postgres_db` / `streampulse_db`) and a Certbot renewal container (`certbot` / `streampulse_certbot`).

```text
+-----------------------------------------------------------------------------------+
| Ubuntu 24.04 VPS Host                                                             |
| Ports exposed by Compose: 80, 443, 1935, 3000, 5432                               |
|                                                                                   |
|  +-----------------------------------------------------------------------------+  |
|  | Container: streampulse_manager (Service: streampulse, ubuntu:24.04)         |  |
|  |                                                                             |  |
|  |  [Nginx HTTP :80/:443] ----proxy_pass----> [Express + Vite SPA :3000]       |  |
|  |         |                                     (node dist/server.cjs)        |  |
|  |         |-- /hls/*  --> /var/www/hls/              |                        |  |
|  |         |-- /stat   --> RTMP XML stats             |-- /api/rtmp/publish    |  |
|  |                                                    |-- /api/stream/active   |  |
|  |  [Nginx RTMP :1935]                                                         |  |
|  |    application ingest:                                                      |  |
|  |      |-- on_publish / on_publish_done ---> http://127.0.0.1:3000/api/rtmp/* |  |
|  |      |-- push rtmp://127.0.0.1/live                                         |  |
|  |      '-- exec_publish ---> /usr/local/bin/transcode.sh $name (FFmpeg)       |  |
|  |                                    |                                        |  |
|  |                                    v                                        |  |
|  |                            /var/www/hls/<stream_key>/                       |  |
|  |                              ├── master.m3u8                                |  |
|  |                              └── <profile>/index.m3u8 + file%05d.ts         |  |
|  +------------------------------------|---------------------------|------------+  |
|                                       |                           |               |
|                     Named Volume: hls_storage                     | TCP :5432     |
|                                                                   v               |
|  +---------------------------------------------+   +---------------------------+  |
|  | Container: streampulse_certbot (certbot)    |   | Container: streampulse_db |  |
|  | Volumes: certbot_conf, certbot_www          |   | (Service: postgres_db)    |  |
|  +---------------------------------------------+   | Image: postgres:16-alpine |  |
|                                                    | Volume: postgres_data     |  |
|                                                    +---------------------------+  |
+-----------------------------------------------------------------------------------+
```

---

## 2. Container & Build Architecture (`vps-deployment/`)

1. **Stage 1 (`frontend-builder`, `node:20-alpine`):**
   - Copies `package*.json`, runs `npm ci`, copies source, and runs `npm run build`.
   - `npm run build` executes:
     - `vite build` -> static React SPA in `/app/dist/`
     - `esbuild server.ts --bundle --platform=node --format=cjs --packages=external --sourcemap --outfile=dist/server.cjs`
2. **Stage 2 (`ubuntu:24.04` final image):**
   - Installs `nginx`, `libnginx-mod-rtmp`, `ffmpeg`, `nodejs` (20.x), `curl`, `git`, `build-essential`.
   - Copies `package*.json` (`npm ci --only=production`), `/app/dist`, `/app/data`, `vps-deployment/nginx.conf` -> `/etc/nginx/nginx.conf`, `vps-deployment/nginx-rtmp.conf` -> `/etc/nginx/nginx-rtmp.conf`, `vps-deployment/transcode.sh` -> `/usr/local/bin/transcode.sh`, and `vps-deployment/entrypoint.sh` -> `/app/entrypoint.sh`.
   - **Important:** `vps-deployment/Dockerfile` does **not** copy `streampulse-universal-installer/` into `/app`, and does **not** install Docker CLI inside the container. When running inside Docker, `server/rpiPlayerSystem.ts` generates Raspberry Pi assets from embedded templates (`server/rpiUniversalTemplates.ts`), and `GET /api/rpi-player/version` falls back to `'2.4.1'`.
3. **Runtime Entrypoint (`vps-deployment/entrypoint.sh`):**
   - Prepares `/var/www/hls` and `/var/log/nginx` permissions (`www-data`, `777`).
   - Launches `nginx -c /etc/nginx/nginx.conf` in the background.
   - Replaces shell process via `exec npm run start` (`node dist/server.cjs`), binding Express + WebSockets strictly to port **`3000`**.

---

## 3. RTMP Ingest & FFmpeg Transcoding Pipeline

### Checked-in RTMP Flow (`vps-deployment/nginx.conf` & `nginx-rtmp.conf`)

1. **OBS Studio / Encoder Publish:**
   - Publishes RTMP to `rtmp://<HOST>:1935/ingest/<stream_key>` (note: `application ingest`, **not** `/live`).
2. **Authentication & State Transition:**
   - Nginx invokes `on_publish http://127.0.0.1:3000/api/rtmp/publish` (`name=<stream_key>`).
   - `server.ts` verifies the stream key exists and is not `disabled`, transitions DB status to `live`, sets `start_time`, logs an audit entry, and emits a WebSocket update (`stream_status_changed`).
3. **Local Distribution & Transcoder Trigger:**
   - Nginx forwards the raw RTMP feed internally via `push rtmp://127.0.0.1/live;` (`application live` has no hooks to prevent circular triggers).
   - Nginx spawns `/usr/local/bin/transcode.sh $name` via `exec_publish`.
4. **FFmpeg Multi-Variant HLS Generation (`vps-deployment/transcode.sh`):**
   - Reads active stream profiles from `http://127.0.0.1:3000/api/rtmp/transcode-config/${STREAM_KEY}` (falling back to 1080p/720p/480p/360p if unavailable).
   - Pulls input from `rtmp://127.0.0.1:1935/live/${STREAM_KEY}`.
   - Outputs **HLS only** into `/var/www/hls/${STREAM_KEY}/` (`master.m3u8`, `%v/index.m3u8`, `%v/file%05d.ts`) with `hls_time 2`, `hls_list_size 6`, `delete_segments`.
5. **Stream Termination:**
   - On disconnect, Nginx calls `on_publish_done http://127.0.0.1:3000/api/rtmp/publish_done`, updating stream status to `offline`, resetting `viewers = 0`, and terminating the `exec_publish` FFmpeg child process (`exec_kill_signal term`).

### Verified Pipeline Limitations & Discrepancies

- **No MPEG-DASH Output:** `vps-deployment/transcode.sh` passes `-f hls` only and writes no `.mpd` manifest. Checked-in `vps-deployment/nginx.conf` defines no `/dash/` location. Although Express mounts `/dash` statically on `./data/hls` and the frontend (`StreamPlayer.tsx`, `StreamTestHub.tsx`) includes a DASH toggle (`dashjs@4.7.1`), DASH playback will fail (`404`) for standard Nginx-RTMP streams unless external DASH packaging is configured.
- **Codec & Audio Flag Handling in `transcode.sh`:** `transcode.sh` hardcodes `-c:v libx264 -profile:v main -level 4.1 -pix_fmt yuv420p` and `-c:a copy` across all variants. Per-stream UI fields for H.265/AV1, `isOriginal` passthrough, or `audioNormalize` (`loudnorm`) are stored in PostgreSQL and returned by `/api/rtmp/transcode-config/:key`, but ignored by `transcode.sh`.
- **`install.sh` Divergence:** Running `vps-deployment/install.sh` overwrites `vps-deployment/nginx.conf` with a template that omits `on_publish` / `on_publish_done` and uses `exec_push` + `localhost`. Always inspect and restore `application ingest` from checked-in `vps-deployment/nginx.conf`.

---

## 4. Backend & Database Layer

- **Monolithic Express Backend (`server.ts`):**
  - Serves REST endpoints under `/api/*`, static HLS fallback `/hls`, static DASH fallback `/dash`, WebSocket server (`ws` on same HTTP server, forwarding client `auth` JWT / `device_heartbeat` / `device_log` messages), and compiled Vite frontend (`dist/` in production, Vite middleware in dev).
  - Hardcodes `const PORT = 3000;` (`server.ts:21`).
  - Mounts CORS headers (`Access-Control-Allow-Origin: *`, `OPTIONS -> 204`) on `/api` so Raspberry Pi Chromium running from `file://` origin can poll `/api/stream/active`.
- **Database Engine (`server/db.ts`):**
  - Strictly enforces `STORAGE_MODE`: `'postgres'` (default) or `'json'`. Any other value throws an error at boot.
  - Retries PostgreSQL connections up to **60 attempts** with exponential backoff before failing fatally if `STORAGE_MODE=postgres`.
  - Automatically creates and migrates 10 tables and 5 `audit_logs` indexes on boot.
- **Subsystem Modules (`server/`):**
  - `server/backupSystem.ts`: Exports `.spb` archives (`tar.gz` of DB dump/JSON + `data/` + `server_settings.json` + optional configs) into `./backups/` and schedules automatic runs.
  - `server/rpiPlayerSystem.ts` & `server/rpiUniversalTemplates.ts`: Manage Raspberry Pi configuration (`./data/rpi_player_config.json`), serve universal installer bundles/scripts, and provide `/api/rpi-player/version` (`2.4.1`).

---

## 5. Runtime Endpoint Resolver (`resolveRuntimeEndpoint`)

Instead of hardcoding URLs in client code, `server.ts` dynamically computes RTMP ingest and HLS playback URLs per request using `resolveRuntimeEndpoint(req, settings)`:

- **Deployment Modes (`deploymentMode`):**
  - `'auto'` (default): Checks override headers -> `serverSettings` (`domain` / `manualIp`) -> request `Host` header -> public IP lookup -> local LAN IPv4 interface (`192.168.x` / `10.x` / `172.16-31.x`) -> `localhost`.
  - `'lan'`: Prefers non-loopback local LAN interface IP over public IP.
  - `'public'`: Uses `manualIp`, `PUBLIC_IP`, or detected public IP.
  - `'domain'`: Uses `customDomain` (`x-custom-domain` header, `serverSettings.domain`, or `DOMAIN_NAME` env var) with HTTPS when SSL is enabled.
- **Request Override Headers:**
  - `x-deployment-mode`
  - `x-custom-domain`
  - `x-manual-ip`

---

## 6. Frontend Dashboard & Raspberry Pi Kiosk Ecosystem

- **Web SPA (`App.tsx`, `components/*.tsx`):**
  - Views: Login / `SetupWizard`, Live Streams (`StreamPlayer`), Stream Test Hub (`StreamTestHub`), Device Manager (`DeviceManager`), Raspberry Pi Player Setup (`RaspberryPlayer`), Deployment Guide (`DeploymentGuide`), Backup & Recovery (`BackupRecovery`), Audit Logs (`AuditLogs`), Settings (`SettingsPage`), Profiles (`AdminProfile`, `UserProfile`).
  - Note: Frontend styling uses Tailwind CSS from `https://cdn.tailwindcss.com` (`index.html`) and loads `hls.js@1.5.8` / `dashjs@4.7.1` from `cdn.jsdelivr.net`.
- **Raspberry Pi Kiosk (`streampulse-universal-installer/` & `/opt/streampulse/`):**
  - Managed by systemd unit `streampulse-player.service` executing `/opt/streampulse/bin/streampulse-player.sh`.
  - Launches Chromium in Wayland kiosk mode (`--ozone-platform=wayland --kiosk`) pointing to `file:///opt/streampulse/logo/player.html`.
  - `player.html` runs an `OFFLINE` / `LIVE_CONNECTING` / `LIVE_PLAYING` state machine polling `GET <SERVER_URL>/api/stream/active?channel=<CHANNEL>`, displaying `/opt/streampulse/media/motion_logo.mp4` when offline and `HLS.js` when live.
  - Self-updates via `/opt/streampulse/bin/streampulse-update.sh` checking `GET /api/rpi-player/version`.
  - Python Linux telemetry agent (`streampulse-agent.py`) is also available at the repository root for lightweight headless Linux clients pairing via HTTP API.
