# StreamPulse Database Architecture (`server/db.ts`)

StreamPulse uses **PostgreSQL 16** (recommended in production) or **JSON flat-file persistence** (`./data/database.json`), managed strictly by `server/db.ts`.

---

## 1. Storage Mode & Connection Lifecycle

### `STORAGE_MODE` Rules (Strict)

`server/db.ts` reads `process.env.STORAGE_MODE` (defaulting to `'postgres'` if unset) and supports **only two values**:

- `STORAGE_MODE=postgres` (default): Connects to PostgreSQL via `pg.Pool` (`max: 20`, `idleTimeoutMillis: 30000`, `connectionTimeoutMillis: 5000`). Requires **all four** environment variables (`DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`); `DB_PORT` defaults to `'5432'`. Missing any required variable throws an immediate fatal `Error`.
- `STORAGE_MODE=json`: Stores all collections in `./data/database.json` without connecting to PostgreSQL.

> **Important:** `STORAGE_MODE=auto` does **not** exist and throws `Unsupported STORAGE_MODE: auto` on startup. `DATABASE_URL`, `DATABASE_SSL`, `DISABLE_DB`, and `DB_FALLBACK` are **ignored** by `server/db.ts`.

### Startup Retry Behavior

In `postgres` mode, `connectWithRetry()` attempts up to **60 connection tries** using exponential backoff (`1000ms * 1.25^(attempt - 1)`, capped at `10000ms` per wait). If all 60 attempts fail, the server **throws the connection error and exits**—it never silently degrades to JSON mode.

---

## 2. PostgreSQL Schema (10 Auto-Managed Tables)

`server/db.ts` runs `CREATE TABLE IF NOT EXISTS` migrations automatically on every startup (`initDatabase()`).

### 1. `users`
| Column | Type / Constraint | Notes |
|---|---|---|
| `id` | `SERIAL PRIMARY KEY` | Integer auto-increment ID (not UUID/TEXT) |
| `username` | `VARCHAR(50) UNIQUE NOT NULL` | Login username |
| `password_hash` | `VARCHAR(255) NOT NULL` | bcrypt hash (10 rounds) |
| `role` | `VARCHAR(20) DEFAULT 'user'` | `'admin'` or `'user'` |
| `created_at` | `TIMESTAMP DEFAULT CURRENT_TIMESTAMP` | Creation time |
| `status` | `VARCHAR(20) DEFAULT 'enabled'` | `'enabled'` or `'disabled'` |
| `assigned_stream_id` | `VARCHAR(50)` | Optional stream assignment for non-admin user |
| `login_history` | `TEXT` | JSON array of recent `{ timestamp, ip, userAgent }` entries |
| `display_name` | `VARCHAR(100)` | Display label |

*(Note: `server/db.ts` explicitly runs `ALTER TABLE users DROP COLUMN IF EXISTS email;`. Forced password resets are tracked in `./data/forced_resets.json` rather than a `users` column.)*

### 2. `streams`
| Column | Type / Constraint | Notes |
|---|---|---|
| `id` | `VARCHAR(50) PRIMARY KEY` | Stream identifier (e.g., `stream_1`) |
| `user_id` | `INTEGER REFERENCES users(id) ON DELETE CASCADE` | Owner user ID |
| `title` | `VARCHAR(255)` | Stream title |
| `broadcaster` | `VARCHAR(100)` | Broadcaster name |
| `stream_key` | `VARCHAR(100) UNIQUE` | Unique RTMP ingest key |
| `status` | `VARCHAR(50) DEFAULT 'offline'` | `'offline'`, `'live'`, `'disabled'`, `'scheduled'` |
| `scheduled_start` | `TIMESTAMP` | Optional scheduled start timestamp |
| `rtmp_url` | `VARCHAR(255)` | Stored RTMP URL |
| `resolution` | `VARCHAR(20) DEFAULT '1080p'` | Target label |
| `bitrate` | `INTEGER DEFAULT 4500` | Video bitrate (kbps) |
| `codec` | `VARCHAR(20) DEFAULT 'H.264'` | Codec label |
| `ingest_ip` | `VARCHAR(50)` | Last publisher IP |
| `viewers` | `INTEGER DEFAULT 0` | Active/reported viewer count |
| `start_time` | `TIMESTAMP` | Timestamp of current/last live publish |
| `channel_id` | `VARCHAR(100)` | Channel slug used by Pi discovery (e.g., `channel1`) |
| `width`, `height`, `fps`, `gop_size`, `buffer_size`, `max_bitrate` | `INTEGER` | Video encoding metadata |
| `aspect_ratio`, `video_codec`, `audio_codec`, `preset`, `profile`, `pixel_format`, `scaling_algorithm` | `VARCHAR(20..50)` | Video/profile settings |
| `enabled_profiles` | `TEXT` | Comma-separated or serialized active profiles |
| `audio_enabled` | `BOOLEAN DEFAULT TRUE` | Audio enabled flag |
| `audio_bitrate`, `audio_channels`, `audio_language`, `audio_track_selection` | `VARCHAR(20..50)` | Audio settings |
| `audio_sample_rate`, `audio_volume`, `audio_delay` | `INTEGER` | Audio numeric parameters |
| `audio_normalize`, `audio_noise_reduction`, `audio_passthrough`, `audio_transcoding` | `BOOLEAN` | Audio processing flags |
| `profiles_json` | `TEXT` | JSON array of ABR transcode profile objects |

### 3. `devices`
| Column | Type / Constraint | Notes |
|---|---|---|
| `id` | `VARCHAR(50) PRIMARY KEY` | Device ID |
| `name`, `location`, `description` | `VARCHAR(100..255)` | Device metadata |
| `os_version`, `player_version` | `VARCHAR(50..100)` | OS and player reported version (e.g. `2.5.2-universal`) |
| `client_version` | `VARCHAR(50) DEFAULT '1.0.0'` | Client agent version |
| `ip_address`, `mac_address` | `VARCHAR(50)` | Network identity |
| `last_seen` | `TIMESTAMP` | Last heartbeat timestamp |
| `online_status` | `VARCHAR(20) DEFAULT 'offline'` | `'online'` or `'offline'` |
| `current_stream_id`, `current_stream_url`, `current_resolution`, `current_playback_status` | `VARCHAR(50..255)` | Playback telemetry |
| `current_volume`, `brightness` | `INTEGER DEFAULT 100` | Volume and screen brightness |
| `rotation` | `VARCHAR(20) DEFAULT '0'` | Display rotation (`0`, `90`, `180`, `270`) |
| `pairing_code` | `VARCHAR(20)` | 6-char device pairing code |
| `paired` | `BOOLEAN DEFAULT FALSE` | Pairing state |
| `token` | `VARCHAR(255)` | Device auth token |
| `cpu_usage`, `ram_usage`, `temperature` | `DOUBLE PRECISION` | Hardware telemetry |
| `network_speed` | `VARCHAR(50)` | Reported link speed |
| `screenshot_url` | `VARCHAR(255)` | Latest screenshot URL/path |
| `screenshot_time` | `TIMESTAMP` | Last screenshot timestamp |
| `player_settings`, `network_settings` | `TEXT` | JSON strings for kiosk/network config |

### 4. `device_groups`
- `id VARCHAR(50) PRIMARY KEY`, `name VARCHAR(100)`, `description VARCHAR(255)`

### 5. `device_group_members`
- `group_id VARCHAR(50) REFERENCES device_groups(id) ON DELETE CASCADE`
- `device_id VARCHAR(50) REFERENCES devices(id) ON DELETE CASCADE`
- Composite `PRIMARY KEY (group_id, device_id)`

### 6. `playback_history`
- `id VARCHAR(50) PRIMARY KEY`, `device_id VARCHAR(50) REFERENCES devices(id) ON DELETE CASCADE`, `stream_id VARCHAR(50)`, `stream_url VARCHAR(255)`, `action VARCHAR(50)`, `timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP`

### 7. `device_logs`
- `id VARCHAR(50) PRIMARY KEY`, `device_id VARCHAR(50) REFERENCES devices(id) ON DELETE CASCADE`, `level VARCHAR(20) DEFAULT 'info'`, `message TEXT NOT NULL`, `timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP`

### 8. `device_schedules`
- `id VARCHAR(50) PRIMARY KEY`, `device_id VARCHAR(50) REFERENCES devices(id) ON DELETE CASCADE`, `group_id VARCHAR(50) REFERENCES device_groups(id) ON DELETE CASCADE`, `time VARCHAR(10) NOT NULL`, `action VARCHAR(20) NOT NULL`, `stream_id VARCHAR(50)`, `stream_url VARCHAR(255)`, `enabled BOOLEAN DEFAULT TRUE`

### 9. `app_settings`
- `key VARCHAR(100) PRIMARY KEY`, `value TEXT NOT NULL`, `updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP`
- **Verified keys stored in `app_settings`:**
  - `server_settings` (JSON string of network/SSL/setup state; also mirrored to `./data/server_settings.json`)
  - `dashboard_preferences` (UI preferences JSON)
  - `audit_retention_days` (numeric string, default `'30'`)
  - `backup_schedule_frequency` (`'manual' | 'hourly' | 'daily' | 'weekly'`)
  - `backup_retention_count` (numeric string)
  - `backup_last_run` (ISO timestamp)
  - `backup_next_run` (ISO timestamp)

### 10. `audit_logs`
- `id VARCHAR(50) PRIMARY KEY`, `timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP`, `username VARCHAR(100)`, `user_role VARCHAR(50)`, `action VARCHAR(100)`, `module VARCHAR(100)`, `ip_address VARCHAR(50) DEFAULT '0.0.0.0'`, `user_agent TEXT`, `result VARCHAR(20)`, `details TEXT`
- **Indexes:** `idx_audit_logs_timestamp`, `idx_audit_logs_username`, `idx_audit_logs_module`, `idx_audit_logs_action`, `idx_audit_logs_result`

---

## 3. Entity Relationship Diagram

```text
users (id SERIAL PK)
  └─< 1:N (ON DELETE CASCADE) ── streams (id PK, user_id FK, stream_key UNIQUE, channel_id)

devices (id PK)
  ├─< 1:N (ON DELETE CASCADE) ── playback_history (id PK, device_id FK)
  ├─< 1:N (ON DELETE CASCADE) ── device_logs (id PK, device_id FK)
  ├─< 1:N (ON DELETE CASCADE) ── device_schedules (id PK, device_id FK, group_id FK)
  └─< M:N via device_group_members (group_id FK, device_id FK) >─ device_groups (id PK)

Standalone Tables:
  • app_settings (key PK, value TEXT)
  • audit_logs (id PK, 5 search indexes)
```

---

## 4. Local Disk Files (`./data/`) & Legacy `schema.sql`

- **`./data/` State Files Used Regardless of Postgres Mode:**
  - `./data/server_settings.json` (persistent mirror of `serverSettings`)
  - `./data/forced_resets.json` (tracks user IDs flagged for mandatory password reset)
  - `./data/rpi_player_config.json` (Raspberry Pi player installer configuration)
  - `./data/media/motion_logo.mp4` (optional uploaded offline video served by `/api/rpi-player/motion-logo`)
  - `./data/database.json` (active full store only when `STORAGE_MODE=json`)
- **Legacy `vps-deployment/schema.sql`:**
  - Contains only **2 tables** (`users` with an obsolete `email` column, and `streams`) plus a legacy hardcoded bcrypt hash (`$2a$10$Xm3C0H5gLqGz7uB7wF8pZe...`).
  - `server/db.ts` drops `users.email`, detects and replaces that legacy hash with `ADMIN_PASSWORD` (default `admin123`), and auto-creates all missing tables on boot.
- **Database Seeding Behavior:**
  - If `users` has no `admin` user on boot, `db.ts` creates `ADMIN_USERNAME` (default `'admin'`) with `ADMIN_PASSWORD` (default `'admin123'`) and seeds default streams (`Main Production Feed` / `channel1` and `Secondary Feed` / `channel2`).
