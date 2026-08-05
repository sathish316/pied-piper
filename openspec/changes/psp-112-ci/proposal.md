## Why

Pied Piper has no automated merge checks. CI must enforce the repository's Go validation commands on every change.

## What Changes

- Add GitHub Actions CI for pushes and pull requests to `main`.
- Run formatting verification, tests, vet, and build with Go 1.24.x.

## Capabilities

### New Capabilities

- `continuous-integration`: Required CI triggers, checks, and failure behavior.

### Modified Capabilities

None.

## Impact

- Adds `.github/workflows/ci.yml` with read-only repository permissions.
- No runtime API or dependency changes.
