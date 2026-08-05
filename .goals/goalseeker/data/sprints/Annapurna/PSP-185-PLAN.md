# PSP-185 — Go pre-commit quality

Status: **Approved, implemented, and reviewed; awaiting PSP-112 merge**

OpenSpec change: [`openspec/changes/psp-185-precommit-hook`](../../../../../openspec/changes/psp-185-precommit-hook)

Scope: format staged Go files, lint changed code with the standard golangci-lint
set, verify lint config, and document setup. Pin v2.8.0 for Go 1.24 compatibility.

Out of scope: fixing 26 legacy lint findings, full-repository CI linting, and
installing `pre-commit` globally.
