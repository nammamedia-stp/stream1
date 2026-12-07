# StreamPulse Troubleshooting Guide

Diagnose common issues across RTMP ingest, FFmpeg transcoding, PostgreSQL startup, Docker Compose scripts, browser playback, and Raspberry Pi kiosks.

---

## 1. OBS Connects, But Dashboard Stays `OFFLINE` / No HLS Created

**Symptom:** OBS shows a green bitrate indicator, but `/hls/<stream_key>/master.m3u8` returns `404` and the stream remains `offline`.

**Root Causes & Fixes:**
1. **OBS Using `/live` Instead of `/ingest`:**
   - Check OBS **Settings -> Stream -> Server**. It MUST be `rtmp://<HOST>:1935/ingest` (never `/live`).
2. **Missing RTMP Webhooks (`on_publish` / `on_publish_done`) in Custom `nginx.conf`:**
   - Verify active container config:
     ```bash
     docker exec streampulse_manager grep -n -A 15 "application ingest" /etc/nginx/nginx.conf
     ```
   - Ensure it contains:
     ```nginx
     on_publish http://127.0.0.1:3000/api/rtmp/publish;
     on_publish_done http://127.0.0.1:3000/api/rtmp/publish_done;
     push rtmp://127.0.0.1/live;
     exec_publish /usr/local/bin/transcode.sh $name;
     ```
   - If using custom Nginx edits, restore `vps-deployment/nginx.conf` (or re-run `install.sh`), copy it into `streampulse_manager`, test, and reload:
     ```bash
     docker cp vps-deployment/nginx.conf streampulse_manager:/etc/nginx/nginx.conf
     docker exec streampulse_manager nginx -t && docker exec streampulse_manager nginx -s reload
     ```
3. **Stream Disabled or Key Mismatch:**
   - Check Node logs (`docker compose -f vps-deployment/docker-compose.yml --env-file .env logs -f streampulse`) for `[RTMP] Rejected publish`.

---

## 2. Server Crashes on Boot (`Unsupported STORAGE_MODE` or PostgreSQL Errors)

**Symptom:** Backend fails to start with `Unsupported STORAGE_MODE: auto` or database connection errors.

**Root Causes & Fixes:**
1. **Invalid `STORAGE_MODE`:** `server/db.ts` **only** accepts `STORAGE_MODE=postgres` (default) or `STORAGE_MODE=json`. Change `.env` / Compose `environment:` from `auto` to `postgres` or `json`.
2. **Missing Required `DB_*` Variables:** In `postgres` mode, `DB_HOST`, `DB_USER`, `DB_PASSWORD`, and `DB_NAME` are all mandatory. `DATABASE_URL` and `DB_FALLBACK` are ignored.
3. **Postgres Retries Exhausted:** `db.ts` retries 60 times (exponential backoff up to 10s/try) and exits fatally if `streampulse_db` is unreachable. Check DB container health:
   ```bash
   docker compose -f vps-deployment/docker-compose.yml --env-file .env ps
   docker logs streampulse_db
   ```

---

## 3. `docker compose` Ignores `.env` Changes

**Symptom:** You updated `JWT_SECRET` or `DB_PASSWORD` in `.env`, ran `docker compose up -d`, and containers still use old/default values.

**Cause:** `docker compose` looks for `.env` in the same directory as `docker-compose.yml` (`vps-deployment/.env`) for `${VAR}` interpolation unless `--env-file ../.env` is passed or `vps-deployment/.env` is symlinked to `../.env`.
**Fix:** Ensure the symlink exists and recreate containers with `--env-file ../.env`:
```bash
ln -sf ../.env vps-deployment/.env
cd vps-deployment && docker compose --env-file ../.env up -d --force-recreate
```

---

## 4. `backup.sh` / `restore.sh` / `update.sh` / `repair.sh` Fail Against PostgreSQL

**Symptom:** Running maintenance scripts fails to locate `streampulse_db` or connect to PostgreSQL.

**Fix:** Ensure `../.env` exists (`DB_USER`, `DB_NAME`, `STORAGE_MODE=postgres`) and the `streampulse_db` container is running (`docker compose --env-file ../.env ps`), then run `sudo bash vps-deployment/backup.sh`. Note that `restore.sh` requires interactive confirmation or `--yes` when executed non-interactively.

---

## 5. `Settings` Backup Buttons Return 404

**Symptom:** Clicking DB backup/restore buttons inside **Settings** fails.

**Cause:** `components/SettingsPage.tsx` calls `/api/backup/db` and `/api/backup/restore`, which do not exist in `server.ts`.
**Fix:** Use the **Backup & Recovery** navigation page (`BackupRecovery.tsx`), which uses `/api/admin/backups`, `/api/admin/backup/now`, and `/api/admin/backup/restore`.

---

## 6. Browser DASH Playback Fails (`404` on `.mpd`) or H.265/Loudnorm Ignored

**Symptom:** Switching the player toggle to DASH fails with 404, or selecting H.265/loudnorm produces H.264 AAC output.

**Cause:** `vps-deployment/transcode.sh` outputs **HLS only** (`libx264` + `-c:a copy`) and checked-in `vps-deployment/nginx.conf` has no `/dash/` location. Keep player preview on **HLS**.

---

## 7. Raspberry Pi Kiosk Issues

1. **Pi Stuck on Offline Motion Logo While Stream Is Live:**
   - Test discovery from the Pi:
     ```bash
     curl -i "http://<SERVER_IP>/api/stream/active?channel=channel1"
     ```
   - Ensure CORS headers (`Access-Control-Allow-Origin: *`) are present on both `/api/stream/active` and `/hls/.../*.m3u8`.
   - If the VPS uses Domain Mode (`http://` -> `301 https://`), ensure `/opt/streampulse/config/streampulse.conf` on the Pi sets `SERVER_URL="https://<YOUR_DOMAIN>"`.
2. **Run Built-in Pi Validator & Diagnostics:**
   ```bash
   sudo /opt/streampulse/bin/validate.sh
   sudo /opt/streampulse/bin/streampulse-diagnose.sh
   journalctl -u streampulse-player.service -n 100 --no-pager
   ```
3. **Update Pi Player to `2.4.1`:**
   ```bash
   curl -s http://<SERVER_IP>/api/rpi-player/version
   sudo /opt/streampulse/bin/streampulse-update.sh
   ```

---

## 8. Browser Dashboard Unstyled or Video Fails on Offline LAN

**Symptom:** On an air-gapped network without internet access, styling or browser player fails.

**Cause:** `index.html` loads Tailwind CSS from `cdn.tailwindcss.com`, and `StreamPlayer.tsx` / `StreamTestHub.tsx` load `hls.js@1.5.8` and `dashjs@4.7.1` from `cdn.jsdelivr.net`. Ensure dashboard operator browsers have internet access or mirror those assets locally.
