# HANDOVER

## 1. Current Goal & Key Paths

Next sprint focus is new movies and shows: get the new movies and TV shows the family wants requested, downloaded and showing in Plex on the Unraid tower.

- `docs/PLAN.md` (New movies and shows sprint milestone)
- `docs/10-plex-arr-workstream.md` (canonical Plex and *arr tower state and maintenance window)
- `docs/09-media-automation.md` (Sonarr, Radarr, Prowlarr, SABnzbd paths and profiles)
- `docs/11-ios-media-ops.md` (Overseerr requests and Helmarr on iOS)
- `AGENTS.md` (public-repo, safety and access rules)

## 2. Completed & Verified

- Read-only tower check, 18 Dec 2026: Plex-Media-Server, Sonarr, Radarr, Lidarr, Prowlarr, SABnzbd, qBittorrent, Overseerr (v1.35.0), Tautulli and SWAG all running.
- Overseerr is the request front door (David also uses Helmarr on iOS): 128 requests, 0 pending, 19 approved and still processing; latest made 1 and 3 Dec 2026.
- Plex libraries: Movies, TV Shows, Music. The movie library was cleaned to English mainstream titles earlier.
- PlayStation progress (15 Dec 2026, previously an uncommitted local note) is now recorded in `docs/PLAN.md`; David still needs to pair the PS5 and re-authenticate PlayStation Network.
- A.U.R.A iOS is paused (private repo `topexnativenz/aura-ios`, PR #1). Build 0.1.0 (5) is in TestFlight awaiting David's testing.
- Branch `cursor/nas-array-planning-docs` is the most recently updated (last handover `3bebfe4`).

## 3. Open Bugs & Blockers

- David has not said whether he wants specific titles now or pipeline fixes.
- Radarr: 3 completed downloads import-blocked (manual import required).
- Sonarr: 116 queue items, about 79 completed downloads import-blocked, many "not an upgrade" duplicates. Remove nothing without David's approval.
- Missing: 31 monitored Radarr movies without a file (many unreleased); 990 Sonarr episodes.
- LimeTorrents indexer failing in Prowlarr and Sonarr.
- Array about 91% full (about 4.4 TB free).
- A.U.R.A paused awaiting David's testing of build 5.
- Heavy tower work only 00:00-07:00 NZ. Update Plex only by restarting its container. This repo is public.

## 4. Immediate Next Step

Confirm with David whether he wants specific new movies or shows added right now, or the automated request and download pipeline for Plex checked and fixed, and inspect the running media containers on Unraid (`ssh tower`), starting with the Overseerr processing requests and the blocked Sonarr and Radarr imports.
