# HANDOVER

## 1. Current Goal & Key Paths

Next sprint focus is the Aeotec smart plug: confirm with David what he wants set up or fixed, then get it working reliably in Home Assistant on the Unraid tower.

- `docs/PLAN.md` (Aeotec smart plug sprint milestone)
- `AGENTS.md` (public-repo, safety, access and backup rules)
- `docs/06-software-and-ops.md` (Unraid and Home Assistant software and ops notes)
- `home-assistant/garage-doors/shelly-plus-wifi-reset.md` (existing smart plug/relay device notes)
- `docs/OUTBOX.md` (drafts waiting for David's approval)

## 2. Completed & Verified

New movies and shows sprint, 18–19 Dec 2026:

- Cleaned up the Tower media pipeline: removed 67 junk downloads (12 blocklisted, including a fake Rings of Power .exe), removed the fake The Bear S05E01 (.exe) and 11 duplicate Dragon Ball Z S04 downloads while keeping the 291 library episodes; about 128 GB freed in total (about 4.83 TB free on the array).
- Disabled the LimeTorrents and TorrentDownload indexers in Prowlarr; deleted 4 stale Overseerr movie requests.
- Fixed the Overseerr Sonarr API key (HTTP 200 verified; backup kept locally on Tower, outside the repo) and retried all 15 TV requests (Sonarr went from 175 to 188 series; Trinity, Reacher, Lucky and Crystal Lake downloading or imported).
- Added 8 movies to Radarr (the top 5 downloading or imported; Club Kid, Cliff Booth and Ebenezer queued for late-December release).

Build/test status: not applicable (ops and docs sprint). Changes were verified through the *arr and Overseerr APIs.

## 3. Open Bugs & Blockers

- 50 import-blocked Sonarr episodes (From, Citadel, Teen Titans Go, Pokémon and others) were left untouched pending David's approval; investigation was offered but not requested.
- Mouse (2026) was grabbed as a VOSTFR release and may have burned-in French subtitles; check after import.
- Upcoming automatic grabs: Club Kid (22 Dec), Cliff Booth (23 Dec), Ebenezer (29 Dec).
- No blockers are known yet for the Aeotec smart plug sprint, and the repo has no existing Aeotec or smart-plug documentation.
- Standing rules: back up HA before changes; never change garage or gate safety logic without approval; heavy tower work only 00:00-07:00 NZ; this repo is public.

## 4. Immediate Next Step

Inspect the Home Assistant devices and entities and the Z-Wave/Zigbee or smart-plug configuration on Tower via `ssh tower` (read-only), then confirm with David what he wants set up or fixed for the Aeotec smart plug.
