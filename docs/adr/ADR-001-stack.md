# ADR-001: Initial stack

## Status

Accepted

## Context

Starting a new project and need a stack that ships fast, has strong type
safety, and deploys with minimal ceremony.

## Decision

- **Next.js (App Router)** — file-based routing, server components, and
  first-party Vercel deployment.
- **TypeScript** — type safety across the app.
- **Tailwind CSS** — utility-first styling without hand-rolled CSS files.
- **ESLint + Prettier** — ESLint for code quality (`eslint-config-next`),
  Prettier for formatting, wired together via `eslint-config-prettier` so
  they don't fight over rules.

## Consequences

- CI gate is lint + typecheck + build (`.github/workflows/ci.yml`); add
  `npm test` once a test suite exists.
- Any data layer (database, auth, etc.) is intentionally undecided — add a
  follow-up ADR when that need becomes concrete.
