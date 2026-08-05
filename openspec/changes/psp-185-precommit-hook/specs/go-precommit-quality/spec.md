## ADDED Requirements

### Requirement: Format staged Go files
The pre-commit workflow SHALL run `gofmt` on staged Go files before linting.

#### Scenario: Formatting changes a file
- **WHEN** a staged Go file is not formatted
- **THEN** the hook rewrites it and blocks the commit until it is reviewed and restaged

#### Scenario: No Go files are staged
- **WHEN** a commit has no staged Go files
- **THEN** Go formatting and lint hooks are skipped

### Requirement: Reject new lint defects
The workflow SHALL run golangci-lint against changed code and fail on new standard-set findings.

#### Scenario: Changed code has a lint defect
- **WHEN** staged Go changes introduce a standard golangci-lint finding
- **THEN** the commit is blocked with the finding reported

#### Scenario: Legacy code has findings
- **WHEN** unchanged code contains existing findings
- **THEN** those findings do not block the commit

### Requirement: Pin and verify lint configuration
The repository SHALL pin golangci-lint v2.8.0, declare config version 2 with the standard linter set, and verify config changes.

#### Scenario: Hook environments are installed
- **WHEN** `pre-commit install` or `pre-commit run` initializes hooks
- **THEN** golangci-lint v2.8.0 is used

#### Scenario: Lint config changes
- **WHEN** the golangci-lint config is staged
- **THEN** its schema is verified before commit

### Requirement: Document developer usage
Development documentation SHALL state how to install hooks and run them manually.

#### Scenario: Contributor sets up the repository
- **WHEN** a contributor follows the development guide
- **THEN** they can install and execute the hooks
