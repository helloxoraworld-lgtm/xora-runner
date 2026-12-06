# xora-runner

Public CI runner. Contains workflows only. At run time it checks out a private repository with a
narrowly scoped token secret, runs it, and pushes results back to that private repository.

- Triggers: `schedule` and `workflow_dispatch` (and `workflow_run` for the watchdog). No `pull_request` / `pull_request_target`.
- Logs show stage names and exit codes only. No artifacts are uploaded.
- Actions are pinned by commit SHA. Default token permissions are empty; the watchdog has `actions: write` only to re-dispatch brain-cycle.
- Jobs only run in `helloxoraworld-lgtm/xora-runner` (forks do nothing; forks never receive secrets).

Secrets: `XORA_ROOM_TOKEN` (fine-grained PAT: only repo xora-room, Contents read/write), `BRAIN_MODEL_KEY`,
optional `SITE_PUSH_TOKEN`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GMAIL_REFRESH_TOKEN`, `YOUTUBE_REFRESH_TOKEN`.
