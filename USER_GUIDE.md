# StreamPulse Operator & User Guide

This guide covers daily broadcast operations: connecting OBS Studio, managing stream keys and transcode profiles, provisioning Raspberry Pi kiosk displays, and running backups.

---

## 1. First-Time Sign-In & Setup Wizard

1. Navigate to `http://<YOUR_SERVER_IP>` (or `https://<YOUR_DOMAIN>`).
2. Sign in with the seeded administrator credentials (defaults to `admin` / `admin123` unless overridden via `ADMIN_USERNAME` and `ADMIN_PASSWORD`).
3. If `ADMIN_PASSWORD_RESET=true` (default), you will be prompted to set a new administrator password immediately.
4. Complete the **Setup Wizard** (`SetupWizard`) to configure:
   - Administrator account details
   - SSL mode / domain (`IP` or `Domain`)
   - Timezone

---

## 2. Streaming with OBS Studio (RTMP Ingest)

StreamPulse listens for RTMP streams on port **`1935`** under application **`/ingest`**.

### Verified OBS Studio Settings

1. Open OBS Studio -> **Settings -> Stream**.
2. **Service:** `Custom...`
3. **Server:**
   ```text
   rtmp://<YOUR_SERVER_IP_OR_DOMAIN>:1935/ingest
   ```
   > **CRITICAL:** Always use **`/ingest`** (not `/live`). In `vps-deployment/nginx.conf`, `application ingest` triggers stream authentication (`on_publish`), live status updates (`on_publish_done`), and FFmpeg HLS transcoding (`exec_publish /usr/local/bin/transcode.sh $name`). `application live` has no hooks and will **not** mark the stream live or generate HLS playlists.
4. **Stream Key:** Copy the exact `stream_key` from the StreamPulse **Live Streams** panel.
5. Recommended **Settings -> Output (Advanced)**:
   - **Encoder:** `x264` or hardware NVENC/QSV (`H.264`)
   - **Rate Control:** `CBR` (`4500–6000 kbps` for 1080p)
   - **Keyframe Interval:** **`2 s`** (matches `transcode.sh`'s 2-second HLS segmentation)
   - **Audio Codec:** `AAC`, `44.1 kHz` or `48 kHz`, `128–192 kbps`
6. Click **Start Streaming**. Within 3–6 seconds, the stream status transitions to **LIVE** and HLS playback begins at `http(s)://<HOST>/hls/<stream_key>/master.m3u8`.

---

## 3. Live Streams, Preview & Encoding Behavior

- **Create / Edit Stream:** Admins (and authenticated users for creating new streams) can configure stream title, broadcaster, `channel_id` (e.g., `channel1`), bitrate, resolution, and ABR profile presets (`1080p`, `720p`, `480p`, `360p`).
- **Disabling vs Stopping Streams:** Clicking **Disable** (`POST /api/streams/:id/disable`) marks the stream `disabled` in the database so future `on_publish` attempts are rejected, **but does not terminate an already-connected OBS publisher/FFmpeg process**—stop streaming from OBS directly to end an active ingest.
- **Actual Transcoder Behavior (`vps-deployment/transcode.sh`):**
  - Produces **HLS only** (`master.m3u8` + `<profile>/index.m3u8` + `.ts` chunks).
  - Hardcodes **`libx264` (`main`, `4.1`, `yuv420p`)** and **`-c:a copy`** across all enabled variants.
  - **Known UI vs Backend Limitation:** Advanced options shown in the UI such as MPEG-DASH playback toggle (`dashjs`), H.265/AV1 codec selection, `isOriginal` passthrough, and `audioNormalize` (`loudnorm`) are **not** executed by `transcode.sh`, and Nginx serves no `/dash/` directory by default. Always keep player preview set to **HLS**.

---

## 4. Raspberry Pi Universal Kiosk Player

StreamPulse includes an automated kiosk player (`streampulse-universal-installer/`, v`2.4.1`) for Raspberry Pi OS (Wayland / ARM64).

### Provisioning a Pi Display

1. Open the **Raspberry Pi Player** tab in the dashboard (`RaspberryPlayer.tsx`), verify the target `channel` (default `channel1`) and server URL, and copy the installer one-liner:
   ```bash
   curl -fsSL http://<YOUR_SERVER_IP>/api/rpi-player/universal-install | sudo bash -s -- --channel channel1 --server http://<YOUR_SERVER_IP>
   ```
   *(Use `https://<YOUR_DOMAIN>` if SSL + HTTP-to-HTTPS redirect is enabled.)*
2. The installer configures:
   - `/opt/streampulse/logo/player.html` (offline motion-logo + live `HLS.js` state machine)
   - `/opt/streampulse/bin/streampulse-player.sh` (Wayland Chromium kiosk launcher with ARM64 memory safeguards)
   - `/opt/streampulse/bin/streampulse-update.sh` (auto-updater polling `/api/rpi-player/version`)
   - `/etc/systemd/system/streampulse-player.service`
3. **Channel Switching on Pi:** Update the active channel without reinstalling:
   ```bash
   curl -fsSL http://<YOUR_SERVER_IP>/api/rpi-player/script/set-channel | sudo bash -s -- channel2
   ```
4. **Offline Motion Logo:** While no stream is live on the Pi's assigned `channel_id`, the kiosk continuously loops `/opt/streampulse/media/motion_logo.mp4` and polls `GET <SERVER_URL>/api/stream/active?channel=<channel>`. As soon as OBS goes live, it transitions automatically to HLS playback and returns to the offline logo when OBS stops.

---

## 5. Device Fleet & Agent Pairing (`DeviceManager`)

- **Pair a Device / Linux Agent:** Register or run `streampulse-agent.py` (which generates a 6-character pairing code via `POST /api/devices/register`), then approve the pairing code in **Device Manager**.
- **Remote Actions & Grouping:** Group displays (`device_groups`), inspect CPU/RAM/temperature telemetry, view device logs/playback history, or schedule time-based actions (`device_schedules`).

---

## 6. Backups, Audit Logs & Settings

- **Create & Restore `.spb` Backups:** Always use the **Backup & Recovery** tab (`BackupRecovery.tsx` -> `/api/admin/backups`, `/api/admin/backup/now`, `/api/admin/backup/restore`).
  > **Known UI Bug:** The backup/restore buttons inside **Settings -> Database/Backup** (`SettingsPage.tsx`) call legacy `/api/backup/db` and `/api/backup/restore` routes that do not exist in `server.ts`. Always use the dedicated **Backup & Recovery** page instead.
- **Audit Logs:** Administrators can filter and export security/stream events from **Audit Logs** (`/api/admin/audit-logs`) and configure log retention days.
