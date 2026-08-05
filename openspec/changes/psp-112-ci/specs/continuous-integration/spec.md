## ADDED Requirements

### Requirement: Validate main-bound changes
CI SHALL run for pull requests targeting `main` and pushes to `main`.

#### Scenario: Pull request opened
- **WHEN** a pull request targets `main`
- **THEN** CI starts validation

#### Scenario: Main updated
- **WHEN** a commit is pushed to `main`
- **THEN** CI starts validation

### Requirement: Enforce Go checks
CI SHALL use Go 1.24.x and fail when formatting, tests, vet, or build fails.

#### Scenario: All checks pass
- **WHEN** `gofmt`, `go test ./...`, `go vet ./...`, and `go build ./...` succeed
- **THEN** the CI job succeeds

#### Scenario: A check fails
- **WHEN** any required check fails
- **THEN** the CI job fails

### Requirement: Minimize workflow authority
CI SHALL use read-only repository contents permission.

#### Scenario: Workflow executes
- **WHEN** CI starts validation
- **THEN** repository contents permission is read-only
