# StreamPulse Security Architecture, Audit Findings & Hardening Guide

This document describes StreamPulse's authentication/authorization controls, **exact verified default secrets**, **critical security vulnerabilities present in the current codebase**, and mandatory production hardening steps.

---

## 1. Authentication & Authorization Model

- **Password Hashing:** `bcryptjs` with 10 salt rounds (`users.password_hash`).
- **JWT Sessions:** `jsonwebtoken` HS256 tokens valid for `24h`, transmitted via `Authorization: Bearer <token>`.
- **Role-Based Access Control (`server.ts`):**
  - `authenticateToken`: Verifies JWT, fetches user from DB, and confirms `status !== 'disabled'`.
  - `requireAdmin`: Enforces `req.user.role === 'admin'`.
  - `requireStreamOwnership`: Allows `admin` or the user owning/assigned to the target stream.
- **Account Lock / Reset Enforcement:** Forced password resets are tracked in `./data/forced_resets.json` (`ADMIN_PASSWORD_RESET=true` by default on initial seed).
- **Host Network Hardening (`vps-deployment/install.sh`):** Configures Fail2Ban (`sshd` jail) and UFW firewall on Ubuntu 24.04.

---

## 2. Hardcoded Fallback Secrets & Default Credentials (Verify Before Production!)

| Component | Fallback When Unconfigured | Where Defined |
|---|---|---|
| `JWT_SECRET` | `'streampulse_default_secret_key_98451023'` | `server.ts:22` |
| `postgres_db` Defaults | `${DB_USER:-streampulse_admin}`, `${DB_NAME:-streampulse}`, `${DB_PASSWORD:-}` | `vps-deployment/docker-compose.yml` (interpolated from `../.env`) |
| Seeded Admin Fallback | `admin` / `admin123` (when `ADMIN_USERNAME`/`ADMIN_PASSWORD` unset on initial seed only) | `server/db.ts` |
| Legacy SQL Seed Hash | `$2a$10$Xm3C0H5gLqGz7uB7wF8pZeGbyhS6F1mP689S5fV/M4V8L5Yn4O7yW` | `vps-deployment/schema.sql:37` (replaced by `db.ts` on boot) |

> **Deployment Note:** `vps-deployment/install.sh` generates randomized `JWT_SECRET`, `DB_PASSWORD`, and initial `ADMIN_PASSWORD` into root `.env` (`chmod 600`) with `ADMIN_PASSWORD_RESET=false` and links `vps-deployment/.env -> ../.env`. Always pass `--env-file ../.env` when invoking `docker compose` manually without the symlink.

---

## 3. Remediated Blockers & Remaining Security Hardening Items

### Remediated Controls
- **`POST /api/setup/complete` (`server.ts`):** Authoritatively locked (`403`) once `setupCompleted === true` in memory or DB `app_settings`; updates sole bootstrap admin in-place without deleting streams; requires Admin JWT (`401`/`403`) if users or rotated admin credentials already exist prior to setup completion.
- **Restart Password Stability (`server/db.ts`):** Existing valid admin password hashes are preserved across restarts even when `ADMIN_PASSWORD` is unset, unless `ADMIN_PASSWORD_RESET=true`.
- **Network Port Exposure (`docker-compose.yml` & `install.sh`):** Host ports `3000` and `5432` are bound to `127.0.0.1` only and `install.sh` no longer opens `3000/tcp` in UFW.
- **Non-Interactive Uninstall Guard (`uninstall.sh` & `restore.sh`):** Non-TTY execution aborts safely unless explicit confirmation flags (`--yes --confirm-uninstall` / `--yes`) are passed.
- **Runtime npm Vulnerabilities:** `npm audit --omit=dev` reports **0 vulnerabilities** (`ws@8.23.1`, `proxy-addr@2.0.8`, `body-parser@2.4.0`, `qs@6.17.1`, `protobufjs@7.6.6`).

### Remaining Hardening Recommendations
1. **Self-Service Password/Username Update Without `currentPassword` (`POST /api/settings/security/update`, `server.ts:2024`):** Any authenticated user can change their own password or username via `/api/settings/security/update` without supplying `currentPassword` (whereas `/api/user/profile` requires `currentPassword`).
2. **Unauthenticated RTMP Webhook Endpoints (`/api/rtmp/*`, `server.ts`):** `/api/rtmp/publish`, `/api/rtmp/publish_done`, and `/api/rtmp/transcode-config/:key` rely on internal loopback origin. Restrict `/api/rtmp/*` and `/stat` in Nginx (`location ^~ /api/rtmp/ { allow 127.0.0.1; deny all; }`).
3. **Command Execution in SSL Endpoints (`POST /api/settings/ssl/*`, `server.ts`):** `/api/settings/ssl/letsencrypt` and `/api/settings/ssl/reissue` pass `domain`/`email` strings into Node `exec()`. Restrict admin access strictly to trusted operators.
4. **Vite Build-Time `GEMINI_API_KEY` Exposure (`vite.config.ts:14–17`):** `vite.config.ts` defines `'process.env.API_KEY'` and `'process.env.GEMINI_API_KEY'` into the client bundle if `GEMINI_API_KEY` is present during `npm run build`. Keep `GEMINI_API_KEY` empty during frontend builds.
5. **Public Device Screenshot Route (`GET /api/devices/:id/screenshot`, `server.ts`):** Lacks `authenticateToken`; restrict externally if screenshots contain sensitive content.

---

## 4. Mandatory Production Security Checklist

- [ ] Verify strong random `JWT_SECRET`, `DB_PASSWORD`, and initial `ADMIN_PASSWORD` in `.env` (`chmod 600 .env`) and link/pass `--env-file ../.env` for Docker Compose.
- [ ] Run initial Setup Wizard immediately on deployment and confirm `GET /api/setup/status` returns `{"completed":true}` (`POST /api/setup/complete` returns `403`).
- [ ] Block external access to `/api/rtmp/*` and `/stat` in Nginx.
- [ ] Confirm UFW allows only `22/tcp`, `80/tcp`, `443/tcp`, `1935/tcp` (with `3000` and `5432` bound to `127.0.0.1`).
- [ ] Enable HTTPS via Let's Encrypt on a real domain (`443/tcp`) rather than running admin sessions over unencrypted HTTP.
- [ ] Keep `AI_ENABLED=false` unless Gemini integration is required, and never bake `GEMINI_API_KEY` into Vite build-time `.env` files.
