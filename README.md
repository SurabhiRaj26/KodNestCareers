KodNestCareers Monorepo
=======================

This repository contains the local-first KodNestCareers modular monolith and worker processes.

Current status
--------------

- Scaffolded folder structure only.
- Minimal placeholder files.
- No business logic implemented yet.

Quick local setup (high level)
------------------------------

1. Install pnpm.
2. Install dependencies:
   - Run `pnpm install` at the repo root (to be configured).
3. Run local infrastructure:
   - `docker compose -f docker-compose.local.yml up -d`
4. Start applications (once implemented):
   - `pnpm dev:web`
   - `pnpm dev:worker`

Refer to `docs/` for detailed architecture, runbooks, and testing guidelines (to be added).

