## Context

The Go 1.24.2 repository has no GitHub Actions workflows. Local tests and vet pass.

## Goals / Non-Goals

**Goals:** Gate `main` changes with format, test, vet, and build checks.

**Non-Goals:** Releases, multi-OS testing, coverage thresholds, and pre-commit hooks.

## Decisions

- One Ubuntu job on Go 1.24.x: small, deterministic baseline; a matrix adds no current value.
- Trigger pull requests and pushes to `main`: validate before and after merge.
- Use `gofmt`, `go test`, `go vet`, and `go build`: native tools avoid new dependencies.
- Grant read-only contents permission.

## Risks / Trade-offs

- Ubuntu-only checks can miss platform defects → add a matrix when platform support is defined.
- Unpinned patch releases can change behavior → pin exact Go if reproducibility becomes necessary.
