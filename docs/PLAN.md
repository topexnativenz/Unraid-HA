# Plan

## Completed recently (November – December 2026)

- [x] Flux UI 16:9 tablet dashboard: "Come in for Dinner" button under Gates & Doors (`script.come_in_for_dinner`: Sonos announce on the four Sonos speakers, Tanner's Nest Hub display, and Home Assistant Companion app push notifications)
- [x] Flux UI 16:9 music player: Christmas shortcuts replaced by a single row of five equal-width source buttons (full width, larger icons, white song text, song art)
- [x] Flux UI 16:9: shed lights button added after Kids Hallway
- [x] Second shed door: status set to closed and open/close events tracked on the dashboard until a sensor is installed
- [x] Shed lights: turn off when the shed doors close, with a backup that turns all shed lights off at sundown
- [x] Event-based "Home server problem alert" webhook replaced the timer-based routines
- [x] Plex movie library cleaned to English-language mainstream titles
- [x] 27 Dec 2026: Flux UI 16:9 (`flux-ui-tablet`) music row finished the Boxing Day swap: Bruno Mars added first (Sonos favourite) and Coast kept, followed by ZM, Flava and Nostalgia Mix (five equal-width buttons; saved config read back, and the 22:40 NZDT screenshot shows the row)
- [x] 27 Dec 2026: `flux_ui_tablet_led.yaml` duplicate script block removed (uploaded file matches the fixed copy)
- [x] 27 Dec 2026: SABnzbd *Tulsa King* error cleared and SABnzbd resumed; 30 stale Sonarr queue items cleared; Tower maintenance scripts made executable (`chmod +x`)
- [x] 27 Dec 2026: HA Core updated `2026.12.2` to `2026.12.3`; HOMEii Flow resource at `v6.5.2`
- [x] 27 Dec 2026 about 21:18 NZDT: non-essential Tower containers stopped to free RAM for Plex (Plex, `cloudflared`, `swag` and UniFi left running)

## Scheduled

- [x] 26 Dec 2026: swap the Christmas music shortcut buttons for Bruno Mars top hits and Coast FM (one-off routine; completed 27 Dec 2026, see above)

## A.U.R.A: native iOS home app (agreed scope, 14 Dec 2026)

Full write-up (feasibility, mockups, remote access comparison) is in the A.U.R.A Page in the agent's Library. The app code lives in a separate private repo, not here.

### Agreed MVP scope

- [x] Native SwiftUI iPhone app (iOS 26, Liquid Glass look), Home Assistant websocket API, last state cached for instant launch
- [x] Garage doors: House Garage, Main Shed, Second Shed (for now), press-and-hold with state feedback; existing scripts reused, no change to garage, gate or Tesla logic
- [x] Gate: open and latch release, press-and-hold, honest state (no position sensor)
- [x] Lights: all off and by room; rooms come from HA areas (area assignment is a separate job)
- [x] Weather, whanau calendar (read first), Sonos (now playing, grouping; naming tidy-up is a separate job, Beam = Black Lounge, Arc = Media Lounge)
- [x] Cameras: Reolink live (WebRTC), Eufy snapshots with live on tap
- [x] Widgets, Control Centre controls, Siri / App Intents; Live Activities, CarPlay, own push relay after MVP
- [x] Whole family uses it: one HA user and sign-in per person, Adult / Teen / Child roles, children never see garage or gate controls
- [x] Builds and TestFlight through Codemagic with David's Apple Developer account; no local Mac

### Milestones (rough part-time effort)

- [ ] M0 Setup (1 week): private repo, Codemagic pipeline to TestFlight, HA users for the family, entity map, Eufy streaming check
- [ ] M1 Foundation (1 week): app shell, sign-in, local and remote connection, cached live state, read-only Home screen
- [ ] M2 Control (1 week): garage, gate, lights by room, all off, with safeguards
- [ ] M2b Family (3 to 4 days): per-person sign-in, roles, optional guard script for garage and gate (needs David's approval)
- [ ] M2c Remote path (3 to 4 days): Cloudflare Access route with per-device service tokens, automatic fallback to Nabu Casa
- [ ] M3 Weather and calendar (3 to 4 days)
- [ ] M4 Music (1 week): now playing, transport, volume, Sonos grouping, favourites
- [ ] M5 Cameras (1.5 to 2 weeks): Reolink live, Eufy snapshots and live on tap, full screen
- [ ] M6 System (1 week): widgets, Control Centre, Live Activity, Siri shortcuts
- [ ] M7 Polish and TestFlight (3 to 5 days): performance, accessibility, family TestFlight builds, monthly rebuild before the 90 day expiry
- [x] Model X DRLs: surveyed Home Assistant (HA 2026.12.2) and the Tessie integration; Tessie, Tesla Fleet and Teslemetry expose no DRL or headlight control (only `button.x_flash_lights`, Park only). Japan-spec Model X DRLs are disabled by the market/region config, so the fix is car-side via Tesla NZ service; community questions posted for owner feedback

### Remote access decision (open, David to confirm)

- Recommendation: Cloudflare Tunnel with Access as the app's primary remote path (a cloudflared tunnel already runs on tower); keep Nabu Casa for now as fallback and for Alexa, Companion app and camera relay; review after a month.
- Needs David's approval before any change: HA proxy settings for the tunnel, a new Access hostname and tokens, any change to the Nabu Casa subscription.

### Open items

- [ ] Which family members are teens or children (roles)
- [ ] Approval to create HA users and persons for the family
- [ ] Apple IDs for family TestFlight invites
- [x] Codemagic team access and App Store Connect API key (held in Codemagic, never in a repo)
- [ ] Eufy: doorbell offline, confirm go2rtc for the Eufy integration

## A.U.R.A iOS

Private repo `topexnativenz/aura-ios`. PR #1: https://github.com/topexnativenz/aura-ios/pull/1 (branch `cursor/aura-m0-home-2263`).

- [x] Codemagic `ios-testflight` working: A.U.R.A Home build 0.1.0 (1) on TestFlight, internal group Whanau
- [x] Codemagic `ios-screenshots` working on Xcode 26.6
- [ ] Home redesign (in progress): no-scroll grid, garage/gate tiles at the top, Garage/Shed/Kitchen/All ground floor lights below, no weather cards
- [ ] Charging tab (in progress): two Tesla cards (charge status, car images, tyre pressures, charge port)
- [ ] Family TestFlight testers
- [ ] Cloudflare Access service token
- [ ] Camera feeds
- [ ] C-Bus lights 000/021/073/075/078 (David still has to place them in rooms)
- Paused (15 Dec 2026): A.U.R.A iOS (private repo `topexnativenz/aura-ios`, PR #1). Build 0.1.0 (5), with David's Tesla logo as the Charging tab icon, is in TestFlight awaiting David's testing.

## PlayStation sprint (next sprint)

Get the family's PlayStation integrated with and controllable from Home Assistant. Confirm the exact goals with David at pickup.

- [ ] Confirm with David which PlayStation model(s) the family has and what he wants (power and status, what's playing, screen-time or kids' limits automations)
- [ ] Restore the PlayStation Network integration: its config entry is in `setup_error` ("Authentication to the PlayStation Network failed") and all 18 of its entities are `unavailable`, including `media_player.playstation_5`
- [ ] Show PlayStation power, status and now playing on the dashboard David chooses
- [ ] Draft any screen-time or kids' limit automations for David's approval before applying them
- [ ] Back up HA before changes and verify the result on the live system

## PlayStation progress (15 Dec 2026)

- [x] Full HA backup `pre-ps5-mqtt 2026-12-15` taken before changes
- [x] PS5 MQTT add-on (stable v1.9.5) installed and started; it discovered the PS5 and created `switch.ps5_740_power` and `sensor.ps5_740_activity`
- [ ] David: pair the PS5 in the PS5 MQTT web UI (Remote Play pairing PIN)
- [ ] David: re-authenticate the PlayStation Network integration in the HA UI

## New movies and shows sprint (18–19 Dec 2026)

Get new movies and TV shows requested by the family into Plex quickly and reliably. David chose both: add titles and clean up the pipeline.

- [x] Confirm with David: specific new movies or shows to grab now, or fix/automate the Overseerr to Sonarr/Radarr to SABnzbd/qBittorrent to Plex pipeline (David chose both, then approved the full cleanup)
- [x] Review Overseerr requests still processing (19 on 18 Dec 2026) and separate not-yet-released titles from stuck ones; 4 stale Overseerr movie requests deleted
- [x] Clear stuck downloads: 67 junk downloads removed (12 blocklisted, including a fake Rings of Power .exe), fake The Bear S05E01 (.exe) and 11 duplicate Dragon Ball Z S04 downloads removed, keeping the 291 library episodes
- [ ] Still open: 50 import-blocked Sonarr episodes (From, Citadel, Teen Titans Go, Pokémon and others) left untouched pending David's approval
- [x] Check Sonarr queue backlog and the failing LimeTorrents indexer: LimeTorrents and TorrentDownload disabled in Prowlarr (not deleted)
- [x] Check free disk space: about 128 GB freed in total, array about 4.83 TB free (about 90% used)
- [x] Fix Overseerr's Sonarr API key (HTTP 200 verified) and retry all 15 TV requests (Sonarr 175 to 188 series; Trinity, Reacher, Lucky and Crystal Lake downloading or imported)
- [x] Add titles David named: 8 movies added to Radarr (top 5 plus Club Kid, Cliff Booth and Ebenezer; the top 5 downloading or imported, the other 3 queued for late-December release)
- [ ] Still open: check Mouse (2026) after import for burned-in French subtitles (VOSTFR release)
- [x] Plex is updated only by restarting the container, never recreating it; heavy tower work only 00:00-07:00 NZ

## Aeotec smart plug sprint (next sprint)

Set up or fix the Aeotec smart plug in Home Assistant on the Unraid tower. Confirm the exact goals with David at pickup.

- [ ] Confirm with David what he wants set up or fixed for the Aeotec smart plug (pairing, entity naming, dashboard placement, automations, energy monitoring)
- [ ] Inspect Home Assistant devices and entities and the Z-Wave/Zigbee or other smart-plug integration on Tower via `ssh tower`
- [ ] Back up HA before changes, draft any automation changes for David's approval, and verify the result on the live system

## Tesla / Tessie integration in Home Assistant (21 Dec 2026)

Audit and fix the Tesla / Tessie integration in Home Assistant, then build any Tesla/Tessie automations David chooses. Confirm priorities with David at pickup.

- [x] Audit all live Tessie/Tesla entities and HA packages on `tower` (read-only) and confirm with David which fixes or automations to prioritise first (done 21 Dec 2026)
- [x] Fix `home-assistant/solar-dashboard/packages/solar_dashboard_ev.yaml`: `input_text.tessie_model_x_*` point at nonexistent `sensor.tesla_model_x_*` entities; map them to the real Tessie `sensor.x_*` entities (done 21 Dec 2026, commit `932f4eb`; live helpers updated, Model X garage battery shows live value; live `gate_tessie.yaml` synced to the repo in the same commit)
- [ ] `input_boolean.solar_dashboard_demo` is ON, so the EV solar dashboard shows demo values (72% battery vs real 53%); confirm with David before turning it off
- [ ] Optional HA-side DRL helpers offered to David, awaiting his choice: a reminder when the car shifts to Drive (or only after dark), a light flash as an arrival signal (parked only), garage/driveway lights driven by the car's signals
- [ ] Back up HA before changes; do not modify garage/gate safety automations or operate doors, gates or vehicle controls without David's explicit approval
- [x] Model X low-battery alert (below 30% for 2 minutes) notifies David; fired 22 Dec 2026 at 17:51 and 18:44 NZDT (commit `1d6d1d0`)
- [x] Model X Auckland trip automations (David approved Model X only): 19:00 night-before check of `calendar.whanau_calendar` raises the charge limit from 80% to 100% and reminds David and Gen to plug in; 19:05 reset to 80% after the trip day (commit `1d6d1d0`). Verified live: limit 80% to 100% on 21 Dec 19:00 NZDT, back to 80% on 22 Dec 19:05 NZDT
- [x] Tessie MCP connector evaluated and skipped, per David

## Tapo garage sensor sprint (next sprint)

Check and set up or fix the Tapo garage door sensor(s) in Home Assistant on the Unraid tower. Confirm the exact goals with David at pickup.

- [ ] Audit the existing Tapo integration and entities and the garage door contact sensors on `tower` (read-only)
- [ ] Confirm with David what the Tapo garage sensor needs to do before making any changes
- [ ] Back up HA before changes; do not modify garage/gate safety automations or operate doors or gates without David's explicit approval
- [ ] Verify the result on the live system

## HA & Tower maintenance, Flux UI 16:9 kiosk mode & repo sync (next sprint, 28 Dec 2026)

Focus confirmed by David on 28 Dec 2026. Home server work was paused on 27 Dec 2026 at David's request to save usage; confirm with David before restarting heavy work.

- [x] Check Tower RAM, load and which containers are running, then bring the stopped non-essential containers back in gentle batches (16 GB RAM, no swap) — **Done 28 Dec 2026:** RAM, load and containers checked; 17 stopped containers restarted in gentle batches. `radarr` and `qbittorrent` stayed stopped because disk I/O load was high.
- [x] Verify `radarr` (`7.1.2.11103`, `TZ=Pacific/Auckland`, restart `unless-stopped`), then remove `radarr-pre-hag15`; update `prowlarr` (Plex: restart only, never recreate) — **Verified 28 Dec 2026:** `7.1.2.11103-ls332`, `TZ=Pacific/Auckland`, restart `unless-stopped`. Removing `radarr-pre-hag15` and updating `prowlarr` remain open (see next sprint).
- [ ] Keep the SABnzbd backlog throttled and clean
- [ ] Fix Flux UI 16:9 (`flux-ui-tablet`) so it hides the HA sidebar and top bar again (broken after the HA Core `2026.12.3` update); back up the dashboard first and verify on the live dashboard
- [ ] Re-check `home-assistant/solar-dashboard/packages/solar_dashboard_ev.yaml` against live HA `sensor.x_*` entities (the live copy saved 27 Dec 2026 19:25 NZDT matched the repo)
- [ ] Remaining HA audit items: Eufy front doorbell unavailable, Music Assistant, ElevenLabs auth, Plex "HarryPotter" token, Akubela, `camera.side_door` RTSP 404, Schlage 9 PM `lock.front_door`, Shelly Wall Display firmware `2.8.6` to `2.8.7`, transparent HA modals if still present
- [ ] Back up HA before changes; do not modify garage/gate safety automations or operate doors or gates without David's explicit approval

## HA – Plex (next sprint, 29 Dec 2026)

- [ ] Fix `/boot/config/scripts/plex-db-maintenance.sh` on Tower: `run_plex_sql` sends output to `$LOG`, so `PRAGMA integrity_check | grep -q '^ok$'` never matches. Every night at 00:00 NZDT the repair branch deletes the `-wal`/`-shm` files and runs DELETE/REINDEX/VACUUM. Fix or pause it with David's approval.
- [ ] Set up healthy Plex DB backups: the only good automatic backups are from Dec 2024, and the 28 Dec 2026 midnight backup has the same corruption.
- [ ] Find what was rewriting `/dev/null` on Tower: it was a regular file containing `udevadm` output. Restored 28 Dec 2026 19:19 NZDT; cause unknown.
- [ ] Start `radarr` and `qbittorrent` once load is low, remove `radarr-pre-hag15`, and update `prowlarr`. Plex: restart only, never recreate.
- [ ] Fix Flux UI 16:9 (`flux-ui-tablet`) kiosk mode: back up first and save through websocket `lovelace/config/save`.
- [ ] Carried-over HA audit items: Plex "HarryPotter" token, Music Assistant, Eufy front doorbell, ElevenLabs auth, `camera.side_door` RTSP 404, Schlage 9 PM `lock.front_door`, Shelly Wall Display firmware, transparent HA modals, and re-check `solar_dashboard_ev.yaml`.
- [ ] WiFi: WAP-Lounge has no wired uplink and meshes to WAP-Office; Switch-R8-Cabinet and WAP-GuestBedroom sit behind it. It dropped twice on 28 Dec 2026; needs an on-site wired uplink. The Maytronics pool unit keeps flapping on WiFi.
