# StreamPulse Maintenance & Operations Manual

Routine operational procedures for Docker Compose deployments (`vps-deployment/docker-compose.yml`), native `systemd` deployments, backups, updates, and Raspberry Pi fleet maintenance.

---

## 1. Docker Compose Service Management

All Compose services live in `vps-deployment/docker-compose.yml`:
- Service **`streampulse`** -> container **`streampulse_manager`** (Nginx + RTMP + FFmpeg + Express `node dist/server.cjs`)
- Service **`postgres_db`** -> container **`streampulse_db`** (`postgres:16-alpine`)
- Service **`certbot`** -> container **`streampulse_certbot`** (`certbot/certbot`)

### Common Commands

```bash
cd /opt/streampulse-src/vps-deployment

# Check service and healthcheck status
docker compose ps

# Tail logs from all or individual services (NOTE exact service names!)
docker compose logs -f streampulse
docker compose logs -f postgres_db
docker compose logs -f certbot

# Restart application container or reload Nginx inside it
docker compose restart streampulse
docker exec streampulse_manager nginx -t && docker exec streampulse_manager nginx -s reload

# Open an interactive shell inside streampulse_manager or psql inside streampulse_db
docker exec -it streampulse_manager bash
docker exec -it streampulse_db psql -U streampulse_admin -d streampulse
```

> **Note:** Older docs referenced service names `app` or `nginx-rtmp` or `db`; those service names do **not** exist in `vps-deployment/docker-compose.yml`.

---

## 2. Native Ubuntu Host Management (`systemd`)

If deployed natively without Docker:

```bash
sudo systemctl status streampulse
sudo journalctl -u streampulse -f -n 100
sudo systemctl restart streampulse
sudo nginx -t && sudo systemctl reload nginx
```

---

## 3. Backups & Restores

### Method A: Web UI Backup & Recovery (Recommended)

Use the **Backup & Recovery** module (`BackupRecovery.tsx` -> `/api/admin/backups`, `/api/admin/backup/now`, `/api/admin/backup/restore`):
- Generates `.spb` (tar/gzip) archives stored in `./backups/` inside the app root (`/app/backups` inside Docker, persisted via `../backups:/app/backups`).

### Method B: CLI Maintenance Scripts & Manual PostgreSQL Dump / Restore

`vps-deployment/backup.sh`, `restore.sh`, `update.sh`, and `repair.sh` resolve `streampulse_db` and read `DB_USER` / `DB_NAME` directly from `../.env`:

```bash
# Run CLI backup
sudo bash vps-deployment/backup.sh

# Restore from archive (requires interactive prompt or explicit --yes)
sudo bash vps-deployment/restore.sh backups/streampulse-backup-<TIMESTAMP>.tar.gz --yes

# Direct manual PostgreSQL dump / restore
docker exec streampulse_db pg_dump -U <DB_USER> -d <DB_NAME> > streampulse_$(date +%F_%H%M).sql
cat streampulse_backup.sql | docker exec -i streampulse_db psql -U <DB_USER> -d <DB_NAME>
```

> **Safety Note on `vps-deployment/uninstall.sh`:** Non-interactive execution is blocked by default; automated uninstall requires passing both `--yes --confirm-uninstall`.

---

## 4. Upgrading StreamPulse

### Docker Compose Upgrade Procedure

1. Back up PostgreSQL (`sudo bash vps-deployment/backup.sh`) or download `.spb` archives via **Backup & Recovery**.
2. Pull new code (or run `sudo bash vps-deployment/update.sh`):
   ```bash
   cd /opt/streampulse-src
   git pull origin main
   ```
3. Verify `vps-deployment/docker-compose.yml` mounts `../data:/app/data` and `../backups:/app/backups`, and `vps-deployment/nginx.conf` retains `on_publish` / `on_publish_done` in `application ingest`.
4. Rebuild and restart:
   ```bash
   cd vps-deployment
   docker compose --env-file ../.env build --pull
   docker compose --env-file ../.env up -d
   ```

### Native Host Upgrade Procedure

```bash
cd /opt/streampulse-app
git pull origin main
npm ci
npm run build
sudo systemctl restart streampulse
```

---

## 5. Disk Space, Logs & Audit Cleanup

- **HLS Segments (`/var/www/hls`):** `transcode.sh` enables `-hls_flags delete_segments`, keeping 6 segments per variant (`hls_list_size 6`). Stale stream folders can be cleaned if a stream was deleted while live.
- **Audit Logs:** Configure `audit_retention_days` (default `30` days) and run cleanup via **Audit Logs** in the UI (`POST /api/admin/audit-logs/cleanup`).
- **Docker Logs & Images:** Periodically prune unused dangling images safely:
  ```bash
  docker image prune -f
  ```

---

## 6. Raspberry Pi Fleet Maintenance

- Check server RPi payload version: `curl -s http://<SERVER_HOST>/api/rpi-player/version` (currently `2.4.1`).
- Trigger on-device update:
  ```bash
  sudo /opt/streampulse/bin/streampulse-update.sh
  sudo /opt/streampulse/bin/validate.sh
  ```
- Inspect Pi kiosk status and Chromium logs:
  ```bash
  sudo systemctl status streampulse-player.service
  journalctl -u streampulse-player.service -n 50 --no-pager
  ```
