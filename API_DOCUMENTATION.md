# StreamPulse REST API & WebSocket Documentation

All routes listed below are verified directly against `server.ts`.

- **Base URL:** `http://<HOST>:3000` (or `http(s)://<HOST>` via Nginx `/api/` reverse proxy)
- **Authentication:** `Authorization: Bearer <JWT_TOKEN>` (signed with `JWT_SECRET`, 24h expiry)
- **CORS:** Global `/api` Express middleware sets `Access-Control-Allow-Origin: *`, `Access-Control-Allow-Methods: GET, POST, PUT, DELETE, HEAD, OPTIONS`, `Access-Control-Allow-Headers: *`, and responds `204` to `OPTIONS` preflight requests (supporting `file://` Raspberry Pi kiosks).

---

## 1. Health & Initial Setup

| Method | Path | Auth | Verified Request / Response Behavior |
|---|---|---|---|
| `GET` | `/api/health` | Public | Returns exact JSON `{"status":"ok"}`. |
| `GET` | `/api/setup/status` | Public | Returns `{"completed": boolean}`. |
| `POST` | `/api/setup/complete` | **Initial-Setup Only (Locked `403` Once Completed; Admin JWT Required If Pre-Configured)** | Body: `{ username, password, sslOption, timezone }`. Updates bootstrap admin in-place (preserving user ID and owned streams), marks `setupCompleted: true`, and returns `{ success: true, message }`. Returns `403` once setup is completed, and `401`/`403` if existing users/rotated admin credentials already exist prior to setup completion. |

---

## 2. Authentication & Profile

| Method | Path | Auth | Notes |
|---|---|---|---|
| `POST` | `/api/auth/register` | Public | Returns `403` (public registration is disabled). |
| `POST` | `/api/auth/login` | Public | Body: `{ username, password }`. Returns `{ token, user: { id, username, role, createdAt, status, assigned_stream_id, mustResetPassword } }`. |
| `POST` | `/api/auth/logout` | Authenticated | Logs audit entry and returns `{ message }`. |
| `GET` | `/api/auth/me` | Authenticated | Returns current authenticated user metadata. |
| `GET` | `/api/admin/profile` | Admin | Returns admin profile details. |
| `PUT` / `POST` | `/api/admin/profile` & `/api/admin/profile/update` | Admin | Updates admin `username`, `display_name`, or password. |
| `GET` | `/api/user/profile` | Authenticated | Returns current user's profile, assigned stream, and recent login history. |
| `PUT` / `POST` | `/api/user/profile` & `/api/user/profile/update` | Authenticated | Updates user `display_name` or password (requires `currentPassword` when changing password). |

---

## 3. Users (Admin Only)

| Method | Path | Auth | Notes |
|---|---|---|---|
| `GET` | `/api/users` | Admin | Lists all users (with forced-reset flags, omitting `password_hash`). |
| `POST` | `/api/users` | Admin | Creates a user (`username`, `password`, `role`, `status`, `assigned_stream_id`). |
| `PUT` | `/api/users/:id` | Admin | Updates user fields, status (`enabled`/`disabled`), stream assignment, or password reset. |
| `DELETE` | `/api/users/:id` | Admin | Deletes a user (cascade-deletes owned streams in PostgreSQL). |

---

## 4. Streams & RTMP Webhooks

| Method | Path | Auth | Notes |
|---|---|---|---|
| `GET` | `/api/streams` | Authenticated | Admins receive all streams; non-admins receive assigned stream. Augmented with `resolveRuntimeEndpoint()` URLs (`rtmpUrl` `/ingest`, `hlsUrl`, `dashUrl`). |
| `POST` | `/api/streams` | Authenticated | Creates a stream (`title`, `broadcaster`, `resolution`, `bitrate`, etc.). Non-admins receive server default transcode profiles. |
| `PUT` | `/api/streams/:id` | Authenticated + Ownership | Updates stream settings, `channel_id`, audio flags, and `profiles_json`. |
| `DELETE` | `/api/streams/:id` | Admin | Deletes stream. |
| `DELETE` | `/api/streams/:streamId/profiles/:profileId` | Authenticated + Ownership | Removes a specific transcode profile from `profiles_json`. |
| `POST` | `/api/streams/:id/regenerate` | Authenticated + Ownership | Generates a new unique `stream_key`. |
| `POST` | `/api/streams/:id/toggle` | Authenticated + Ownership | Toggles stream status. |
| `POST` | `/api/streams/:id/enable`, `/api/streams/enable` | Authenticated + Ownership | Enables a disabled stream (sets status to `'offline'`). |
| `POST` | `/api/streams/:id/disable`, `/api/streams/disable` | Authenticated + Ownership | Marks stream `'disabled'` and resets `viewers = 0` in DB (does not kill running FFmpeg directly). |
| `POST` | `/api/streams/preview-command` | Authenticated | Returns preview FFmpeg command string for UI display. |
| `GET` | `/api/test/stream` | Authenticated | Inspects local HLS/DASH files & playlist readiness for a stream key. |
| `GET` | `/api/rtmp/transcode-config/:key` | **Public (Nginx/FFmpeg)** | Returns active ABR profiles & audio metadata consumed by `/usr/local/bin/transcode.sh`. |
| `POST` | `/api/rtmp/publish` | **Public (Nginx Callback)** | Validates `req.body.name` (`stream_key`), rejects `disabled`/unknown keys (`403`), sets status `'live'`, emits WebSocket update. |
| `POST` | `/api/rtmp/publish_done` | **Public (Nginx Callback)** | Sets stream `'offline'`, resets `viewers = 0`, emits WebSocket update. |

---

## 5. Stream Discovery & Raspberry Pi Player API

| Method | Path | Auth | Notes |
|---|---|---|---|
| `GET` | `/api/stream/active`, `/api/stream/discovery`, `/api/stream/active-stream`, `/api/rpi-player/stream-info`, `/api/rpi-player/active-stream` | Public | Query `?channel=<channelId>` (defaults to `channel1`). Returns `{ active: boolean, live: boolean, status, streamKey, hlsUrl, masterPlaylist, ... }` used by Pi kiosks and `/watch`. |
| `GET` | `/api/stream/health`, `/api/stream/health/:streamKey`, `/api/stream/status`, `/api/stream/status/:streamKey` | Public | Returns live/offline status and playlist availability on disk. |
| `GET` | `/api/rpi-player/version` | Public | Reads `./streampulse-universal-installer/VERSION` (falls back `'2.4.1'`). Returns JSON when `Accept: application/json`, else `text/plain`. |
| `GET` | `/api/rpi-player/motion-logo` | Public | Streams offline video from `./data/media/motion_logo.mp4`, `./public/motion_logo.mp4`, or `/opt/streampulse/media/motion_logo.mp4`. |
| `GET` | `/api/rpi-player/config` | Authenticated | Returns `./data/rpi_player_config.json`. |
| `POST` | `/api/rpi-player/config` | Admin | Updates Raspberry Pi installer defaults. |
| `POST` | `/api/rpi-player/status` | Public (Pi Heartbeat) | Receives player status telemetry (`player_version`, `channel`, `state`). |
| `GET` | `/api/rpi-player/universal-install` (aliases: `/api/rpi-player/script/universal-install`, `/api/rpi-player/universal-install.sh`) | Public | Serves `streampulse-universal-installer/full-install.sh` (or `server/rpiUniversalTemplates.ts` fallback inside Docker). |
| `GET` | `/api/rpi-player/script/set-channel`, `/api/rpi-player/script/universal-validate`, `/api/rpi-player/script/universal-diagnose`, `/api/rpi-player/full-install`, `/api/rpi-player/script/*` | Public | Serves Pi provisioning, validation, diagnostics, and legacy kiosk scripts (`setup`, `systemd`, `autostart`, `autoupdate`, `kiosk-*`). |
| `GET` | `/player/:streamKey?`, `/watch/:streamKey?`, `/live/:streamKey?`, `/play/:streamKey?`, `/rpi-kiosk` | Public | Serves standalone browser/kiosk HTML playback pages. |

---

## 6. Network, SSL, Settings, System & Updates

| Method | Path | Auth | Notes |
|---|---|---|---|
| `GET` | `/api/network/details`, `/api/settings/network` | Authenticated | Returns resolved runtime endpoint, LAN/Public IPs, and deployment mode. |
| `POST` | `/api/settings/network` | Admin | Saves `deploymentMode` (`auto`, `lan`, `public`, `domain`), `domain`, `manualIp`, etc. |
| `POST` | `/api/settings/security/update` | Authenticated | Updates credentials; admin can target `targetUserId` or `forceReset`. **Security Note:** Does not require `currentPassword` when updating own password. |
| `POST` | `/api/settings/domain/validate` | Admin | Validates domain string and checks DNS resolution. |
| `GET` | `/api/settings/domain/verify` | Admin | Verifies DNS A-record alignment against server public IP. |
| `GET` | `/api/settings/ssl/status` | Authenticated | Reports SSL certificate configuration/status. |
| `POST` | `/api/settings/ssl/letsencrypt`, `/api/settings/ssl/renew`, `/api/settings/ssl/reissue`, `/api/settings/ssl/remove` | Admin | Triggers Certbot commands (note: runs shell `exec()`). |
| `GET` | `/api/settings/streaming` | Authenticated | Returns global streaming defaults. |
| `POST` | `/api/settings/streaming` | Admin | Updates global streaming defaults. |
| `GET` / `POST` | `/api/preferences` | Authenticated | Gets/sets `dashboard_preferences` in DB. |
| `GET` | `/api/system/logs` | Authenticated | Returns recent server/system log buffer. |
| `GET` | `/api/system/stats` | Admin | Returns real OS CPU/RAM/uptime telemetry (note: bandwidth & `diskUsagePct: 34.2` & `dockerContainers` include simulated/static values). |
| `POST` | `/api/system/control` | Admin | Runs service actions (`restart`, `nginx_reload`, etc.). |
| `GET` | `/api/diagnostics/run` | Authenticated | Runs internal DB, filesystem, and Nginx/FFmpeg binary checks. |
| `GET` | `/api/update/check` | Authenticated | **Stub:** Currently returns static `{ installedVersion: '1.2.4', latestVersion: '1.3.0', ... }`. |
| `POST` | `/api/update/execute` | Admin | Executes update workflow. |

---

## 7. Backups & Audit Logs (Admin Only)

| Method | Path | Auth | Notes |
|---|---|---|---|
| `GET` | `/api/admin/backups` | Admin | Lists `.spb` archives in `./backups/` and scheduler settings. |
| `POST` | `/api/admin/backup/now`, `/api/admin/backup/scheduled-now` | Admin | Creates a `.spb` snapshot archive. |
| `POST` | `/api/admin/backup/verify/:filename` | Admin | Verifies tar/gzip `.spb` archive integrity. |
| `POST` | `/api/admin/backup/restore` | Admin | Restores database/settings from an `.spb` backup. |
| `DELETE` | `/api/admin/backup/:filename` | Admin | Deletes a backup archive. |
| `GET` | `/api/admin/backup/download/:filename` | Admin | Downloads `.spb` archive. |
| `POST` | `/api/admin/backup/upload` | Admin | Raw binary upload (`limit: 250mb`) of an `.spb` archive. |
| `PUT` | `/api/admin/backup/settings` | Admin | Updates schedule frequency (`manual|hourly|daily|weekly`) and retention count. |
| `GET` | `/api/backup/export`, `POST` `/api/backup/import`, `POST` `/api/backup/stream-settings`, `POST` `/api/backup/users`, `POST` `/api/backup/channels` | Admin | JSON export/import helpers. *(Note: `SettingsPage.tsx` also attempts `/api/backup/db` and `/api/backup/restore`, which do not exist in `server.ts`.)* |
| `GET` | `/api/admin/audit-logs` | Admin | Paginated/filtered audit logs. |
| `GET` | `/api/admin/audit-logs/export` | Admin | Exports audit logs (`csv` or `json`). |
| `PUT` | `/api/admin/audit-logs/retention` | Admin | Updates `audit_retention_days`. |
| `POST` | `/api/admin/audit-logs/cleanup` | Admin | Purges logs older than retention window. |

---

## 8. Devices, Groups, Schedules & Agent Pairing

| Method | Path | Auth | Notes |
|---|---|---|---|
| `GET`, `POST` | `/api/devices` | Admin | Lists or creates device records. |
| `GET`, `PUT`, `DELETE` | `/api/devices/:id` | Admin | Gets, updates, or removes a device. |
| `POST` | `/api/devices/pair` | Admin | Pairs a device via 6-character `pairing_code`. |
| `POST` | `/api/devices/:id/command` | Admin | Sends command (`play`, `stop`, `reboot`, `screenshot`, `volume`, etc.) via WebSocket / queue. |
| `POST` | `/api/devices/:id/config`, `/api/devices/:id/ota-update` | Admin | Updates device player/network config or triggers OTA update. |
| `GET` | `/api/devices/:id/logs`, `/api/devices/:id/history` | Admin | Returns device logs or playback history. |
| `GET` | `/api/devices/:id/screenshot` | **Public (No Auth)** | Returns latest screenshot payload/URL for device `:id`. |
| `GET`, `POST`, `PUT`, `DELETE` | `/api/device-groups`, `/api/device-groups/:id` | Admin | Manages device groups. |
| `POST`, `DELETE` | `/api/device-groups/:id/members`, `/api/device-groups/:id/members/:deviceId` | Admin | Adds/removes group members. |
| `POST` | `/api/device-groups/:id/command` | Admin | Broadcasts command to all devices in a group. |
| `GET`, `POST`, `DELETE` | `/api/devices/schedules`, `/api/devices/schedules/:id` | Admin | Manages time-based device/group playback schedules. |
| `POST` | `/api/devices/register` | Public (Agent) | Device agent registers and receives/refreshes a 6-char `pairing_code`. |
| `POST` | `/api/devices/heartbeat` | Public (Agent) | Submits CPU/RAM/temp telemetry and receives queued commands. |

---

## 9. Optional AI Routes (`AI_ENABLED=true`)

Registered only when `process.env.AI_ENABLED === 'true'`:
- `POST /api/ai/analyze` (Authenticated): Calls Gemini model **`gemini-3.5-flash`** for stream configuration/log analysis.
- `POST /api/ai/moderator` (Authenticated): Calls Gemini model **`gemini-3.5-flash`** for chat/stream moderation checks.
- `POST /api/ai/thumbnail` (Authenticated): **Static stub** — returns a static Unsplash image URL (does not invoke Imagen/Gemini image generation).

---

## 10. WebSocket Interface

Express attaches a `ws` `WebSocketServer` to the same HTTP server on port `3000`:
- **Admin Dashboard Clients:** Send `{ type: 'auth', token: '<JWT>' }` to receive live broadcasts (`stream_status_changed`, `device_updated`, `device_log`).
- **Device Agents:** Connect with device credentials and emit `device_heartbeat`, `device_log`, and command acknowledgements.
