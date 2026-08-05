## Why

Pied Piper has no commit-time Go quality gate. Formatting and new lint defects should be caught before CI.

## What Changes

- Add a staged-file `gofmt` hook.
- Add the official changed-code golangci-lint hook pinned to Go-1.24-compatible v2.8.0.
- Document hook installation and manual execution.

## Capabilities

### New Capabilities

- `go-precommit-quality`: Local formatting and lint checks for staged Go changes.

### Modified Capabilities

None.

## Impact

- Adds `.pre-commit-config.yaml` and development documentation.
- Requires Go and `pre-commit`; no runtime changes.
