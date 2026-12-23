# HANDOVER

## 1. Current Goal & Key Paths

Next sprint: check and set up or fix the Tapo garage door sensor(s) in Home Assistant on the Unraid tower, confirming with David what the sensor needs to do before any change.

- `AGENTS.md` (project rules)
- `docs/PLAN.md` (Tapo garage sensor milestone)
- `home-assistant/garage-doors/README.md` (Tapo H200 contacts, stale-reading guard)
- `home-assistant/garage-doors/ui-config/automations_garage_tracked_state_sync.yaml` (Tapo tracked-state sync)
- `home-assistant/garage-doors/ui-config/script_house_garage_open_safe.yaml` (safe open script using the Tapo contact)

## 2. Completed & Verified

Tesla & Tessie sprint (21 Dec 2026):

- Read-only audit: Model S (`model_s_p100d`), Model X (`x_`), Wall Connector.
- Model X EV wiring fixed to `sensor.x_*` and live `gate_tessie.yaml` synced to the repo (commit `932f4eb`).
- Three Model X automations added to live `automations.yaml`, exported in `home-assistant/tesla/ui-config/automations_model_x_charge_alerts.yaml` (commit `1d6d1d0`): low battery below 30%, 19:00 Auckland pre-charge to 100% with reminder to David and Gen, 19:05 reset to 80%.
- Live runs verified: 21 Dec 19:00 NZDT limit 80% to 100%; 21 Dec 19:05 reset kept 100% (trip next day); 22 Dec 09:31 limit changed to 90% outside HA; 22 Dec 19:05 reset to 80%. Low-battery alert fired 22 Dec 17:51 and 18:44 NZDT. Limit is 80% now.
- Backups: full `d193b539` and HA config `54070272`. Config checks valid; automations reloaded without restart.

## 3. Open Bugs & Blockers

- `input_boolean.solar_dashboard_demo` is still ON; `input_text.solar_entity_*` helpers point at their own template sensors, so fix that mapping before turning demo off, with David's OK.
- Off: `automation.house_garage_close_when_last_tesla_is_away`, `automation.house_garage_open_and_light_on_tessie_arrival_model_s_or_x`. Unavailable orphans: `sensor.model_s_tessie_distance_to_road_approach`, `automation.gate_clear_exit_in_progress_once_away`.
- Auckland filter also matches flights leaving Auckland (11 Jan 2027 "from AKL", location says Auckland); ask David about excluding departures.
- Repo vs live drift: `solar_dashboard.yaml`, `gate_akuvox.yaml`, `gate_automations.yaml`, `garage_doors_pulse.yaml`, `gate/automations/gate.yaml`.
- Safety: never modify garage/gate safety logic or operate doors or gates while testing without David's explicit approval. Back up HA first.
- Public repo: never commit secrets, tokens, emails, phone numbers, the Nabu Casa URL or the home address.

## 4. Immediate Next Step

Audit the existing Tapo integration and entities and the garage door contact sensors on `tower` (read-only), then confirm with David what the Tapo garage sensor needs to do before making any changes.
