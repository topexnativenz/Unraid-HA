# HANDOVER

## 1. Current Goal & Key Paths

Next sprint focus is the Tesla / Tessie integration in Home Assistant: audit and fix the Tessie entities and EV dashboard wiring on the Unraid tower, then build any Tesla/Tessie automations David chooses.

- `docs/PLAN.md` (Tesla / Tessie integration sprint milestone)
- `home-assistant/solar-dashboard/packages/solar_dashboard_ev.yaml` (EV helpers with broken Model X entity references and demo-mode check)
- `home-assistant/garage-doors/ui-config/automations_house_garage_tesla.yaml` (Model X garage/gate safety automations; do not change without approval)
- `home-assistant/gate/packages/gate_tessie.yaml` (Tessie gate approach helpers)
- `AGENTS.md` (public-repo, safety, access and backup rules)

## 2. Completed & Verified

Model X DRL sprint:

- Surveyed live HA 2026.12.2 on `tower` via SSH/API; confirmed the built-in HA core Tessie integration is active.
- Verified Tessie, Tesla Fleet and Teslemetry APIs expose no DRL or headlight toggle/state sensor (only `button.x_flash_lights`, which requires Park).
- Mapped existing Model X garage safety automations using `sensor.x_shift_state`, `model_x_tessie_*` helpers, `device_tracker.x_location` and `rest_command.tessie_wake_model_x`; left untouched per safety rules.
- Researched Japanese-import 2019 Model X DRL behaviour in NZ: DRLs are disabled by the Japan market/region config and are optional for an NZ WoF, so the actual fix is a car-side country-code reconfiguration via Tesla NZ service. Posted community questions for owner feedback.
- No HA config changes or vehicle controls were triggered.

Build/test status: not applicable (read-only survey and research).

## 3. Open Bugs & Blockers

- `solar_dashboard_ev.yaml` has `input_text.tessie_model_x_*` pointing at nonexistent `sensor.tesla_model_x_*` entities; needs mapping to the real Tessie `sensor.x_*` entities.
- `input_boolean.solar_dashboard_demo` is currently ON, so the EV solar dashboard displays demo values (72% battery vs real 53%) instead of live Tessie data.
- Tessie/Fleet API limitation: no DRL or headlight control/state is exposed to HA; the car-side DRL fix remains outside HA.
- HA-side DRL helper options were offered to David and are awaiting his choice.
- Safety guardrail: do not modify garage/gate safety automations or operate doors, gates or vehicle controls without David's explicit approval; back up HA before changes. This repo is public.

## 4. Immediate Next Step

Audit all live Tessie/Tesla entities and HA packages on `tower` (read-only), then confirm with David which Tesla/Tessie integration fixes or automations to prioritise first, starting with the `solar_dashboard_ev.yaml` entity wiring and the demo-mode toggle.
