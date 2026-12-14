# Agent Instructions

This repository contains the Texas LandlordMapper Express API (`src/`), Cloud SQL PostgreSQL schema (`sql/`), and test suite (`test/`).

## Workflow source

Use the pinned [Project Workflows](project-workflows/README.md) collection at the exact parent gitlink revision. Read [docs/workflow.toml](docs/workflow.toml) and use [run-project-spike](project-workflows/run-project-spike/SKILL.md) for scoped work and [commit-work](project-workflows/commit-work/SKILL.md) for checkpoints.

For GitHub coordination, use [coordinate-project-contribution](project-workflows/coordinate-project-contribution/SKILL.md). Coordination remains `local` until a cross-repo GitHub Project is provisioned and explicitly authorized. Do not create or edit GitHub issues, pull requests, boards, or push without explicit user authorization.

Preserve commit history. Never rewrite `feature/google-cloud-backend` history.

## Validation

Run before committing changes:

- `npm test`
- `node --test project-workflows/setup-project-workflows/tests/test-github-lifecycle.cjs` (when lifecycle assets change)

## Documentation

- `TODO.md` indexes active work.
- `docs/active-spikes/` holds paired spike records and `.todo.md` checklists.
- `docs/workflows/` holds local workflow adaptations (`github-project.md`).
- `docs/scratch/` and `docs/archive/` hold provisional and historical notes.
