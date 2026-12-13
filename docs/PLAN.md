# Plan

## Completed recently (November – December 2026)

- [x] Flux UI 16:9 tablet dashboard: "Come in for Dinner" button under Gates & Doors (`script.come_in_for_dinner`: Sonos announce on the four Sonos speakers, Tanner's Nest Hub display, and Home Assistant Companion app push notifications)
- [x] Flux UI 16:9 music player: Christmas shortcuts replaced by a single row of five equal-width source buttons (full width, larger icons, white song text, song art)
- [x] Flux UI 16:9: shed lights button added after Kids Hallway
- [x] Second shed door: status set to closed and open/close events tracked on the dashboard until a sensor is installed
- [x] Shed lights: turn off when the shed doors close, with a backup that turns all shed lights off at sundown
- [x] Event-based "Home server problem alert" webhook replaced the timer-based routines
- [x] Plex movie library cleaned to English-language mainstream titles

## Scheduled

- [ ] 26 Dec 2026: swap the Christmas music shortcut buttons for Bruno Mars top hits and Coast FM (one-off routine)

## Next sprint: A.U.R.A — custom HA integrated companion app

- [ ] Discovery with David: what A.U.R.A should do, who uses it, target devices (iOS / Android / tablet), and how it differs from the existing HA Companion app and Flux UI dashboards
- [ ] Architecture: how A.U.R.A connects to Home Assistant (REST / websocket API, auth, notifications), and where its code lives
- [ ] Agree an MVP scope and first milestone with David before building
