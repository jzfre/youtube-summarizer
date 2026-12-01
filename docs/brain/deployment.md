# Rocinante deployment

As of 2026-09-24. Paths below are on the Rocinante host, not in every clone.

Editable source stays at `/home/jzfre/Code/personal/youtube-summarizer`. Active host deployment settings and instructions are `/home/jzfre/services/youtube-summarizer/README.md`; Compose and `.env` are owned there. Local `.env` and `compose.yaml` symlinks preserve host developer commands; the tracked `docker-compose.yml` is the portable template. Docker state is unchanged: No database or persistent Docker mounts.

Always-on Docker app behind an HTTPS reverse proxy, bound to loopback on the host. The public hostname and port are recorded in the private host notes, not in this public repository.

An actual summary spends API credit; use /login and container health as no-spend liveness checks, then follow "Before promoting an image" in [quality.md](../quality.md).
