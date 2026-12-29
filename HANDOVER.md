# Handover

## 1. Current Goal & Key Paths

Next sprint (David, 29 Dec 2026): HA – Plex, keeping Plex healthy on Tower (DB maintenance script fix, backups, `/dev/null`), plus remaining HA fixes (`flux-ui-tablet` kiosk mode, HA audit items).

- `AGENTS.md`, `docs/PLAN.md`, `docs/OUTBOX.md`, `docs/10-plex-arr-workstream.md`, `home-assistant/solar-dashboard/packages/solar_dashboard_ev.yaml`
- Tower only (not in repo): `/boot/config/scripts/plex-db-maintenance.sh`

## 2. Completed & Verified

28 Dec 2026:
- Tower: restarted 17 containers in batches (rakazo stack, tautulli, marshal, livekit, gmail-matariki, gmail-personal, overseerr, openshorts, sonarr, lidarr, prowlarr); `radarr`, `qbittorrent` still stopped; SABnzbd idle. `radarr` config verified.
- Plex fixed 19:27 NZDT. Corrupt `activities` table in `com.plexapp.plugins.library.db`: "database disk image is malformed" (`N2DB9ExceptionE`). Backup: `Plug-in Support/Databases.bak-20261228-1919`. `Plex SQLite` `.recover`; integrity_check ok. Library unchanged (40,860 metadata items, 3 libraries); 53 activity rows lost. Stop/start only, not recreated. `/identity` 200, 1.43.6.11212. Tower working copies: `/mnt/cache/plex-dbcheck-20261228`.
- `/dev/null` restored as character device.
- WiFi lag: internet and Tower fine; caused by WAP-Lounge wireless uplink.

## 3. Open Bugs & Blockers

- Maintenance script likely re-damages DB at 00:00 NZDT: `run_plex_sql` writes to `$LOG`, so `PRAGMA integrity_check | grep -q '^ok$'` never matches; deletes `-wal`/`-shm`, runs DELETE/REINDEX/VACUUM.
- No healthy recent Plex DB backup. Unknown `/dev/null` writer.
- `flux-ui-tablet` `kiosk_mode` sets only `mobile_settings.hide_header` (kiosk-mode v16.1.0); `flux-ui-wall` sets `hide_header`, `hide_sidebar`, `hide_overflow` at top level, admin, non_admin, mobile.
- `radarr`, `qbittorrent` stopped.
- Safety: never change garage/gate logic; Plex restart only; no external messages or payments without approval; no secrets in repo.

## 4. Immediate Next Step

Show David the fix for `plex-db-maintenance.sh` (send integrity_check output to a variable instead of `$LOG`, only repair on a real failure, and keep healthy dated backups), and apply it once he approves, before the next 00:00 NZDT run. Then check Plex health.
