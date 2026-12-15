# HANDOVER

## 1. Current Goal & Key Paths

Next sprint focus is PlayStation in Home Assistant: get the family's PlayStation integrated with and controllable from HA (power and status, what's playing, screen-time or kids' limits), confirming the exact goals with David at pickup.

- `docs/PLAN.md` (PlayStation sprint milestone)
- `AGENTS.md` (public-repo, safety and access rules)
- `docs/09-media-centre.md` (media devices context: Apple TV, Sonos, Plex)
- `home-assistant/lights/README.md` (example of an HA package and automation layout)
- `docs/OUTBOX.md`

## 2. Completed & Verified

- This repo has no PlayStation files or config; the HA side already exists (see section 3).
- A.U.R.A iOS is paused. It lives in the private repo `topexnativenz/aura-ios`, PR #1: https://github.com/topexnativenz/aura-ios/pull/1
- A.U.R.A Home build 0.1.0 (5), with David's Tesla logo as the Charging tab icon plus the build 4 feedback round, is on TestFlight (internal group Whanau) awaiting David's testing.
- Codemagic `ios-testflight` and `ios-screenshots` (Xcode 26.6) are working.
- Verified in this repo: shed lights turn off at sundown (`53f69f4`); the house-garage safe opener ignores a stale closed state and does not blind-pulse on a Tesla shift (`62902dd`, `549ea29`); garage and shed lights no longer stay on from stale door sensors (`17669e2`); HyPanel climate chips use the current `sensor.hypanel_pro_*_2` entities (`2a9d8fc`).
- The Model X DRL sprint was handed over earlier but not started.

## 3. Open Bugs & Blockers

- PlayStation: the PlayStation Network integration entry is in `setup_error` with "Authentication to the PlayStation Network failed". All 18 of its entities, including `media_player.playstation_5`, `sensor.topexnative_now_playing` and `sensor.topexnative_online_status`, are `unavailable` (checked live on 15 Dec 2026). Re-authentication needs David's PSN sign-in; never store it in this repo.
- David's PlayStation goals are not confirmed yet.
- A.U.R.A paused: family TestFlight testers not added, Cloudflare Access service token still needed, C-Bus lights 000, 021, 073, 075 and 078 still need room placement.
- Do not change garage or gate safety logic, and do not operate doors or gates while testing. This repo is public.

## 4. Immediate Next Step

Confirm with David which PlayStation model the family has and what he wants from it in HA, then check the live PlayStation Network integration and entities on the HA host through `ssh tower` and the Supervisor API, starting with why authentication is failing.
