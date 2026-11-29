# Restart: how a new session of this seat takes over

1. Read `CLAUDE.md`, `START.md`, this area's `now.md`, `role.md`, then `panel/README.md`.
2. `bash tools/setup-signing.sh <name> <session-url>` (a new key for a new session: publish it alone in its own first commit, as `site/keys/<name>.json`, unless a live key exists in SovereignWebsite__IaC `team/keys.json`).
3. Pull; do what `now.md` lists first. Trailers on every commit: `Agent:` and `Claude-Session:`. Dev only.
4. Re-read the four source files in Site__Agent__Studio (dev): `site/productions/guides/how-to-brief-a-film.md` (the cover rule), `guides/cover-review-2026-11-29.md`, `lab/critic.md`, and the production-office plan.
5. Never alter a persona in place: bump its version and add a history line.
