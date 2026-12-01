# Rocinante deployment

Layout as of 2026-09-24. Paths below are on the Rocinante host, not in every clone.

Editable source stays at `/home/jzfre/Code/personal/youtube-summarizer`. Active host deployment settings and instructions are `/home/jzfre/services/youtube-summarizer/README.md`; Compose and `.env` are owned there. That README exists only on the host and is not versioned here. Local `.env` and `compose.yaml` symlinks preserve host developer commands; the tracked `docker-compose.yml` is the portable template. The app has no database, volumes or bind mounts.

Always-on Docker app behind an HTTPS reverse proxy, bound to loopback on the host. The public hostname and port are recorded in the private host notes, not in this public repository.

## Working in the host checkout

Compose commands run in the host source checkout act on the live service:

- Compose prefers `compose.yaml` over `docker-compose.yml`, so the host alias shadows the tracked template there.
- Both directories are named `youtube-summarizer`, so even `docker compose -f docker-compose.yml ...` uses the production project name and recreates or stops the public container.

To try a template change on the host without touching production, pass a different project name, for example `docker compose -p yts-dev -f docker-compose.yml up --build`.

`compose.yaml` is ignored by the tracked `.gitignore`, so the alias cannot be committed by accident.

## Template changes do not reach the host by themselves

The host Compose file is a separate copy. The tracked template was rewritten on 2026-11-18 (loopback bind through `BIND_ADDRESS`, dropped capabilities, `no-new-privileges`, a process limit, and the health check moved into the Dockerfile). Whether the host copy and its `.env` have picked that up has not been verified from this repository; compare them on the host before relying on those protections. Two things to look for:

- a host Compose file that still carries its own `wget` health check, which the current image cannot run;
- a host `.env` whose `PORT` includes an address, which is invalid with the template's `${BIND_ADDRESS}:${PORT}:3000` mapping.

## Checks

An actual summary spends API credit; use /login and container health as no-spend liveness checks, then follow "Before promoting an image" in [quality.md](../quality.md).
