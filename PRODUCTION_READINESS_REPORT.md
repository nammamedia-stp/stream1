# StreamPulse — Final Production Readiness Review

**Review Date:** 2026-12-07  
**Target Environment:** Fresh Ubuntu 24.04 LTS VPS  
**Audit Method:** Static source-code inspection across backend, frontend, database layer, Docker Compose, Nginx/RTMP configs, FFmpeg transcoding scripts, shell deployment/maintenance utilities, and Raspberry Pi suite; plus safe read-only verification checks (`npm run lint`, `bash -n`, `npm audit --omit=dev`).  
**Scope Constraint:** Audit and report only. Zero application, configuration, schema, or script files were modified. No raw secret literals are reproduced in this report.

---

## 1. Executive Summary & Production Readiness Verdict

> **POST-REMEDIATION UPDATE (2026-12-07):** All 6 critical production blockers identified in this baseline audit have since been remediated and verified in **[PRODUCTION_FIX_REPORT.md](./PRODUCTION_FIX_REPORT.md)**. Current status: **CONDITIONALLY READY FOR CONTROLLED VPS DEPLOYMENT** pending live Docker + PostgreSQL + OBS verification on the target Ubuntu 24.04 VPS. The sections below retain the pre-remediation baseline audit record for traceability.

### Baseline Verdict (Pre-Remediation): **NOT READY FOR UNATTENDED PRODUCTION DEPLOYMENT (FAIL — Critical Blockers Present)**

StreamPulse has strong runtime playback engineering—specifically its RTMP anti-race session fencing (`server.ts:3517-3718`), FFmpeg PID/session cleanup (`vps-deployment/transcode.sh:39-140`), and React `HLS.js` single-flight preflight recovery loop (`components/StreamPlayer.tsx:1341-1944`).

However, **deploying the repository as-is onto a fresh Ubuntu 24.04 VPS fails production security and operational reliability checks** due to **6 Critical blockers**:

1. **Unauthenticated Setup Takeover & Admin Stream Wipe (`POST /api/setup/complete`):** Has zero authentication and zero post-setup lock, and deletes/recreates any conflicting username (triggering `ON DELETE CASCADE` on `streams`).
2. **Admin Password Silently Reset on Every Restart (`server/db.ts:590`):** Whenever `ADMIN_PASSWORD` is unset in env (which `vps-deployment/install.sh` omits from `.env` and `docker-compose.yml`), restarting the backend resets the `admin` user's rotated password back to the hardcoded default.
3. **`vps-deployment/install.sh` Breaks RTMP Callbacks & Segment Caching:** Overwrites `vps-deployment/nginx.conf` with a template that omits `on_publish` / `on_publish_done` (streams never transition to `LIVE`), uses `push rtmp://localhost/live`, and sets `Cache-Control: immutable` on `.ts` segments even though `transcode.sh` resets segment numbering to `1` (`-start_number 1`) on every stream restart.
4. **Hardcoded Inline Secrets & Unbound `.env` in `vps-deployment/docker-compose.yml`:** Compose ignores `.env` unless `install.sh` patches it via `sed`, exposes PostgreSQL `5432:5432` on `0.0.0.0`, and fails to mount `./data` or `./backups` (causing backup and settings loss on container recreation).
5. **Broken Host Maintenance & Recovery Scripts:** `backup.sh`, `restore.sh`, `update.sh`, and `repair.sh` all target container `postgres_db` instead of `streampulse_db` and hardcode default DB names/users, while `uninstall.sh` auto-confirms `UNINSTALL` (`docker compose down -v` + `rm -rf`) if run non-interactively.
6. **Critical Dependency Vulnerability (`proxy-addr` IP Spoofing) & Exposed Internal APIs:** `npm audit --omit=dev` flags 1 Critical (`proxy-addr`) and 2 High (`ws`, `body-parser`) vulnerabilities, while `/api/rtmp/*`, `/api/devices/:id/screenshot`, and UFW port `3000/tcp` are left unauthenticated/exposed.

---

## 2. Verification Matrix Across All 20 Audit Areas

| # | Audit Area | Status | Summary Assessment |
|---|---|---|---|
| 1 | **Docker Compose production readiness** | **FAILED** | Ignores `.env`, exposes `5432:5432` publicly, lacks `./data` & `./backups` mounts, omits `restart:` policy on `certbot`, omits `streampulse-universal-installer/` in image. |
| 2 | **Native Ubuntu installation readiness** | **NOT VERIFIED / CONDITIONAL** | No automated native host installer exists (`install.sh` is Docker-only). Manual native setup (`npm run build && npm run start` via systemd) is feasible, though `tsc --noEmit` passes (`0` errors) and checked-in `nginx.conf` is valid. Runtime on a live Ubuntu 24.04 host was not executed in this read-only audit. |
| 3 | **RTMP ingest reliability** | **FAILED (with `install.sh`) / VERIFIED (checked-in config)** | Checked-in `vps-deployment/nginx.conf` & `nginx-rtmp.conf` cleanly route `/ingest` -> `on_publish`/`on_publish_done` -> `127.0.0.1/live` -> `exec_publish`. However, `install.sh` overwrites `nginx.conf` without `on_publish`/`on_publish_done` and uses `localhost`. |
| 4 | **FFmpeg process management** | **VERIFIED (with caveats)** | `transcode.sh` enforces strict session IDs, PID cleanup, `-rw_timeout 5000000`, `ffprobe` track detection, retry loop, and graceful `SIGTERM` -> `SIGKILL`. Caveats: hardcoded `libx264` + `-c:a copy` (ignores H.265/AV1/`loudnorm` UI settings), `-start_number 1`, and unquoted profile preset/name interpolation into temp script. |
| 5 | **HLS generation and delivery** | **FAILED (with `install.sh`) / VERIFIED (checked-in config)** | Checked-in `nginx.conf` and `server.ts` disable caching on `.m3u8` and `.ts`. However, `install.sh`-generated `nginx.conf` sets `max-age=31536000, immutable` on `.ts/.m4s` and uses nested regex locations under `alias`, breaking session restarts. No MPEG-DASH `.mpd` is produced. |
| 6 | **React HLS player lifecycle & reconnection** | **VERIFIED (Runtime CDN caveat)** | `StreamPlayer.tsx` implements single-flight preflight manifest/variant/segment checks, `playbackSessionIdRef` gating, `hls.stopLoad`/`detachMedia`/`destroy`, 8s stall detector, and 2s watchdog. Relies on external jsDelivr/Tailwind CDNs at runtime. |
| 7 | **Backend API security** | **FAILED** | Unauthenticated `POST /api/setup/complete`, unauthenticated `/api/rtmp/*`, public `/api/devices/:id/screenshot`, wildcard CORS (`*`) on all `/api/*`, no login rate limiting, command injection & ignored errors in `exec()` SSL/system routes, missing path traversal confinement in `backupSystem.ts` verify/restore/delete. |
| 8 | **PostgreSQL security and persistence** | **FAILED** | `server/db.ts` uses parameterized queries (`$1..$N`) and 60-attempt backoff (good), but `docker-compose.yml` binds `5432:5432` to `0.0.0.0`, `backup.sh`/`restore.sh` target wrong container name (`postgres_db`), and `db.ts:590` resets `admin` password on restart if `ADMIN_PASSWORD` is unset. |
| 9 | **Authentication and authorization** | **FAILED** | `bcrypt` (10 rounds) + HS256 JWT (`7d` expiry) + role checks exist, but `authenticateToken` never re-checks `user.status === 'disabled'`, `/api/settings/security/update` allows self-service password change without `currentPassword`, and `POST /api/setup/complete` bypasses auth entirely. |
| 10 | **Environment variable protection** | **FAILED** | Hardcoded fallback `JWT_SECRET`, inline secrets in `docker-compose.yml`, `vite.config.ts:14-17` bakes `GEMINI_API_KEY` into client bundle if set at build time, and `install.sh` omits `ADMIN_PASSWORD` from `.env`. |
| 11 | **HTTPS and SSL configuration** | **FAILED** | `install.sh` Domain Mode HTTP->HTTPS `301` breaks HTTP-only Pi kiosks unless reconfigured; `certbot` container lacks `restart: always`; `server.ts` SSL routes use shell `exec()` and report `success: true` unconditionally; checked-in `nginx.conf` has no `443` SSL block. |
| 12 | **Firewall and exposed ports** | **FAILED** | `install.sh` opens UFW `3000/tcp` publicly (`server.ts` hardcodes `3000`), and `docker-compose.yml` exposes PostgreSQL `5432:5432` on all interfaces. |
| 13 | **Docker volumes and persistent storage** | **FAILED** | `docker-compose.yml` persists `postgres_data`, `hls_storage`, `certbot_*`, but **omits** `./data` (`server_settings.json`, `forced_resets.json`, `rpi_player_config.json`, `db.json`) and `./backups` (`.tar.gz` archives), causing data loss on container recreate. |
| 14 | **Backup and restore functionality** | **FAILED** | In-app `backupSystem.ts` creates SHA-256-verified `.tar.gz` archives with pre-restore safety backups (good), but host scripts `backup.sh`/`restore.sh` fail against container name `postgres_db`, `SettingsPage.tsx` calls nonexistent `/api/backup/db` & `/api/backup/restore`, and backups are stored in unmounted `/app/backups` in Docker. |
| 15 | **Logging and monitoring** | **VERIFIED (Partial simulation caveat)** | Real PostgreSQL `audit_logs` (with 5 indexes and retention cleanup), `device_logs`, FFmpeg per-key logs, and 4s stream monitor exist. However, `/api/system/stats` returns simulated bandwidth and hardcoded `diskUsagePct: 34.2` / `dockerContainers`, and `/api/update/check` & `/api/diagnostics/run` include static/fallback strings. |
| 16 | **Restart and recovery behavior** | **VERIFIED (with `db.ts:590` caveat)** | On boot, `server.ts:179-211` clears leftover HLS files and resets stale `live` streams to `offline`. `db.ts` retries Postgres 60 times cleanly. However, `db.ts:590` resets `admin` password on restart when `ADMIN_PASSWORD` is unset, and `certbot` lacks `restart: always`. |
| 17 | **OBS disconnect and reconnect handling** | **VERIFIED (checked-in config) / FAILED (`install.sh`)** | `server.ts:3517-3718` implements `activeStreamClients` session fencing to ignore stale `publish_done` webhooks on fast reconnects, and `StreamPlayer.tsx` + `player.html` preflight-poll cleanly. Broken if `install.sh` strips `on_publish` or enables `immutable` `.ts` caching. |
| 18 | **Server reboot recovery** | **FAILED (Partial)** | `streampulse` and `postgres_db` have `restart: always`, `db.ts` waits up to 60 attempts for Postgres, and `server.ts` resets stale `live` streams. Fails because `certbot` lacks a `restart:` policy and container `./data` + `./backups` are lost if recreated; also `db.ts:590` resets `admin` password on reboot if `ADMIN_PASSWORD` is unset. |
| 19 | **Production resource requirements** | **VERIFIED (with scaling caveats)** | Multi-variant 1080p+720p+480p+360p `libx264` CPU transcoding (`transcode.sh`) requires 4+ vCPUs and adequate RAM per concurrent stream; no concurrency cap or FFmpeg resource quota (`-threads` / cgroups) is enforced; `backupSystem.ts` holds entire DB JSON + gzip buffer in Node heap. |
| 20 | **Error handling and operational reliability** | **FAILED** | Multiple endpoints (`/api/system/control`, `/api/settings/ssl/*`, `/api/update/execute`) execute shell commands via `exec()` and return `{ success: true }` even when commands fail; `/api/system/control` invokes unavailable `docker`/`systemctl` commands inside the container. |

### Safe Non-Destructive Verification Results Executed During Audit

- `npm run lint` (`tsc --noEmit`): **PASSED** (exit code `0`, zero TypeScript errors).
- `bash -n vps-deployment/*.sh streampulse-universal-installer/*.sh streampulse-universal-installer/bin/*.sh`: **PASSED** (exit code `0`, zero shell syntax errors).
- `npm audit --omit=dev`: **FLAGGED 5 VULNERABILITIES** (`1 critical`, `2 high`, `2 moderate` — see Finding #6).

---

## 3. Detailed Findings

### Critical Severity Findings

#### Finding C1: Unauthenticated `/api/setup/complete` Allows Remote Admin Takeover & Stream Deletion
- **Severity:** Critical
- **Evidence from source code:** `server.ts:2104-2155` (`app.post('/api/setup/complete', ...)`). Has no `authenticateToken` or `requireAdmin` middleware and never checks `serverSettings.setupCompleted`. Lines `2115-2118` delete any user matching `username` (`await db.deleteUser(conflictUser.id)`), while `server/db.ts:354` defines `streams.user_id INTEGER REFERENCES users(id) ON DELETE CASCADE`.
- **Impact:** Any unauthenticated external attacker can call `POST /api/setup/complete` with `{ "username": "admin", "password": "..." }` at any time after deployment, delete the existing admin account (cascade-deleting all streams owned by that user), create a new admin account, overwrite `serverSettings`, and gain full administrative control.
- **Recommended fix:** Reject `POST /api/setup/complete` with HTTP `403` whenever `serverSettings.setupCompleted === true` or an `admin` user already exists in the database; until patched in code, block `POST /api/setup/complete` at Nginx immediately after initial setup.
- **Blocks production deployment:** **Yes**

#### Finding C2: `server/db.ts` Resets the `admin` Password Back to Default on Every Restart When `ADMIN_PASSWORD` Is Unset
- **Severity:** Critical
- **Evidence from source code:** `server/db.ts:543` (`const adminPassword = process.env.ADMIN_PASSWORD || 'admin123';`) combined with `server/db.ts:590` (`if (resetRequested || isCorrupted || currentHash === oldHardcodedHash || (!matchesPassword && targetAdmin.username.toLowerCase() === 'admin' && !process.env.ADMIN_PASSWORD))`), plus `vps-deployment/install.sh:714-732` and `vps-deployment/docker-compose.yml:17-24` (neither sets `ADMIN_PASSWORD`).
- **Impact:** Even if an administrator changes the `admin` password via the UI or Setup Wizard after installation, the next container restart, VPS reboot, or process restart fails `bcrypt.compare` against the default fallback and **silently overwrites `users.password_hash` back to the default credential**.
- **Recommended fix:** Remove the `!matchesPassword && targetAdmin.username.toLowerCase() === 'admin' && !process.env.ADMIN_PASSWORD` condition from `server/db.ts:590` so existing admin hashes are never overwritten unless `ADMIN_PASSWORD_RESET === 'true'` or the hash is corrupted. As an immediate operational workaround, set an explicit strong `ADMIN_PASSWORD` (and `ADMIN_PASSWORD_RESET=false`) in the runtime environment.
- **Blocks production deployment:** **Yes**

#### Finding C3: `vps-deployment/install.sh` Overwrites `nginx.conf` Without RTMP Webhooks and Enables `immutable` Caching on `.ts` Chunks
- **Severity:** Critical
- **Evidence from source code:** `vps-deployment/install.sh:813-828` (Domain Mode) and `1009-1024` (IP Mode) overwrite `vps-deployment/nginx.conf` with an `application ingest` block that omits `on_publish` and `on_publish_done`, uses `push rtmp://localhost/live;` instead of `127.0.0.1`, and uses `exec_push`. Lines `970-977` and `1139-1146` set `Cache-Control "public, max-age=31536000, immutable"` on `.ts`/`.m4s` files while `vps-deployment/transcode.sh:334` resets `-start_number 1` on every broadcast. Lines `933-968` and `1102-1137` use `alias /var/www/hls/;` with nested `location ~ \.m3u8$` regex blocks. Lines `1376,1381` instruct users to publish to `/live` instead of `/ingest`.
- **Impact:** Fresh installs via `install.sh` never notify Express of `publish` / `publish_done` (streams remain `offline`, discovery returns offline, Raspberry Pi kiosks stay on offline logo), and aggressive `.ts` caching serves stale segments whenever OBS stops and restarts (`file00001.ts` collision).
- **Recommended fix:** Remove `generate_nginx_conf` RTMP regressions in `install.sh` so `on_publish`, `on_publish_done`, `push rtmp://127.0.0.1/live;`, `exec_publish`, `root /var/www;`, and `no-cache` on `.ts/.m4s` match checked-in `vps-deployment/nginx.conf`, and fix the summary URL to `/ingest`.
- **Blocks production deployment:** **Yes**

#### Finding C4: Hardcoded Default Secrets, Unbound `.env`, and Ephemeral `./data` & `./backups` in `docker-compose.yml`
- **Severity:** Critical
- **Evidence from source code:** `vps-deployment/docker-compose.yml:17-28` and `38-45` hardcode `JWT_SECRET` and `DB_PASSWORD`/`POSTGRES_PASSWORD` directly in YAML with no `env_file:` and no `${VAR}` substitution; `server.ts:22` falls back to a hardcoded `JWT_SECRET`. `docker-compose.yml:25-28` omits volume mounts for `/app/data` and `/app/backups`.
- **Impact:** Running `docker compose up -d` directly deploys publicly known secrets; any container rebuild (`docker compose up -d --build`) wipes `.tar.gz` backups (`/app/backups`), `server_settings.json`, `forced_resets.json`, `rpi_player_config.json`, and uploaded motion logos (`/app/data`).
- **Recommended fix:** Add `env_file: ../.env` / `${VAR}` interpolation with required error syntax (`:?`), bind `../data:/app/data` and `../backups:/app/backups`, and remove hardcoded fallback `JWT_SECRET` in `server.ts:22` in favor of failing closed or `crypto.randomBytes(32)` in dev only.
- **Blocks production deployment:** **Yes**

#### Finding C5: Production Dependency Vulnerability in `proxy-addr` (Critical IP Spoofing) & `ws` / `body-parser` (High DoS)
- **Severity:** Critical
- **Evidence from source code:** Read-only `npm audit --omit=dev` output on `package.json` / `package-lock.json` dependencies (`express@^5.2.1`, `ws@^8.21.0`): flags `proxy-addr 1.1.0 - 2.0.7` (Critical, IP spoofing via IPv4-mapped IPv6 trust subnet), `ws 8.0.0 - 8.22.2` (High, memory exhaustion DoS via unbounded automatic pong responses), `body-parser 2.0.0 - 2.3.0` (High, DoS on compressed requests), plus 2 Moderate (`qs`, `protobufjs`).
- **Impact:** Publicly exposed Express/WebSocket ports are susceptible to memory-exhaustion DoS on `/api/dashboard-ws` / `/api/device-ws` and request/IP spoofing issues.
- **Recommended fix:** Upgrade `express`, `ws`, and transitive `proxy-addr`/`body-parser`/`qs` to patched versions and verify with `npm audit --omit=dev`.
- **Blocks production deployment:** **Yes** (specifically `ws` and `proxy-addr` on internet-facing servers)

#### Finding C6: Broken Maintenance Scripts (`postgres_db` vs `streampulse_db`) & Auto-Confirm Wipe in `uninstall.sh`
- **Severity:** Critical
- **Evidence from source code:** `vps-deployment/docker-compose.yml:37` names the Postgres container `streampulse_db`, whereas `backup.sh:63,65`, `restore.sh:125,127`, `update.sh:58,59`, and `repair.sh:140,142,147,151` invoke `docker exec postgres_db ... -U streampulse_admin -d streampulse`. Meanwhile, `vps-deployment/uninstall.sh:40-58` sets `CONFIRM="yes"` and `CONFIRM_TEXT="UNINSTALL"` automatically when `! [[ -t 0 ]]` (non-TTY), executing `docker compose down -v` and `rm -rf` on `data/`, `hls/`, `backups/`, and `.env`.
- **Impact:** Automated backup, restore, update, and repair scripts fail on PostgreSQL operations, and piping or invoking `uninstall.sh` from automation silently destroys the entire deployment and database volume.
- **Recommended fix:** Update all 4 scripts to resolve the container via `docker compose exec -T postgres_db` (or `streampulse_db`) using `.env` DB credentials, and require an explicit CLI flag (e.g. `--confirm-destroy`) instead of auto-confirming in `uninstall.sh` / `restore.sh`.
- **Blocks production deployment:** **Yes** (operational recovery & data-loss risk)

---

### High Severity Findings

#### Finding H1: PostgreSQL Port `5432` and Node Backend Port `3000` Exposed Externally
- **Severity:** High
- **Evidence from source code:** `vps-deployment/docker-compose.yml:16,44-45` binds `"3000:3000"` and `"5432:5432"` on all interfaces (`0.0.0.0`). `vps-deployment/install.sh:659` explicitly adds `ufw allow 3000/tcp`.
- **Impact:** Bypasses Nginx reverse-proxy rate/path restrictions on port `3000` and exposes PostgreSQL directly to internet brute-force/exploitation if host firewall rules fail or cloud security groups are permissive.
- **Recommended fix:** Remove host port `5432:5432` from `docker-compose.yml` (or bind `127.0.0.1:5432:5432` and `127.0.0.1:3000:3000`) and remove `ufw allow 3000/tcp` from `install.sh`.
- **Blocks production deployment:** **No (must mitigate via firewall/Compose before go-live)**

#### Finding H2: Unauthenticated RTMP Webhook Endpoints & Wildcard CORS on Authenticated APIs
- **Severity:** High
- **Evidence from source code:** `server.ts:166-176` mounts `Access-Control-Allow-Origin: *` on all `/api/*` routes (including authenticated endpoints), and `server.ts:2929,3517,3615` expose `/api/rtmp/transcode-config/:key`, `/api/rtmp/publish`, and `/api/rtmp/publish_done` without loopback checks or shared secrets.
- **Impact:** Any remote attacker can spoof `/api/rtmp/publish` and `/api/rtmp/publish_done` to flip stream states, pollute audit/action logs, or kill active FFmpeg PIDs via `publish_done` (`server.ts:3656-3665`), and cross-origin scripts can interact freely with `/api/*` responses.
- **Recommended fix:** Restrict `/api/rtmp/*` to `127.0.0.1`/internal shared token, scope `Access-Control-Allow-Origin: *` only to public Pi discovery/playback routes (`/api/stream/active`, `/api/rpi-player/*`, `/hls/*`), and restrict authenticated API origins.
- **Blocks production deployment:** **No (mitigate via Nginx `deny all;` on `/api/rtmp/` externally)**

#### Finding H3: Self-Service Credential Change Without `currentPassword` & No Brute-Force Rate Limiting
- **Severity:** High
- **Evidence from source code:** `server.ts:2024-2095` (`POST /api/settings/security/update`) permits any authenticated user to set `newUsername` or `newPassword` (min 6 chars, no complexity rule) without verifying `currentPassword`. `server.ts:909-977` (`/api/auth/login`) has no rate limiting or account lockout; `server.ts:951` issues `7d` JWTs; `server.ts:806-821` (`authenticateToken`) does not verify `user.status !== 'disabled'` on each request.
- **Impact:** An unattended browser session allows instant silent account takeover; disabled users retain API access until their 7-day JWT expires; login is open to online credential stuffing.
- **Recommended fix:** Require `currentPassword` on self-service changes, check `user.status` in `authenticateToken` (or issue short-lived tokens + revocation), and add `express-rate-limit` on `/api/auth/login`.
- **Blocks production deployment:** **No**

#### Finding H4: Shell Command Execution (`exec`) with Unsanitized Inputs, Wrong Commands, and False-Success Responses
- **Severity:** High
- **Evidence from source code:** `server.ts:2287,2317` interpolates `domain` directly into `exec("certbot certonly ... -d ${domain} ...")` and always returns `{ success: true }` even on error (`err` ignored). `server.ts:2419-2476` (`/api/system/control`) invokes `docker compose restart`, `systemctl`, and `docker restart nginx-rtmp` (commands/container names invalid inside `streampulse_manager`) and always returns `success: true`. `server.ts:2832-2845` (`/api/update/execute`) runs `apt-get`/`git pull`/`docker compose pull` via `exec()` and ignores errors.
- **Impact:** Shell metacharacters in `domain` create command-injection risk for admins; operators receive false `"completed successfully"` confirmations when SSL issuance, system restarts, or updates silently fail.
- **Recommended fix:** Replace `exec()` with `execFile()` using strict domain regex validation, check `err` before returning HTTP `200`, and align `/api/system/control` actions with container reality (`nginx -s reload`, `kill -TERM` on PID files).
- **Blocks production deployment:** **No**

#### Finding H5: `certbot` Container Missing `restart:` Policy & Domain Mode Redirect Breaks HTTP Pi Players
- **Severity:** High
- **Evidence from source code:** `vps-deployment/docker-compose.yml:55-64` defines `certbot` without `restart: always` or `restart: unless-stopped`. `vps-deployment/install.sh:876-878` redirects all HTTP port 80 requests to HTTPS (`return 301 https://$host$request_uri;`), while `streampulse-universal-installer/full-install.sh` / Pi configs commonly default to `http://<IP>` unless configured with `https://<DOMAIN>`.
- **Impact:** After a VPS reboot, `streampulse_certbot` stays exited and SSL certificates stop renewing automatically after 90 days. HTTP-configured Pi kiosks break in Domain Mode unless updated to `https://`.
- **Recommended fix:** Add `restart: always` to `certbot` in `docker-compose.yml`, document/enforce `https://` `SERVER_URL` on Pi devices in Domain Mode (or exempt `/api/stream/*` and `/hls/*` if LAN HTTP kiosks are required).
- **Blocks production deployment:** **No**

#### Finding H6: Path Traversal Gap in `backupSystem.ts` & Non-Persistent / Broken UI Backup Routes
- **Severity:** High
- **Evidence from source code:** `server/backupSystem.ts:347,398,453` join `filename` directly (`path.join(BACKUP_DIR, filename)`) without `path.basename` or `path.resolve` confinement (only `server.ts:2586` uses `path.basename`). Meanwhile, `components/SettingsPage.tsx:482,499` calls `/api/backup/db` and `/api/backup/restore`, which do not exist in `server.ts`.
- **Impact:** Authenticated admins passing `../` could probe/delete `.tar.gz` files outside `./backups/`, while the Settings tab backup controls fail with `404`.
- **Recommended fix:** Enforce `path.basename(filename)` + `resolvedPath.startsWith(BACKUP_DIR + path.sep)` in `verifyBackup`, `restoreBackup`, and `deleteBackup`, and remove/rewire dead endpoints in `SettingsPage.tsx`.
- **Blocks production deployment:** **No**

---

### Medium Severity Findings

#### Finding M1: Build-Time `GEMINI_API_KEY` Exposure in `vite.config.ts`
- **Severity:** Medium
- **Evidence from source code:** `vite.config.ts:14-17` defines `'process.env.API_KEY': JSON.stringify(env.GEMINI_API_KEY)` and `'process.env.GEMINI_API_KEY': JSON.stringify(env.GEMINI_API_KEY)`.
- **Impact:** If `GEMINI_API_KEY` is present in `.env` during `npm run build` (or Docker image build), Vite embeds the secret API key into the public frontend JavaScript bundle even though `server.ts` invokes Gemini server-side.
- **Recommended fix:** Remove `GEMINI_API_KEY` definitions from `vite.config.ts` so the key remains strictly server-side in Node `process.env`.
- **Blocks production deployment:** **No**

#### Finding M2: Public Device Screenshot Endpoint & Unauthenticated Device Registration/Heartbeat
- **Severity:** Medium
- **Evidence from source code:** `server.ts:4578` (`app.get('/api/devices/:id/screenshot', ...)` has no `authenticateToken` middleware), `server.ts:5095` (`/api/devices/register`), and `server.ts:5151` (`/api/devices/heartbeat`). Also `server.ts:5374` uses `deviceId` in `path.join(screenshotDir, "${deviceId}.jpg")` from a DB-verified token.
- **Impact:** Anyone who guesses/enumerates a device ID can view device screen captures without logging in.
- **Recommended fix:** Require `authenticateToken` + `requireAdmin` on `GET /api/devices/:id/screenshot` and rate-limit `/api/devices/register`.
- **Blocks production deployment:** **No**

#### Finding M3: UI vs Backend Feature Mismatches (MPEG-DASH, H.265/AV1, Audio Loudnorm, Simulated Stats, Stubbed Updates)
- **Severity:** Medium
- **Evidence from source code:** `vps-deployment/transcode.sh:302-339` hardcodes `libx264` + `-c:a copy` + `-f hls` (ignoring H.265/AV1, `isOriginal`, `audioNormalize`, and generating no `.mpd`); checked-in `nginx.conf` has no `/dash/` block; `server.ts:2819-2830` (`/api/update/check`) returns hardcoded version strings (`1.2.4` -> `1.3.0`); `server.ts:4128` (`/api/system/stats`) returns hardcoded `diskUsagePct: 34.2` and static container list; `server.ts:4208` (`/api/ai/thumbnail`) returns a static Unsplash URL.
- **Impact:** Operators enabling DASH or H.265/loudnorm in the UI get silent H.264/HLS behavior or 404 DASH playback; system stats and update checks mislead operators with static values.
- **Recommended fix:** Align UI toggles and `/api/system/stats` / `/api/update/check` with actual backend capabilities and real `df`/Docker telemetry.
- **Blocks production deployment:** **No**

#### Finding M4: External CDN Runtime Dependency in Dashboard (`index.html`, `StreamPlayer.tsx`, `StreamTestHub.tsx`)
- **Severity:** Medium
- **Evidence from source code:** `index.html:8` loads `https://cdn.tailwindcss.com`; `components/StreamPlayer.tsx:1825,1846` and `components/StreamTestHub.tsx:445,512` load `hls.js@1.5.8` and `dashjs@4.7.1` from `cdn.jsdelivr.net`.
- **Impact:** Offline/air-gapped LAN installations lose UI styling and browser video playback whenever external internet access or jsDelivr is unavailable.
- **Recommended fix:** Bundle Tailwind CSS at build time (`@tailwindcss/vite` / PostCSS) and install `hls.js` as a local npm dependency.
- **Blocks production deployment:** **No**

#### Finding M5: Unquoted Variant Names/Presets Passed to Generated Shell Script in `transcode.sh` & Missing Concurrency Caps
- **Severity:** Medium
- **Evidence from source code:** `vps-deployment/transcode.sh:285-343` interpolates `v.encoderPreset` and `v.name` from `/api/rtmp/transcode-config/:key` into `/tmp/ffmpeg_cmd_${STREAM_KEY}.sh` executed via `bash`. Also `transcode.sh` spawns up to 4 concurrent `libx264` streams without `-threads` limits or active-stream caps.
- **Impact:** Malformed profile metadata could break FFmpeg invocation, and multiple simultaneous 1080p ABR streams on a small VPS can saturate 100% CPU and cause OOM/frame drops.
- **Recommended fix:** Invoke `ffmpeg` via `child_process.spawn` (`shell: false`) or strictly validate/quote `v.name` and `encoderPreset` against allowlists, and add `-threads` or server-side concurrent transcode limits.
- **Blocks production deployment:** **No**

---

### Low Severity Findings

#### Finding L1: `Dockerfile` Excludes `streampulse-universal-installer/` & `README`/Version Drift
- **Severity:** Low
- **Evidence from source code:** `vps-deployment/Dockerfile:39-57` copies `package*.json`, `dist/`, `data/`, and `vps-deployment/*`, omitting `streampulse-universal-installer/`. `streampulse-universal-installer/VERSION` is `2.4.1`, while `logo/player.html:946` reports `2.5.2-universal` and `/api/update/check` reports `1.2.4`. `package.json` uses React `^19.2.4` while docs/specs originally referenced React 18.
- **Impact:** Containerized backend relies solely on `server/rpiUniversalTemplates.ts` rather than live `streampulse-universal-installer/` files, creating maintenance drift risk; version numbers across endpoints differ.
- **Recommended fix:** Copy `streampulse-universal-installer/` in `Dockerfile` (or remove duplicate filesystem lookup) and unify version strings across `package.json`, `VERSION`, and `player.html`.
- **Blocks production deployment:** **No**

#### Finding L2: In-Memory Backup Serialization & Unescaped `STREAM_KEY` Check Order in `transcode.sh`
- **Severity:** Low
- **Evidence from source code:** `server/backupSystem.ts:248-324` buffers full DB dump + tar + gzip in memory (`JSON.stringify`, `Buffer.concat`, `zlib.gzipSync`). `vps-deployment/transcode.sh:10` assigns `STREAM_KEY=$1` under `set -euo pipefail` before line 20 checks `[ -z "$STREAM_KEY" ]`. `server.ts:3740` falls back to a hardcoded IP literal if `Host` header is absent.
- **Impact:** Very large `audit_logs` tables increase backup heap spikes; invoking `transcode.sh` with zero args exits at line 10 with an unbound-variable message rather than line 20; missing `Host` headers fall back to a stale hardcoded IP.
- **Recommended fix:** Use `STREAM_KEY="${1:-}"` in `transcode.sh:10`, remove the stale fallback IP in `server.ts:3740`, and monitor memory or stream large backup dumps over time.
- **Blocks production deployment:** **No**

---

## 4. Prioritized Remediation Summary

### 1. Critical Blockers (Must Resolve Before Production Launch)
1. **Guard `POST /api/setup/complete` (`server.ts:2104`):** Enforce HTTP `403` once `setupCompleted === true` or an admin exists (and block externally in Nginx immediately).
2. **Fix `server/db.ts:590` Password Reset Logic:** Stop overwriting rotated `admin` passwords back to the default on restart when `ADMIN_PASSWORD` is unset (and always set explicit `ADMIN_PASSWORD` + `ADMIN_PASSWORD_RESET=false`).
3. **Fix `vps-deployment/install.sh` `nginx.conf` Generation:** Preserve `on_publish`, `on_publish_done`, `push rtmp://127.0.0.1/live;`, `exec_publish`, `root /var/www;`, and `Cache-Control: no-cache` on `.ts`/`.m4s` segments, and print `/ingest`.
4. **Fix `vps-deployment/docker-compose.yml` Persistence & Secrets:** Bind `../data:/app/data` and `../backups:/app/backups`, load secrets via `env_file: ../.env` / `${VAR}`, and remove hardcoded secrets.
5. **Upgrade Vulnerable Dependencies:** Patch `proxy-addr` (Critical), `ws` (High), and `body-parser` (High) via dependency updates.
6. **Fix Host Maintenance Scripts:** Update `backup.sh`, `restore.sh`, `update.sh`, and `repair.sh` to target `streampulse_db` with `.env` credentials, and remove non-TTY auto-confirm in `uninstall.sh` / `restore.sh`.

### 2. High-Priority Issues
1. Bind `5432` and `3000` to `127.0.0.1` (or remove public port mappings) and remove `ufw allow 3000/tcp` from `install.sh`.
2. Protect `/api/rtmp/*` via internal secret or `127.0.0.1` Nginx restriction; restrict wildcard CORS (`*`) to public Pi discovery and HLS routes only.
3. Require `currentPassword` in `POST /api/settings/security/update`, validate `user.status !== 'disabled'` in `authenticateToken`, and rate-limit `/api/auth/login`.
4. Replace shell `exec()` interpolation in SSL/system routes with `execFile()`, validate domains strictly, and propagate command failures instead of returning `success: true`.
5. Add `restart: always` to `certbot` in `docker-compose.yml`.
6. Confine backup filenames in `server/backupSystem.ts` (`path.basename` + `BACKUP_DIR` prefix check) and fix/remove dead `/api/backup/db` calls in `SettingsPage.tsx`.

### 3. Recommended Improvements
1. Remove `GEMINI_API_KEY` from `vite.config.ts` build-time `define`.
2. Add `authenticateToken` + `requireAdmin` to `GET /api/devices/:id/screenshot`.
3. Bundle Tailwind CSS and `hls.js` locally instead of relying on public CDNs.
4. Remove or implement MPEG-DASH / H.265 / `loudnorm` / `/api/update/check` / real disk metrics so UI controls match actual backend behavior.
5. Copy `streampulse-universal-installer/` into `Dockerfile` and add FFmpeg `-threads` / concurrent stream limits for multi-stream CPU stability.

---

## 5. Pre-Deployment Checklist (Fresh Ubuntu 24.04 VPS)

- [ ] Provision Ubuntu 24.04 LTS VPS sized appropriately (minimum 4 vCPUs / 4 GB RAM for multi-bitrate `libx264` ABR transcoding; 40+ GB SSD).
- [ ] Configure DNS `A` record pointing to the VPS IP if deploying with HTTPS/Domain Mode.
- [ ] Apply Critical Blockers #1–#6 (or apply manual mitigations before booting containers):
  - [ ] Ensure `vps-deployment/docker-compose.yml` mounts `../data:/app/data` and `../backups:/app/backups`.
  - [ ] Ensure `certbot` has `restart: always` in `docker-compose.yml`.
  - [ ] Set strong unique `JWT_SECRET`, `DB_PASSWORD`, `ADMIN_USERNAME`, `ADMIN_PASSWORD`, and `ADMIN_PASSWORD_RESET=false` (never leave `ADMIN_PASSWORD` empty).
  - [ ] Set `STORAGE_MODE=postgres` (never `auto`).
  - [ ] Verify `vps-deployment/nginx.conf` `application ingest` contains `on_publish`, `on_publish_done`, `push rtmp://127.0.0.1/live;`, `exec_publish /usr/local/bin/transcode.sh $name;`, and `Cache-Control: no-cache` on both `.m3u8` and `.ts`/`.m4s`.
  - [ ] Restrict `5432` and `3000` in `docker-compose.yml` and UFW (`22`, `80`, `443`, `1935` open; `3000` and `5432` closed externally).
  - [ ] Add Nginx `deny all;` rules externally for `/api/rtmp/*`, `/stat`, and (immediately after setup) `POST /api/setup/complete`.

---

## 6. Post-Deployment Verification Checklist

- [ ] **Container & Process Health:** `docker compose ps` shows `streampulse_manager`, `streampulse_db` (`healthy`), and `streampulse_certbot` all `Up`.
- [ ] **Health & Setup Lock:** `curl -s http://127.0.0.1:3000/api/health` returns `{"status":"ok"}`; complete Setup Wizard; verify external `POST https://<HOST>/api/setup/complete` returns `403` / `404` (blocked at Nginx).
- [ ] **External Port Exposure Check:** From an outside host, verify ports `3000` and `5432` are refused/filtered while `80`/`443` and `1935` respond.
- [ ] **Admin Password Persistence Test:** Rotate admin password, run `docker compose restart streampulse`, and verify the new password still logs in (confirming default password did not return).
- [ ] **RTMP Publish -> HLS -> Stop -> Reconnect Test:**
  - [ ] Publish from OBS Studio to `rtmp://<HOST>:1935/ingest` with a valid `stream_key`.
  - [ ] Confirm dashboard transitions to `LIVE` within ~5 seconds and `/hls/<stream_key>/master.m3u8` returns HTTP `200` with `Cache-Control: no-cache`.
  - [ ] Stop OBS stream -> confirm dashboard returns to `OFFLINE` and `/var/www/hls/<stream_key>` cleans up.
  - [ ] Restart OBS stream -> confirm clean reconnection in both React dashboard (`StreamPlayer`) and Raspberry Pi kiosk (`player.html`) with no stale `.ts` chunk errors.
- [ ] **Persistence Across Rebuild & Reboot Test:** Create an `.spb` backup in **Backup & Recovery**, run `docker compose up -d --force-recreate`, and confirm users, streams, settings, and `.spb` backup files remain intact; test VPS `reboot` recovery (`streampulse_manager`, `streampulse_db`, `streampulse_certbot` all start automatically).
