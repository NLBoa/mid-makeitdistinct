# Contributing

## Workflow

1. Branch off `main`: `feat/…`, `fix/…`, or `chore/…`.
2. Make changes, commit with clear messages.
3. Before opening a PR, run locally:
   ```bash
   npm run lint
   npm run typecheck
   npm run format
   ```
4. Open a PR against `main`. CI (`.github/workflows/ci.yml`) runs lint,
   typecheck, and build — it must be green before merging.
5. Squash or merge once approved, then delete the branch.

## Commit messages

Use a short imperative summary, optionally prefixed with a type
(`feat:`, `fix:`, `chore:`, `docs:`).

## Architecture decisions

Non-trivial technical decisions get an ADR in `docs/adr/`, numbered
sequentially (see `ADR-001-stack.md` for the format).
