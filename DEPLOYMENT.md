# StreamPulse Deployment & Operations Guide

This guide covers production Docker Compose configuration, runtime endpoint resolution, SSL/TLS with Certbot, and firewall hardening for **Ubuntu 24.04 LTS**.

---

## 1. Production Docker Compose Stack (`vps-deployment/docker-compose.yml`)

The Compose stack defines **3 unconditional services** (there are no Compose profiles—all 3 start together on `docker compose up -d`):

| Service Name | Container Name | Base Image | Ports | Volumes |
|---|---|---|---|---|
| `streampulse` | `streampulse_manager` | Built from `vps-deployment/Dockerfile` (`node:20-alpine` builder -> `ubuntu:24.04` runtime) | `1935:1935`, `80:80`, `443:443`, `127.0.0.1:3000:3000` | `hls_storage:/var/www/hls`, `certbot_conf:/etc/letsencrypt`, `certbot_www:/var/www/certbot`, `../data:/app/data`, `../backups:/app/backups` |
| `postgres_db` | `streampulse_db` | `postgres:16-alpine` | `127.0.0.1:5432:5432` | `postgres_data:/var/lib/postgresql/data` |
| `certbot` | `streampulse_certbot` | `certbot/certbot` (`restart: always`) | — | `certbot_conf:/etc/letsencrypt`, `certbot_www:/var/www/certbot` |

### Docker Compose Configuration Notes (`vps-deployment/docker-compose.yml`)

1. **`.env` Integration & Interpolation:** `docker-compose.yml` loads `../.env` via `env_file` (`required: false`) and interpolates `${DB_NAME:-streampulse}`, `${DB_USER:-streampulse_admin}`, and `${DB_PASSWORD:-}` for `postgres_db`. Run Compose with `--env-file ../.env` (or maintain the `vps-deployment/.env -> ../.env` symlink created by `install.sh`) so variable substitution resolves `../.env` cleanly without writing secrets into YAML.
2. **Persistent `./data` and `./backups` Bind Mounts:** `streampulse` mounts `../data:/app/data` and `../backups:/app/backups` so `.spb` backups, `server_settings.json`, `forced_resets.json`, `rpi_player_config.json`, and uploaded media survive container recreations.
3. **Database Startup Synchronization:** `streampulse` uses `depends_on: postgres_db: condition: service_healthy` (`pg_isready -U $${POSTGRES_USER:-streampulse_admin} -d $${POSTGRES_DB:-streampulse}`), while `server/db.ts` retries connections up to **60 attempts** with exponential backoff.

---

## 2. Environment Variables Reference

Verified against `server.ts`, `server/db.ts`, `vite.config.ts`, and `.env.example`:

| Variable | Default / Accepted Values | Required? | Purpose |
|---|---|---|---|
| `NODE_ENV` | `production` / `development` | Recommended | Serves built SPA from `dist/` when `production`; mounts Vite dev server otherwise |
| `STORAGE_MODE` | `'postgres'` (default) or `'json'` **ONLY** | Recommended | Selects storage engine. Any other value (including `'auto'`) throws a fatal startup error |
| `DB_HOST` | *(none)* | **Yes** (`postgres` mode) | PostgreSQL host (`postgres_db` in Docker Compose, `127.0.0.1` native) |
| `DB_PORT` | `'5432'` | No | PostgreSQL TCP port |
| `DB_USER` | *(none)* | **Yes** (`postgres` mode) | PostgreSQL username |
| `DB_PASSWORD` | *(none)* | **Yes** (`postgres` mode) | PostgreSQL password |
| `DB_NAME` | *(none)* | **Yes** (`postgres` mode) | PostgreSQL database name |
| `JWT_SECRET` | Fallback `'streampulse_default_secret_key_98451023'` | **Critical** | Signs 24h JWT tokens. Must be overridden in production |
| `ADMIN_USERNAME` | `'admin'` | No | Initial admin username seeded when `users` table has no admin |
| `ADMIN_PASSWORD` | Random (`install.sh`) / `'admin123'` fallback if empty on very first seed | Recommended | Initial bootstrap admin password. Existing rotated admin hashes are **preserved** across restarts unless `ADMIN_PASSWORD_RESET=true` |
| `ADMIN_PASSWORD_RESET` | `'false'` (`install.sh`) / `'true'` on first seed only | No | Set to `'true'` **only** during intentional emergency admin password recovery |
| `PUBLIC_HOST` / `PUBLIC_IP` | *(auto-detected)* | No | Overrides auto-detected external IP in `resolveRuntimeEndpoint()` |
| `DOMAIN_NAME` / `DOMAIN` / `SERVER_DOMAIN` | *(empty)* | No | Domain fallback when `deploymentMode === 'domain'` |
| `DEPLOYMENT_MODE` | *(empty)* | No | Optional default mode hint (`auto`, `lan`, `public`, `domain`) |
| `IS_LOCAL_ENV` | `'true'` / `'false'` | No | Disables external public IP probing when `'true'` |
| `AI_ENABLED` | `'true'` enables routes | No | Enables server-side `/api/ai/*` routes (defaults disabled when `'false'`) |
| `GEMINI_API_KEY` | *(empty)* | If `AI_ENABLED=true` | Google Gemini API key. **Caution:** `vite.config.ts` also inlines `env.GEMINI_API_KEY` into the frontend bundle at build time |

> **Ignored / Unused Variables:** `PORT` is **not** read by `server.ts` (Express hardcodes port **`3000`**). `DB_FALLBACK`, `DATABASE_URL`, `DATABASE_SSL`, and `DISABLE_DB` are **not** read anywhere in `server/db.ts` or `server.ts`.

---

## 3. Runtime Endpoint Resolution (`resolveRuntimeEndpoint`)

`server.ts` dynamically generates RTMP ingest (`rtmp://<host>:1935/ingest`) and HLS playback URLs (`http(s)://<host>/hls/<stream_key>/master.m3u8`) per API response using `resolveRuntimeEndpoint(req, settings)`.

- **Supported `deploymentMode` values** (stored in `server_settings` or passed via header):
  - `'auto'` (default): Resolves in priority order: request `x-*` headers -> configured domain/manual IP -> non-loopback request `Host` -> detected public IP -> private LAN IPv4 -> `localhost`.
  - `'lan'`: Forces local private LAN interface IP (or non-loopback request host).
  - `'public'`: Forces configured `manualIp` / `PUBLIC_IP` / public IP detection.
  - `'domain'`: Uses `customDomain` / `serverSettings.domain` / `DOMAIN_NAME`, switching playback URLs to `https://` when SSL is enabled.
- **Supported HTTP Override Headers:**
  - `x-deployment-mode`
  - `x-custom-domain`
  - `x-manual-ip`

---

## 4. Reverse Proxy & SSL / TLS Setup

### Checked-In Nginx Configuration (`vps-deployment/nginx.conf`)

- Listens on port `80` (`default_server`), proxies `/` and `/api/` to `http://localhost:3000` with HTTP/1.1 WebSocket upgrade headers.
- Serves `/hls/` directly from `/var/www/hls` with `Access-Control-Allow-Origin *`, `etag off`, `if_modified_since off`, and `Cache-Control: no-cache, no-store, must-revalidate` on `.m3u8`, `.ts`, and `.m4s`.
- Exposes `/stat` (`rtmp_stat all`) and `/stat.xsl` for RTMP XML statistics.
- **Note:** Checked-in `nginx.conf` does **not** include an SSL `443` server block by default; SSL server blocks are written when running `vps-deployment/install.sh` in **Domain Mode** or configured manually using `/etc/letsencrypt/live/<domain>/`.

### Certbot Renewal & Domain Mode Caveat

1. In Domain Mode, `install.sh` issues a Let's Encrypt certificate on port `80` using standalone `certbot` before starting containers, then relies on the `certbot` service (`certbot renew; sleep 12h` via shared `certbot_conf` and `certbot_www` volumes).
2. Domain Mode adds an HTTP-to-HTTPS redirect (`return 301 https://$host$request_uri;`) on port `80`. If you have Raspberry Pi players configured with `http://<IP>` instead of `https://<DOMAIN>`, either update `/opt/streampulse/config/streampulse.conf` (`SERVER_URL="https://<DOMAIN>"`) on each Pi or adjust Nginx so `/api/stream/*` and `/hls/*` remain accessible as needed.

---

## 5. Firewall & Production Hardening Checklist

1. **UFW Rules:**
   - Allow `22/tcp`, `80/tcp`, `443/tcp`, `1935/tcp`.
   - `3000/tcp` and `5432/tcp` are bound exclusively to `127.0.0.1` in `docker-compose.yml` and not opened by `install.sh`.
2. **Verify `/api/setup/complete` Lock Status:** `server.ts` enforces HTTP `403` once initial setup completes (`GET /api/setup/status` returns `{"completed":true}`).
3. **Restrict `/api/rtmp/*` & `/stat`:** Nginx RTMP callbacks originate from `127.0.0.1` inside `streampulse_manager`. Restrict `/api/rtmp/*` and `/stat` at the public Nginx HTTP `server {}` block (`allow 127.0.0.1; deny all;`).
4. **Verify RTMP & HLS Caching After `install.sh`:** Confirm `application ingest` inside `vps-deployment/nginx.conf` includes `on_publish`, `on_publish_done`, `push rtmp://127.0.0.1/live;`, and `exec_publish /usr/local/bin/transcode.sh $name;`, and confirm `.m3u8` / `.ts` locations use `root /var/www;` and `Cache-Control: no-cache, no-store, must-revalidate`.
