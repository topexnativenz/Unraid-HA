# HANDOVER

## 1. Current Goal & Key Paths

Next sprint focus is the Tesla Model X daytime running lights (DRLs), controlled and automated through Home Assistant: investigate which Tesla integration and entities are available (for example Teslemetry or Tesla Fleet) and what DRL or light control actually exists.

- `home-assistant/garage-doors/ui-config/automations_house_garage_tesla.yaml`
- `home-assistant/solar-dashboard/packages/solar_dashboard_ev.yaml`
- `home-assistant/garage-doors/README.md`
- `home-assistant/lights/README.md`
- `docs/PLAN.md`

## 2. Completed & Verified

- A.U.R.A iOS is in the private repo `topexnativenz/aura-ios`, PR #1 on branch `cursor/aura-m0-home-2263`: https://github.com/topexnativenz/aura-ios/pull/1
- Codemagic `ios-testflight` is working: A.U.R.A Home build 0.1.0 (1) is on TestFlight, internal group Whanau.
- Codemagic `ios-screenshots` is working on Xcode 26.6.
- Still in progress on that app (not this sprint): Home as a no-scroll grid (garage/gate tiles on top; Garage, Shed, Kitchen and All ground-floor lights below; no weather cards) and a Charging tab with two Tesla cards (charge status, car images, tyre pressures, charge port).
- Verified in this repo: shed lights turn off at sundown and no longer trust the second-shed helper (`53f69f4`); the house-garage safe opener ignores a stale or reconnect closed state and does not blind-pulse on a Tesla shift (`62902dd`, `549ea29`); garage and shed lights no longer stay on from stale door sensors (`17669e2`); HyPanel climate chips use the current `sensor.hypanel_pro_*_2` entities (`2a9d8fc`).

## 3. Open Bugs & Blockers

- Family TestFlight testers are not added yet.
- A Cloudflare Access service token is still needed.
- Camera feeds are not in the app yet.
- C-Bus lights 000, 021, 073, 075 and 078 still need David to place them in rooms.
- Do not change garage or gate safety logic, and do not operate doors or gates while testing. This repo is public.

## 4. Immediate Next Step

On tower, list the live Tesla integration and Model X entities (current automations use Tessie, including `sensor.x_shift_state` and `sensor.tesla_model_x_*`) and record whether any DRL, front-light or exterior-light entity or service exists before drafting an automation.
