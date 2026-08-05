## Context

No hook or lint config exists. Full-repo golangci-lint reports 26 legacy issues; Go 1.24.2 is required.

## Goals / Non-Goals

**Goals:** Format staged Go files, reject new lint defects, pin tools, and document usage.

**Non-Goals:** Fix legacy lint, add CI linting, or install `pre-commit` globally.

## Decisions

- Run a local staged-file `gofmt` hook before lint; the official formatter hook rewrites the whole repository.
- Use official `golangci-lint` and config-verification hooks.
- Pin v2.8.0: v2.9+ requires Go 1.25; v2.8.0 supports this repo's Go 1.24.
- Add a v2 config with the stable `standard` linter set; avoid user-home config drift.
- Lint changed code only; legacy findings remain separate work.

## Risks / Trade-offs

- Hooks require local `pre-commit` → document installation and manual run commands.
- Auto-fixes modify staged files → fail the commit so users can review and restage.
