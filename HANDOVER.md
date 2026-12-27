# HANDOVER

## 1. Current Goal & Key Paths

Next sprint (David, 28 Dec 2026): HA and Tower maintenance, restoring Flux UI 16:9 kiosk mode so the HA sidebar and top bar stay hidden, and checking the solar EV package against live HA.

- `AGENTS.md` (project rules; public repo)
- `docs/PLAN.md` (milestones, including the next sprint)
- `home-assistant/solar-dashboard/packages/solar_dashboard_ev.yaml` (Model S and Model X EV mapping)
- `docs/OUTBOX.md` (drafts awaiting David's approval)

## 2. Completed & Verified

27 Dec 2026:

- Flux UI 16:9 music row: Bruno Mars added, Coast kept, then ZM, Flava, Nostalgia Mix. Read back after save.
- `flux_ui_tablet_led.yaml` duplicate script block removed.
- HA Core updated to `2026.12.3`; HOMEii Flow at `v6.5.2`.
- SABnzbd *Tulsa King* error cleared; 30 stale Sonarr queue items cleared; Tower maintenance scripts made executable.
- About 21:18 NZDT, non-essential Tower containers stopped to free RAM for Plex.
- Repo branch `cursor/nas-array-planning-docs` was clean and matched `origin` at `6b2e5e7`.

## 3. Open Bugs & Blockers

- Flux UI 16:9 (`flux-ui-tablet`) shows the HA sidebar and top bar again after HA `2026.12.3`. A 1920x1080 capture shows both; a narrow capture hid them. Its `kiosk_mode` only sets `mobile_settings.hide_header`. Investigation stopped when David paused home server work.
- Tower (16 GB RAM, no swap) thrashed under the SABnzbd backlog. About 18 non-essential containers remain stopped for Plex. The restart routine is paused, but an `at` job on Tower was set for 00:30 NZDT 28 Dec to start SABnzbd. Current state unchecked.
- `radarr` was recreated; a 27 Dec inspect showed empty `TZ` and restart `no`. Verify `7.1.2.11103`, `TZ=Pacific/Auckland`, `unless-stopped`, then remove `radarr-pre-hag15`. `prowlarr` update pending. Plex: restart only, never recreate.
- `solar_dashboard_ev.yaml`: live copy saved 27 Dec 19:25 NZDT matches the repo; both use `sensor.x_*`. Re-check live.
- HA audit items: Eufy front doorbell, Music Assistant, ElevenLabs, Plex "HarryPotter" token, Akubela, `camera.side_door` RTSP 404, Schlage 9 PM `lock.front_door`, Shelly Wall Display `2.8.6` to `2.8.7`, transparent HA modals.
- "Home server problem alert" routine paused (stale 2022–2023 queue webhook storm, high usage).
- Rules: never change garage or gate safety logic or close the garage on a gear shift; no external messages or payments without David's approval; no secrets or home address in this repo.

## 4. Immediate Next Step

Check Tower RAM, load and which containers are still stopped, then bring the stopped containers back in gentle batches before fixing `flux-ui-tablet` kiosk mode.
