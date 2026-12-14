# xora-runner

Public CI runner. Contains workflows only. At run time it checks out a private repository with a
narrowly scoped token secret, runs it, and pushes results back to that private repository.

- Triggers: `schedule` and `workflow_dispatch` (and `workflow_run` for the watchdog; outreach-engine also self-dispatches every 20 min and accepts a push to `ticks/outreach-engine`, because GitHub has been dropping `schedule` events on this repo). No `pull_request` / `pull_request_target`.
- Logs show stage names and exit codes only (outreach-engine also prints one counts-only summary line: no recipients, no mail text, no secrets). No artifacts are uploaded.
- Actions are pinned by commit SHA. Default token permissions are empty; the watchdog has `actions: write` only to re-dispatch brain-cycle.
- Jobs only run in `helloxoraworld-lgtm/xora-runner` (forks do nothing; forks never receive secrets).

Secrets: `XORA_ROOM_TOKEN` (fine-grained PAT: only repo xora-room, Contents read/write), `BRAIN_MODEL_KEY`,
optional `SITE_PUSH_TOKEN`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GMAIL_REFRESH_TOKEN`, `YOUTUBE_REFRESH_TOKEN`.

Outreach engine (`outreach-engine.yml`, every 20 min): runs `engine/ci/run.sh` of xora-room (deterministic, no model calls). Optional secrets `GMAIL_APP_PASSWORD`, `BREVO_API_KEY`; a missing secret only skips that channel.

Room poller (room-poll.yml, 2026-12-15): replaces the push/cron triggers of xora-room room-wake.yml and status.yml (private minutes were 90% used). Loops 45 min polling xora-room (brain/runner/room_poll.py), chains its own successor, cron backup 5,25,45, manual kick = push to ticks/room-poll. The NOX wake is sent by a repository_dispatch to xora-room (the NOX_WAKE_* secrets live only there). status.yml: cron 12,42, kick = push to ticks/status.
