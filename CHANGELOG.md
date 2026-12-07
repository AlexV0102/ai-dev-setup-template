# Changelog

All notable changes to this template. Versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- `docs/audit.md`: twenty questions to check whether a repo is ready for an agent, each with the problem it catches.
- `.github/pull_request_template.md`: asks for evidence (PASS, FAIL, NOT RUN), reviews, risk and rollback, and whether a person read the whole diff. Synced into the example.
- CI for the template (`.github/workflows/ci.yml`): repository hygiene, example sync check and the example's `npm run check`.
- CI for the example (`examples/monorepo/.github/workflows/ci.yml`): runs `npm run check`.
- `sync-example.mjs` drops blocks marked `<!-- TEMPLATE-ONLY:START -->` … `<!-- TEMPLATE-ONLY:END -->` from the copies.
- README: "Where to start" section naming three skills for a first week.
- README: links to the audit questions, the free review and the setup service.

## [0.1.0] — 2026-11-03

### Added

- `AGENTS.md` template with placeholders and a one-line reason for every rule; `CLAUDE.md` that imports it.
- Workflow (`docs/workflow.md`): tracker task → plan → implement → tests → browser check → reviews → one commit per stage → evidence.
- Architecture rules (`docs/architecture-rules.md`) with a TypeScript / npm workspaces / Turborepo example.
- Ten subagents, twelve skills (including nine adapted from everything-claude-code), three rules (one path-scoped) and two hooks in `.claude/`.
- Templates for tasks, milestones, requirements, edge cases and verification matrices, plus one filled-in example task.
- `scripts/check-repo-hygiene.mjs` to keep secrets and build output out of Git.
- `examples/monorepo/`: a ready-to-use repo with the setup filled in and a minimal Fastify + Vite + shared-contract app, unit tests, Playwright smoke tests and a passing `npm run check`; kept in sync by `scripts/sync-example.mjs`.
