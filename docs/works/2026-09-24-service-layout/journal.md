# Service layout — 2026-09-24

Owner requested source under Code and host configuration under services. Moved the private .env to `/home/jzfre/services/youtube-summarizer` with source compatibility link; created canonical host Compose plus a git-excluded source alias. Kept portable tracked Compose and all pre-existing source edits.

Validated exact resolved Compose equality from both directories, unchanged containers/images/volumes and existing running/stopped state. No build, application job or data migration performed. Operations and rollback paths: `/home/jzfre/services/youtube-summarizer/README.md`.
