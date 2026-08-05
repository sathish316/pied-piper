# PSP-112 — CI

Status: **PR #16 open; hosted CI green**

PR: [#16 — ci: add Go validation workflow](https://github.com/sathish316/pied-piper/pull/16)

OpenSpec change: [`openspec/changes/psp-112-ci`](../../../../../openspec/changes/psp-112-ci)

Scope: add one GitHub Actions workflow for pull requests and pushes to `main`.
It runs `gofmt`, `go test ./...`, `go vet ./...`, and `go build ./...` on Go
1.24.x with read-only permissions.

Out of scope: releases, coverage gates, pre-commit hooks, and multi-OS testing.
