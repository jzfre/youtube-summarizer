# Rocinante deployment

Layout as of 2026-09-24. Paths below are on the Rocinante host, not in every clone.

Editable source stays at `/home/jzfre/Code/personal/youtube-summarizer`. Active host deployment settings and instructions are `/home/jzfre/services/youtube-summarizer/README.md`; Compose and `.env` are owned there. That README exists only on the host and is not versioned here. Local `.env` and `compose.yaml` symlinks preserve host developer commands; the tracked `docker-compose.yml` is the portable template. The app has no database, volumes or bind mounts.

Always-on Docker app, intended to sit behind an HTTPS reverse proxy and listen on loopback only. The public hostname, the port and the verified state of the host are recorded in the private host notes, not in this public repository.

## Working in the host checkout

Compose commands run in the host source checkout act on the live service:

- Compose prefers `compose.yaml` over `docker-compose.yml`, so the host alias shadows the tracked template there.
- Both directories are named `youtube-summarizer`, so even `docker compose -f docker-compose.yml ...` uses the production project name and recreates or stops the public container.

To try a template change on the host, use a separate project name and a free port:

```sh
PORT=3999 docker compose -p yts-dev -f docker-compose.yml up --build
PORT=3999 docker compose -p yts-dev -f docker-compose.yml down
```

- `PORT` must be overridden because `.env` in the checkout is the production file, so the trial would otherwise ask for the port the live container already holds.
- For the same reason the trial runs with the production API key, password and session secret: a summary there spends real credit. Point it at another file with `--env-file` to avoid that.
- Use the same `-p yts-dev -f docker-compose.yml` for every follow-up command, including `down`. A bare `docker compose down` in this directory stops production, and the template's `restart: unless-stopped` brings a detached trial back after a reboot until it is removed.

`compose.yaml` is ignored by the tracked `.gitignore`, so the alias cannot be committed by accident.

## Carrying template changes to the host

The host Compose file is a separate copy; changing the tracked template does not change it. After a template or Dockerfile change, compare `docker compose config` from the host directory with the template's, and record the result in the private host notes. Things the 2026-11-18 rewrite changed, which a copy made before it will still have:

- an `environment` list that sets `PYTHON_EXECUTABLE=/usr/bin/python3` and forwards none of `OPENAI_MODEL`, `OPENAI_BASE_URL`, `TRUST_PROXY` or `PYTHON_*`. With the current image that selects the system Python, which lacks the app's packages, so every summary and transcript request fails with 502 while `/login` and container health stay green;
- its own `wget` health check, which the current image cannot run;
- the port mapping `"${PORT:-3000}:3000"`, which publishes on all interfaces. The template's line is `"${BIND_ADDRESS:-127.0.0.1}:${PORT:-3000}:3000"`; a `.env` whose `PORT` includes an address is invalid with it;
- no `cap_drop`, `no-new-privileges` or `pids_limit`.

## Checks

An actual summary spends API credit; use /login and container health as no-spend liveness checks, then follow "Before promoting an image" in [quality.md](../quality.md). Those two checks do not prove that summaries work (see the first item above).
