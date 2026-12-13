# AGENTS.md

Project rules for agents working in `topexnativenz/Unraid-HA` (Home Assistant / Unraid / Flux UI dashboards).

## Privacy (this repository is PUBLIC)

- Never commit or paste secrets, tokens, passwords, API keys, private keys, the Nabu Casa remote URL, email addresses, phone numbers, or David's home address.
- Keep credentials in environment variables or on Home Assistant (`/config/secrets.yaml`); never write them into tracked files, logs, screenshots or commit messages.
- Before every commit, review `git diff` and untracked files for anything sensitive.

## Safety

- Garage and gate: never change garage or gate safety logic, automations or scripts without David's explicit approval. Never close the garage on a gear shift, and do not operate doors or gates while testing.
- Plex: update only by restarting the container; never recreate it.
- No outbound email, message or post, and no purchase, without David's explicit approval of that specific action.

## Access

- The agent box cannot reach Home Assistant on the LAN directly. Reach it through `ssh tower` (API calls via `curl` on tower, or an SSH tunnel) and use the Samba share on tower for config files.
- Dashboard (Lovelace) changes must be saved through the websocket `lovelace/config/save`; editing `.storage` over Samba does not update a running HA.
- Back up any HA config or dashboard before changing it, and verify the change on the live dashboard afterwards.

## Handover files

- `HANDOVER.md`: current sprint state. `docs/PLAN.md`: milestones. `docs/OUTBOX.md`: drafts waiting for David's approval.
