# HANDOVER

## 1. Current Goal & Key Paths

Goal: design and build A.U.R.A, a custom companion app integrated with Home Assistant, starting from discovery and architecture with David.

- `AGENTS.md` — project rules (public repo privacy, safety, HA access)
- `docs/PLAN.md` — completed work, scheduled items, A.U.R.A milestones
- `docs/OUTBOX.md` — drafts awaiting David's approval
- `home-assistant/mobile-dashboard/README.md` — Mobile Home dashboard used in the HA Companion app
- `home-assistant/lights/README.md` — shed/garage lights automation history and fixes

## 2. Completed & Verified

- Flux UI 16:9 tablet: "Come in for Dinner" button (bold title) plus `script.come_in_for_dinner`: Sonos announce, Tanner's Nest Hub, and Companion app pushes. Built; the script has not been run yet.
- Flux UI 16:9 music player: one row of five equal-width shortcuts, full width, larger icons, white song text; checked with a 1280x800 screenshot.
- Flux UI 16:9: shed lights button added after Kids Hallway.
- Second shed set to closed; open/close events tracked until a sensor is fitted.
- Shed lights off at sundown backup; event-based home server problem alert.
- Prowlarr/Sonarr/Radarr indexer errors after a brief internet drop on 13 Dec cleared after re-testing.
- Boxing Day (26 Dec) music shortcut swap scheduled as a one-off routine.
- Status: live HA changes verified on the dashboard; repo working tree clean.

## 3. Open Bugs & Blockers

- This repo is PUBLIC: never commit secrets, tokens, the remote URL, emails, phone numbers or the home address.
- The agent box reaches HA only via `ssh tower`.
- The default branch `cursor/nas-array-planning-docs` does not contain `home-assistant/flux-ui-dashboard/`; Flux UI sources are on `cursor/flux-ui-shed-lights-music-6a19` (last updated 21 Oct). Recent Flux 16:9 changes were made live in HA and may not be exported here. Export live dashboards before relying on repo copies.
- Spotify via Sonos exposes only the album/container art to HA, not per-track art.
- Second-shed wall button: correct C-Bus GA still needed from David.
- Tanner has no Companion app, so he gets no dinner push.
- Shed Tapo battery and magnet alignment to be checked by David.
- Garage/gate safety logic must not change without approval; Plex updates by restart only.

## 4. Immediate Next Step

Ask David what A.U.R.A should be: its purpose, target devices, core features, and how it should integrate with Home Assistant versus the existing Companion app and Flux UI dashboards; then write the agreed scope into `docs/PLAN.md`.
