# StreamPulse — Live RTMP Ingest, Transcoding & Multi-Device Broadcast Platform

**StreamPulse** is a full-stack live video streaming management platform, adaptive bitrate HLS transcoder orchestrator, and Raspberry Pi digital signage / kiosk player controller built for **Ubuntu 24.04 LTS**.

---

## Core Capabilities

- **RTMP Ingest & HLS Transcoding Pipeline:** Accepts OBS Studio / hardware encoder RTMP streams on `rtmp://<HOST>:1935/ingest/<stream_key>` via Nginx + `libnginx-mod-rtmp`, triggers webhook lifecycle callbacks (`/api/rtmp/publish`, `/api/rtmp/publish_done`), and spawns `/usr/local/bin/transcode.sh` (FFmpeg `libx264` + `-c:a copy`) to generate multi-variant HLS playlists (`master.m3u8` and `<variant>/index.m3u8`).
- **Web Broadcast & Operations Console:** React + TypeScript + Vite SPA served by Express on port `3000` (proxied behind Nginx on `80`/`443`), featuring stream management, live preview (`HLS.js 1.5.8` CDN + `dashjs 4.7.1` CDN toggle), Stream Test Hub, Raspberry Pi provisioning, device fleet monitoring, scheduled `.spb` backups, audit logs, and optional Gemini AI integration (`@google/genai`).
- **Raspberry Pi Kiosk Signage Suite:** Automated installer and self-updater (`streampulse-universal-installer/`, v`2.4.1`) running headless Wayland Chromium (`file:///opt/streampulse/logo/player.html`) with offline motion-logo playback, continuous `/api/stream/active` discovery polling, ARM64 memory safeguards, and fast reconnect state machine.
- **Dual Storage Engine (`server/db.ts`):** Strict PostgreSQL (`pg`) storage mode by default (`STORAGE_MODE=postgres`) with 10 auto-migrated tables, or explicit standalone JSON file persistence (`STORAGE_MODE=json`).

---

## Technology Stack

| Layer | Technology (Verified in Repository) |
|---|---|
| **Frontend SPA** | React (`^19.2.4` in `package.json`), TypeScript (`~5.8.2`), Vite (`^6.2.0`), Lucide Icons (`^0.563.0`), Tailwind CSS (CDN), `hls.js@1.5.8` (CDN) |
| **Backend Server** | Node.js 20+, Express (`^5.2.1`), `ws` (`^8.21.0`), `jsonwebtoken` (`^9.0.3`), `bcryptjs` (`^3.0.3`), bundled via `esbuild` to `dist/server.cjs` |
| **Database** | PostgreSQL (`postgres:16-alpine` in Docker Compose; `pg ^8.22.0`), or JSON mode (`./data/database.json`) |
| **Media Ingest & Transcoding** | Nginx + `libnginx-mod-rtmp`, FFmpeg (`libx264`, HLS ABR segments), OBS Studio |
| **Containers & OS** | Ubuntu 24.04 LTS base image (`vps-deployment/Dockerfile`), Docker Compose (`streampulse`, `postgres_db`, `certbot`) |
| **Optional AI** | `@google/genai` (`^1.40.0`, `gemini-3.5-flash` server-side analysis/moderation routes) |

---

## Quick Start Options

> **Important:** StreamPulse supports **Docker Compose** (automated via `vps-deployment/install.sh` or manual) and **Native Ubuntu 24.04 Host** installations. Never run both Nginx/PostgreSQL services simultaneously on the same ports (`80`, `443`, `1935`, `5432`).

### Option 1: Docker Compose on Ubuntu 24.04 (Automated Installer)

```bash
git clone <YOUR_REPO_URL> /opt/streampulse-src
cd /opt/streampulse-src
sudo bash vps-deployment/install.sh
```

> **Critical Post-Install Verification:** `vps-deployment/install.sh` is a **Docker Compose installer** (not a native host installer). Note that its generated `nginx.conf` omits `on_publish` / `on_publish_done` callbacks and outputs `/live` in its summary banner. After running `install.sh`, verify or restore `application ingest` in `vps-deployment/nginx.conf` so callbacks and `rtmp://<HOST>:1935/ingest` operate properly. See [INSTALLATION.md](./INSTALLATION.md) and [DOCUMENTATION_AUDIT.md](./DOCUMENTATION_AUDIT.md).

### Option 2: Manual Native Node.js Build (Development / Native Host)

```bash
cp .env.example .env
# Edit .env: set STORAGE_MODE=postgres (with DB_* vars) or STORAGE_MODE=json, plus strong JWT_SECRET
npm ci
npm run build   # Builds Vite frontend (dist/) + esbuild backend bundle (dist/server.cjs)
npm run start   # Executes: node dist/server.cjs (listens on hardcoded port 3000)
```

For local development with hot TypeScript execution:

```bash
npm run dev     # Executes: tsx server.ts (port 3000)
```

---

## Documentation Index

| Document | Purpose |
|---|---|
| [MASTER_DOCUMENTATION.md](./MASTER_DOCUMENTATION.md) | Consolidated end-to-end engineering reference across the entire platform |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | System topology, Docker 3-service stack, RTMP-to-HLS pipeline, and RPi architecture |
| [INSTALLATION.md](./INSTALLATION.md) | Step-by-step Docker Compose (automated/manual) and Native Ubuntu 24.04 installation |
| [DEPLOYMENT.md](./DEPLOYMENT.md) | Production networking, `resolveRuntimeEndpoint()`, SSL/Certbot, and firewall hardening |
| [DATABASE.md](./DATABASE.md) | `STORAGE_MODE`, all 10 PostgreSQL tables, indexes, `app_settings` keys, and JSON state |
| [API_DOCUMENTATION.md](./API_DOCUMENTATION.md) | Complete REST API & WebSocket specification verified against `server.ts` |
| [USER_GUIDE.md](./USER_GUIDE.md) | Operator guide for OBS Studio (`/ingest`), live playback, devices, Pi setup, and backups |
| [MAINTENANCE.md](./MAINTENANCE.md) | Container operations, `.spb` backups/restores, updates, and script bug workarounds |
| [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) | Diagnostic playbooks for RTMP, FFmpeg, PostgreSQL, CORS, and Raspberry Pi issues |
| [SECURITY.md](./SECURITY.md) | Auth/RBAC model, hardcoded defaults, verified vulnerabilities, and hardening checklist |
| [DOCUMENTATION_AUDIT.md](./DOCUMENTATION_AUDIT.md) | Second-pass quality audit comparing all docs against verified source files |
