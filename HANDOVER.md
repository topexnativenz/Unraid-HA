# HANDOVER

## 1. Current Goal & Key Paths

Tapo garage sensor sprint (27 Dec 2026): the shed Tapo hub and the shed door sensors are connected in Home Assistant and wired to the dashboards. Remaining follow-ups are listed in section 3.

- `AGENTS.md` (project rules)
- `docs/PLAN.md` (Tapo garage sensor milestone)
- `home-assistant/garage-doors/README.md` (Tapo H200 contacts, stale-reading guard)
- `home-assistant/garage-doors/ui-config/automations_garage_tracked_state_sync.yaml` (Tapo tracked-state sync, including Second Shed)
- `home-assistant/lights/ui-config/automations_garage_shed_lights.yaml` (shed light automations)
- `home-assistant/garage-doors/ui-config/script_house_garage_open_safe.yaml` (safe open script using the Tapo contact)

## 2. Completed & Verified

Tapo garage sensor sprint (27 Dec 2026):

- Two Tapo H200 hubs are loaded in HA: the Garage Tapo Hub and the new Shed Tapo Hub. The Shed Tapo Hub has two T110 contacts: "Big Shed Door Sensor" (the Main Shed door, moved from the garage hub) and "Small Shed Door Sensor" (the new Second Shed door sensor).
- Main Shed entity IDs changed when the sensor moved: `binary_sensor.contact_sensor_door`, `sensor.contact_sensor_signal_level` and `binary_sensor.contact_sensor_cloud_connection` became `binary_sensor.shed_big_shed_door_sensor_door`, `sensor.shed_big_shed_door_sensor_signal_level` and `binary_sensor.shed_big_shed_door_sensor_cloud_connection`.
- `automation.garage_sync_main_shed_tracked_state_from_tapo` and the shed light automations `shed_lights_on_when_shed_garage_opens_after_sunset`, `shed_lights_off_when_main_or_second_shed_door_closes` and `shed_lights_on_at_sunset_if_shed_garage_already_open` now use the new Big Shed entity IDs. Logic unchanged. Exported in the ui-config files above.
- New `automation.garage_sync_second_shed_tracked_state_from_tapo` (id `garage_sync_second_shed_from_tapo_contact`) mirrors `binary_sensor.shed_small_shed_door_sensor_door` into `input_boolean.second_shed_door_open`, with the same unavailable/signal-0 guard as the Main Shed sync.
- `automation.second_shed_track_open_close_from_door_pulse` turned off, because the Second Shed now has a real sensor.
- Flux UI dashboard: removed the `input_boolean.toggle` of `input_boolean.second_shed_door_open` from the three Second Shed buttons (Overview Home tab, Overview Active tab, Garage & exterior). Each button still runs `script.pulse_second_shed_door`. Flux UI wall dashboard: Main Shed card now uses `binary_sensor.shed_big_shed_door_sensor_door`. Saved via websocket and read back.
- Template sensors `binary_sensor.casa_luna_main_shed_garage_door` (`packages/casa_luna_entities.yaml`) and `binary_sensor.wall_shed_check_alert` (`packages/wall_display_helpers.yaml`) updated to the new Big Shed door entity and reloaded. Casa Luna Main Shed matches the live contact; wall alert counts the Main Shed door again. These two packages are not tracked in this repo.
- `packages/garage_doors_pulse.yaml` on HA: removed the three dead legacy sync automations, which caused the duplicate ID error for `garage_sync_house_garage_from_tapo`. The repo copy never contained those blocks.
- Verified 27 Dec 2026 about 16:52 NZDT: House Garage and Main Shed contacts open and their helpers on; Second Shed contact closed and its helper off. Config check valid.
- Backups: full `45f5620d` (before the package cleanup), full `7d51a898` (before the sensor wiring), full `fe0c3e17` (before the template sensor fix).

Tesla & Tessie sprint (21 Dec 2026):

- Read-only audit: Model S (`model_s_p100d`), Model X (`x_`), Wall Connector.
- Model X EV wiring fixed to `sensor.x_*` and live `gate_tessie.yaml` synced to the repo (commit `932f4eb`).
- Three Model X automations added to live `automations.yaml`, exported in `home-assistant/tesla/ui-config/automations_model_x_charge_alerts.yaml` (commit `1d6d1d0`): low battery below 30%, 19:00 Auckland pre-charge to 100% with reminder to David and Gen, 19:05 reset to 80%.
- Live runs verified: 21 Dec 19:00 NZDT limit 80% to 100%; 21 Dec 19:05 reset kept 100% (trip next day); 22 Dec 09:31 limit changed to 90% outside HA; 22 Dec 19:05 reset to 80%. Low-battery alert fired 22 Dec 17:51 and 18:44 NZDT. Limit is 80% now.
- Backups: full `d193b539` and HA config `54070272`. Config checks valid; automations reloaded without restart.

## 3. Open Bugs & Blockers

- `input_boolean.house_garage_contact_confirmed_live_reading` has been off since the Tapo integration reload on 27 Dec 12:18 NZDT. By design the House Garage will not auto-open until the door has been opened or closed once.
- `script.house_garage_open_if_closed` is still in live `packages/garage_doors_pulse.yaml` with its fail-open fallback; nothing calls it. Changing it is garage safety logic and needs David's approval.
- Dashboard changes (Flux UI, Flux UI wall) are live only; this repo has no export of those dashboards.
- Temporary copies from the audit are still on `tower` in `/root` (config copies) and on the agent box in the audit folder (including Samba credential files). Deleting them needs approval.
- `input_boolean.solar_dashboard_demo` is still ON; `input_text.solar_entity_*` helpers point at their own template sensors, so fix that mapping before turning demo off, with David's OK.
- Off: `automation.house_garage_close_when_last_tesla_is_away`, `automation.house_garage_open_and_light_on_tessie_arrival_model_s_or_x`. Unavailable orphans: `sensor.model_s_tessie_distance_to_road_approach`, `automation.gate_clear_exit_in_progress_once_away`.
- Auckland filter also matches flights leaving Auckland (11 Jan 2027 "from AKL", location says Auckland); ask David about excluding departures.
- Repo vs live drift: `solar_dashboard.yaml`, `gate_akuvox.yaml`, `gate_automations.yaml`, `garage_doors_pulse.yaml`, `gate/automations/gate.yaml`.
- Safety: never modify garage/gate safety logic or operate doors or gates while testing without David's explicit approval. Back up HA first.
- Public repo: never commit secrets, tokens, emails, phone numbers, the Nabu Casa URL or the home address.

## 4. Immediate Next Step

Ask David to open and close the House Garage once so the live-reading confirmation turns back on, and confirm whether the leftover temporary files on `tower` and the agent box may be deleted.
