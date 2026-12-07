# StreamPulse — Production Blocker Remediation Report

**Date:** 2026-12-07  
**Scope:** Remediation of all 6 critical production blockers identified in `PRODUCTION_READINESS_REPORT.md`  
**Pre-Remediation Backup Location:** `backups/pre-remediation-20261207/`

---

## 1. Executive Summary

All six critical production blockers approved for remediation have been resolved across the backend (`server.ts`, `server/db.ts`), container orchestration (`vps-deployment/docker-compose.yml`), VPS provisioning and maintenance scripts (`vps-deployment/install.sh`, `backup.sh`, `restore.sh`, `update.sh`, `repair.sh`, `uninstall.sh`), and runtime dependencies (`package.json`, `package-lock.json`).

All changes preserved the existing React 18 + Express + PostgreSQL/JSON + Nginx RTMP + FFmpeg + HLS architecture, existing user/admin password hashes, and existing stream/device records. No databases, Docker volumes, or persistent files were deleted or reset.

---

## 2. Blocker-by-Blocker Summary

### Blocker 1 — Unauthenticated Setup Takeover & Destructive Admin Replacement
- **Affected File:** `server.ts` (`POST /api/setup/complete`, lines 2104–2250)
- **Original Problem & Root Cause:** `POST /api/setup/complete` performed no check on `serverSettings.setupCompleted`, required no authentication, and called `db.deleteUser(conflictUser.id)` on username collisions, allowing any unauthenticated caller to replace administrators and trigger `ON DELETE CASCADE` on `streams` (`streams.user_id`).
- **Fix Implemented:**
  - Enforced authoritative setup-lock checks against both in-memory `serverSettings.setupCompleted` and persisted `db.getAppSetting('server_settings')`, returning HTTP `403` once setup is completed.
  - Added pre-setup protection when `setupCompleted === false`: if multiple users exist or the sole admin account has already rotated username/password away from bootstrap defaults, the caller must present a valid Administrator `Authorization: Bearer` JWT (`401`/`403`).
  - Replaced `db.deleteUser(...)` with in-place `db.updateUser(...)` so user IDs, ownership relations (`streams.user_id`), and history are preserved.
  - Persists `serverSettings` synchronously to `SETTINGS_FILE` (`data/server_settings.json`) and via `await db.setAppSetting('server_settings', ...)`, clears `forcedPasswordResets` for the admin user, and records an audit log entry.

### Blocker 2 — Automatic Admin Password Reset on Restart
- **Affected Files:** `server/db.ts` (`initDb` PostgreSQL & JSON startup checks), `vps-deployment/install.sh` (`.env` generation)
- **Original Problem & Root Cause:** `server/db.ts` overwrote the `admin` user's password hash on startup whenever `process.env.ADMIN_PASSWORD` was unset (`!process.env.ADMIN_PASSWORD`) and the stored hash did not equal `'admin123'`. Because `install.sh` omitted `ADMIN_PASSWORD` from `.env`, every container restart wiped a rotated `admin` password back to default.
- **Fix Implemented:**
  - Removed the `(!matchesPassword && targetAdmin.username.toLowerCase() === 'admin' && !process.env.ADMIN_PASSWORD)` branch in both PostgreSQL and JSON initialization paths in `server/db.ts`. Existing valid admin hashes are now updated only when `ADMIN_PASSWORD_RESET === 'true'` is explicitly set, the hash is corrupt/missing, or the legacy placeholder hash (`$2a$10$8K1p/a0dL1LXMIgoEDFrwO...`) is detected.
  - Updated `vps-deployment/install.sh` to generate a random bootstrap `ADMIN_PASSWORD`, set `ADMIN_PASSWORD_RESET=false`, write `.env` with `umask 077` / `chmod 600` (without printing secret values to logs), and stop writing plaintext secrets into `docker-compose.yml`.

### Blocker 3 — Installer Stripping Nginx RTMP Callbacks & Ingest Directives
- **Affected File:** `vps-deployment/install.sh` (`generate_nginx_conf`, Domain Mode & IP Mode)
- **Original Problem & Root Cause:** `install.sh` overwrote `vps-deployment/nginx.conf` with a template missing `on_publish`, `on_publish_done`, `push rtmp://127.0.0.1/live;`, and `exec_publish /usr/local/bin/transcode.sh $name;`, and printed `/live` instead of `/ingest` in the completion summary.
- **Fix Implemented:**
  - Restored `on_publish http://127.0.0.1:3000/api/rtmp/publish;`, `on_publish_done http://127.0.0.1:3000/api/rtmp/publish_done;`, `push rtmp://127.0.0.1/live;`, `exec_publish /usr/local/bin/transcode.sh \$name;`, `ping 15s;`, `ping_timeout 10s;`, and `drop_idle_publisher 30s;` in both Domain Mode and IP Mode of `generate_nginx_conf()`.
  - Updated the completion summary URLs in `install.sh` to reference `rtmp://<HOST>:1935/ingest` and `/hls/{stream_key}/master.m3u8`.

### Blocker 4 — Installer HLS Caching & Root Path Mismatch
- **Affected File:** `vps-deployment/install.sh` (`generate_nginx_conf`, Domain Mode & IP Mode `/hls/` blocks)
- **Original Problem & Root Cause:** The generated `nginx.conf` used `alias /var/www/hls/;` with nested regex locations (which causes path misresolution in Nginx) and applied `Cache-Control "public, max-age=31536000, immutable"` to `.ts/.m4s` segments even though `/usr/local/bin/transcode.sh` restarts segments from `1` (`-start_number 1`), causing stale segments on OBS reconnects.
- **Fix Implemented:**
  - Switched `/hls/` and nested `.m3u8$` / `.(ts|m4s)$` locations in both modes to `root /var/www;` (matching checked-in `vps-deployment/nginx.conf`).
  - Replaced `immutable` caching with `Cache-Control "no-cache, no-store, must-revalidate, max-age=0, s-maxage=0" always`, `Pragma "no-cache" always`, `Expires "0" always`, `etag off;`, and `if_modified_since off;`, with explicit CORS headers repeated in nested locations.

### Blocker 5 — Docker Compose Persistence, Env Binding & Port Exposure
- **Affected Files:** `vps-deployment/docker-compose.yml`, `vps-deployment/install.sh`
- **Original Problem & Root Cause:** `docker-compose.yml` omitted persistent `../data` and `../backups` host mounts (losing JSON state/settings/backups on container recreation), lacked `restart: always` on `certbot`, exposed ports `3000` and `5432` on `0.0.0.0` (and `install.sh` opened `3000/tcp` in UFW), hardcoded credentials instead of sourcing `../.env`, and included deprecated `version: '3.8'`.
- **Fix Implemented:**
  - Removed deprecated `version: '3.8'`.
  - Added `env_file: [{ path: ../.env, required: false }]` on `streampulse` and `postgres_db`, removed overriding secret defaults from `streampulse.environment`, and used `${DB_NAME:-streampulse}` / `${DB_USER:-streampulse_admin}` / `${DB_PASSWORD:-}` interpolation on `postgres_db` with dynamic healthcheck `pg_isready -U $${POSTGRES_USER:-streampulse_admin} -d $${POSTGRES_DB:-streampulse}`.
  - Added persistent bind mounts `../data:/app/data` and `../backups:/app/backups` on `streampulse`.
  - Restricted container port bindings to loopback `"127.0.0.1:3000:3000"` and `"127.0.0.1:5432:5432"`, updated `install.sh` port-remap `sed` rules to match loopback bindings, and removed `ufw allow 3000/tcp` from `install.sh`.
  - Added `restart: always` to `certbot`.
  - Linked `$SCRIPT_DIR/.env -> ../.env` and passed `--env-file "$ROOT_DIR/.env"` in `install.sh` and maintenance scripts so Compose variable interpolation works reliably without embedding secrets in `docker-compose.yml`.

### Blocker 6 — Broken Maintenance Scripts, Unsafe Non-Interactive Flags & Vulnerable Runtime Dependencies
- **Affected Files:** `vps-deployment/backup.sh`, `vps-deployment/restore.sh`, `vps-deployment/update.sh`, `vps-deployment/repair.sh`, `vps-deployment/uninstall.sh`, `package.json`, `package-lock.json`
- **Original Problem & Root Cause:**
  - Maintenance scripts checked for container `postgres_db` while `docker-compose.yml` defines `container_name: streampulse_db`, and hardcoded `streampulse_admin` / `streampulse` instead of reading `.env`.
  - `restore.sh` and `uninstall.sh` defaulted confirmation prompts to `"y"` / `"yes"` / `"UNINSTALL"` when stdin was not a TTY (`! [[ -t 0 ]]`), risking silent destruction in automated/piped execution.
  - `npm audit --omit=dev` reported 5 runtime vulnerabilities: `proxy-addr` (Critical), `ws` (High), `body-parser` (High), `qs` (Moderate), and `protobufjs` (Moderate).
- **Fix Implemented:**
  - Updated `backup.sh`, `restore.sh`, `update.sh`, and `repair.sh` to parse `DB_USER` and `DB_NAME` safely from `$ROOT_DIR/.env`, resolve container `streampulse_db` (with fallback to `postgres_db` only if `streampulse_db` is absent), pass `--env-file "$ROOT_DIR/.env"` to `docker compose`, and preserve `0600` permissions on `.env`.
  - Removed non-interactive auto-confirm fallbacks from `restore.sh` (now fails cleanly unless `--yes`/`-y` is passed) and `uninstall.sh` (now fails cleanly unless both `--yes` and `--confirm-uninstall` are passed).
  - Ran `npm audit fix --omit=dev`, updated `"ws": "^8.23.1"` in `package.json`, and ran `npm ci`, upgrading runtime dependencies without breaking major-version changes:
    - `ws`: `8.21.0` -> `8.23.1`
    - `proxy-addr`: `2.0.7` -> `2.0.8`
    - `body-parser`: `2.3.0` -> `2.4.0`
    - `qs`: `6.15.3` -> `6.17.1`
    - `protobufjs`: `7.6.4` -> `7.6.6`

---

## 3. Pre-Remediation Backups

All modified source/deployment files and a full snapshot of runtime `data/` were backed up prior to editing in **`backups/pre-remediation-20261207/`**:
- `backups/pre-remediation-20261207/server.ts`
- `backups/pre-remediation-20261207/server/db.ts`
- `backups/pre-remediation-20261207/package.json`
- `backups/pre-remediation-20261207/package-lock.json`
- `backups/pre-remediation-20261207/vps-deployment/install.sh`
- `backups/pre-remediation-20261207/vps-deployment/docker-compose.yml`
- `backups/pre-remediation-20261207/vps-deployment/backup.sh`
- `backups/pre-remediation-20261207/vps-deployment/restore.sh`
- `backups/pre-remediation-20261207/vps-deployment/update.sh`
- `backups/pre-remediation-20261207/vps-deployment/repair.sh`
- `backups/pre-remediation-20261207/vps-deployment/uninstall.sh`
- `backups/pre-remediation-20261207/data-snapshot/` (`db.json`, `forced_resets.json`, `server_settings.json`, `stream_action_logs.json`, `hls/`)

---

## 4. Verification Results

### VERIFIED (Executed & Passed After Final Edits)
1. **TypeScript & Application Build:**
   - `npm run lint` (`tsc --noEmit`): exited `0` (no TypeScript errors).
   - `compile_applet`: succeeded cleanly.
   - `npm run build` (`vite build && esbuild server.ts ...`): built `dist/index.html`, `dist/assets/*`, and `dist/server.cjs` (exit `0`).
2. **Production Dependency Security (`npm audit --omit=dev`):**
   - `npm ci` + `npm audit --omit=dev`: **0 vulnerabilities** (`ws@8.23.1`, `proxy-addr@2.0.8`, `body-parser@2.4.0`, `qs@6.17.1`, `protobufjs@7.6.6` verified in `node_modules`).
3. **Shell Script Syntax & Non-Interactive Safety Guards:**
   - `bash -n vps-deployment/*.sh`: exited `0` across all scripts.
   - Piped non-interactive execution on isolated `/tmp` copies of `uninstall.sh` and `restore.sh` without flags exited `1` with explicit refusal messages (no files deleted).
4. **Isolated Production Server Runtime Tests (`dist/server.cjs` on ephemeral port `3456` in `/tmp/sp-isolated`, JSON storage mode):**
   - **Fresh Setup Flow:** `GET /api/setup/status` returned `{"completed":false}`; first `POST /api/setup/complete` returned `200` and updated sole bootstrap admin (`id: 1`) in-place without deleting user ID `1`.
   - **Post-Setup Lock:** Subsequent unauthenticated `POST /api/setup/complete` returned `403` (`Initial setup has already been completed and is locked.`).
   - **Admin Password Persistence Across Restarts:** Stopped and restarted the server twice—once with `ADMIN_PASSWORD` unset, once with a different `ADMIN_PASSWORD` and `ADMIN_PASSWORD_RESET=false`. In both restarts, rotated credentials returned `200` on `/api/auth/login` while old/env/default credentials failed (`400`).
   - **DB Authoritative Setup Lock & Pre-Setup Auth Guard:** Clearing only `server_settings.json` still returned `403` because `db.getAppSetting('server_settings')` remained locked; clearing both on an already-customized system blocked unauthenticated `POST /api/setup/complete` with `401` and allowed an authenticated Admin JWT (`200`).
   - **WebSockets & HLS Headers:** `ws://127.0.0.1:3456/api/dashboard-ws` connected cleanly; `ws://127.0.0.1:3456/api/device-ws` without token closed with `4001`; `/hls/*/*.m3u8` and `/hls/*/*.ts` returned `Cache-Control: no-cache, no-store, must-revalidate, max-age=0, s-maxage=0`.
5. **Live Preview Server & Data Preservation (`http://127.0.0.1:3000` after `restart_dev_server`):**
   - `GET /api/health` -> `200 {"status":"ok"}`
   - `GET /api/setup/status` -> `200 {"completed":true}`
   - Unauthenticated `POST /api/setup/complete` -> `403`
   - Unauthenticated `GET /api/streams` -> `401`
   - `ws://127.0.0.1:3000/api/dashboard-ws` -> `open`; `ws://127.0.0.1:3000/api/device-ws` -> `4001`
   - Confirmed `data/db.json` retained all `8` users with byte-identical password hashes and all `4` streams before and after restart.

### FAILED
- **None** on final post-fix verification runs.

### NOT VERIFIED (Cannot Be Executed in Sandbox Container)
The sandbox environment lacks `docker`, `psql`, and a live RTMP publisher; therefore the following must be verified on the target Ubuntu 24.04 VPS:
1. `docker compose --env-file .env config` and `docker compose --env-file .env up -d --build` image build and startup.
2. Live PostgreSQL container (`streampulse_db`) runtime initialization, `POST /api/setup/complete` DB write/lock, and `ADMIN_PASSWORD` restart persistence under `STORAGE_MODE=postgres`.
3. End-to-end execution of `vps-deployment/install.sh` on a fresh Ubuntu 24.04 VPS (including UFW, Fail2Ban, and Certbot SSL issuance/renewal).
4. Live `vps-deployment/backup.sh`, `restore.sh`, `update.sh`, and `repair.sh` runs against a running `streampulse_db` PostgreSQL container.
5. Live Nginx RTMP ingest (`rtmp://<HOST>:1935/ingest`), `on_publish` / `on_publish_done` webhook callbacks, `transcode.sh` FFmpeg ABR output, and live `.m3u8`/`.ts` playback across OBS disconnect/reconnect cycles (host container's `/usr/sbin/nginx` lacks `libnginx-mod-rtmp`).

---

## 5. Remaining Vulnerabilities & Out-of-Scope Limitations

1. **Dev-Only npm Advisories (`npm audit` without `--omit=dev`):** 6 advisories remain in dev/build dependencies (`vite`, `postcss`, `browserslist`, `nanoid`, `source-map-js`, `baseline-browser-mapping`). Fixing `vite` requires a major-version upgrade (`vite` 6 -> 7/8), which was withheld per the non-breaking dependency policy; `vite` is not present in the production runtime (`npm ci --omit=dev`).
2. **Non-Blocker Hardening Items Noted in Audit (Unchanged by Choice to Preserve Architecture):**
   - `/api/rtmp/*` webhooks remain unauthenticated internally (intended for `127.0.0.1` loopback from Nginx inside the container; external access must remain blocked at Nginx/firewall).
   - `/api/devices/:id/screenshot` remains public if queried directly.
   - `authenticateToken` trusts valid unexpired JWTs without re-querying `user.status === 'disabled'` per request; `/api/settings/security/update` allows password rotation via authenticated JWT without requiring `currentPassword`.
   - Wildcard `Access-Control-Allow-Origin: *` remains on `/api/*`.
   - Build-time `vite.config.ts` `define` exposes `GEMINI_API_KEY` if set during `vite build` (keep `GEMINI_API_KEY` empty at build time unless intentionally used).
   - `SettingsPage.tsx` references legacy `/api/backup/db` and `/api/backup/restore` buttons (while working in-app backups use `/api/backups/*` and CLI scripts use `vps-deployment/backup.sh` and `restore.sh`).

---

## 6. Required Manual VPS Verification Checklist

Before declaring a live VPS instance open to external traffic, run:
```bash
cd /opt/streampulse/vps-deployment   # or your repo vps-deployment directory
docker compose --env-file ../.env config
docker compose --env-file ../.env up -d --build
docker compose --env-file ../.env ps
curl -s http://127.0.0.1:3000/api/health
bash backup.sh
```
Then push a test OBS stream to `rtmp://<VPS_HOST>:1935/ingest` with a configured stream key, verify `master.m3u8` and `.ts` headers (`curl -I https://<VPS_HOST>/hls/<key>/master.m3u8` shows `Cache-Control: no-cache, no-store...`), disconnect and reconnect OBS to confirm clean session recovery, and confirm `sudo ufw status` shows only `22`, `80`, `443`, `1935` (no `3000` or `5432` exposed publicly).

---

## 7. Final Readiness Verdict

**CONDITIONALLY READY FOR CONTROLLED VPS DEPLOYMENT** — All 6 critical production blockers have been fixed cleanly and verified via TypeScript checks, production bundling, zero-vulnerability runtime dependency audit (`npm audit --omit=dev`), shell syntax/guard tests, and isolated/live Express backend tests. Final production sign-off depends on completing the Ubuntu 24.04 VPS Docker + PostgreSQL + OBS RTMP live verification steps listed in Section 6.
