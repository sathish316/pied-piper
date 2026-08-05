# Sprint Annapurna — theme selection

Status: **Awaiting user theme choice**
Letter: A (not yet reserved)
Naming theme: mountains
Updated: 2026-08-05

## Selection boundary

- Linear team: `Sideprojects`
- Linear project: `Coding orchestration frameworks`
- Text search: disabled
- Required label: `pied-piper`
- Open tagged issues: 20
- Maximum issues per sprint: 7
- GitHub PR gate: 1 open PR overall; configured goalseeker cap is 7

The tagged set combines nine existing Linear issues with mirrors of all twelve
currently open GitHub issues. Every mirror contains its GitHub URL and original
body in the Linear description and has a source attachment.

Linear records no explicit dependency relations or priorities for this set. The
theme graph and within-theme order below are inferred from repository structure,
issue descriptions, and the current implementation baseline.

## Theme precedence

```text
1. Delivery foundation & quality
              ↓
2. Agent authoring & skills
              ↓
3. Workflow runtime & orchestration
          ↙                 ↘
4. Release & distribution   5. Operator UI

6. Scope corrections (verify/close; not implementation work)
```

This precedence is a recommendation only. The user chooses the first theme
before a seven-issue sprint is selected.

## Theme 1 — Delivery foundation & quality automation

Recommended first because every later code change benefits from repeatable CI,
local gates, and repository-development workflows.

| Suggested order | Issue | Rationale/dependency |
|---:|---|---|
| 1 | PSP-112 — PiedPiper Development - CI | No GitHub Actions workflow exists; current `go test ./...` and `go vet ./...` are green. |
| 2 | PSP-185 — Go equivalent of a Ruff pre-commit hook | Make CI checks fast and reproducible locally after their canonical commands exist. Mirrors GitHub #8. |
| 3 | PSP-190 — Auto-update dependencies, test in VM, create PR | Depends on reliable CI/test commands and execution isolation. Mirrors GitHub #13. |
| 4 | PSP-110 — Skills workflow using OpenSpec, Plannotator, PR reviewer, PR shepherding | Establish the repeatable developer workflow for larger product changes. |
| 5 | PSP-191 — Autodoc at class or method level | Quality automation that can build on CI and existing code/spec context. Mirrors GitHub #14. |

Parallel branches: `PSP-112 → PSP-185 → PSP-190` and PSP-110;
PSP-191 follows the foundation but has no recorded hard dependency. PSP-111
(Reverse OpenSpec) was marked Done on 2026-08-05 and is excluded from selection.

## Theme 2 — Agent authoring & skills

Closest to the repository's current core: define/enrich subagents, automate their
generation, and add Codex skill output.

| Suggested order | Issue | Rationale/dependency |
|---:|---|---|
| 1 | PSP-180 — Optimize subagent enricher and add LLM flags | Tighten the existing enrichment step first. Mirrors GitHub #5. |
| 2 | PSP-107 — PiedPiper Subagent generation automation | Automate enrichment plus SDK/CLI generation paths. |
| 3 | PSP-186 — Add skills support in PiedPiper | Introduce the general skill model/configuration. Mirrors GitHub #9. |
| 4 | PSP-108 — PiedPiper Subagent mode to Skills mode | Convert subagent definitions through the skill model. |
| 5 | PSP-189 — Export PiedPiper Subagents as Codex skills | Expose the conversion as a user-facing export. Mirrors GitHub #12. |

PSP-186, PSP-108, and PSP-189 may overlap; OpenSpec planning must clarify whether
they are a chain, parent/children, or duplicates before implementation.

## Theme 3 — Workflow runtime & orchestration

Turns today's workflow descriptions and playbook YAML into executable agent
workflows, then expands them to durable and parallel operation.

| Suggested order | Issue | Rationale/dependency |
|---:|---|---|
| 1 | PSP-114 — Static/dynamic workflow support | Core repeated coding-agent invocation contract. |
| 2 | PSP-115 — PiedPiper playbooks | Make continuous testing/refactoring/review/static-analysis flows executable through the runtime. |
| 3 | PSP-183 — One-click playbook launch command | User-facing vertical slice over runtime and playbook loading. Mirrors GitHub #6. |
| 4 | PSP-109 — Long-running workflow mode | Add local/remote durability after the workflow contract exists. |
| 5 | PSP-184 — AWS execution and per-run/job tracing | Concrete remote deployment and observability over long-running mode. Mirrors GitHub #7. |
| 6 | PSP-187 — PiedPiper swarm | Add problem decomposition and process-based parallel agents after single-workflow execution is stable. Mirrors GitHub #10. |

Dependency branches: `PSP-114 → PSP-115 → PSP-183`,
`PSP-114 → PSP-109 → PSP-184`, and `PSP-114 → PSP-187`.

## Theme 4 — Release & distribution

| Suggested order | Issue | Rationale/dependency |
|---:|---|---|
| 1 | PSP-113 — Publish to Homebrew and Go libraries | Depends on PSP-112 plus a stable product slice from Theme 2 or 3. |

This is a one-issue theme and could be paired with remaining capacity from the
chosen prerequisite theme after its release boundary is clear.

## Theme 5 — Operator UI

| Suggested order | Issue | Rationale/dependency |
|---:|---|---|
| 1 | PSP-188 — Slack-like UI for agents, skills, messaging, and session streams | Depends on stable agent/skill identities and runtime execution/session APIs; mirrors GitHub #11. |

This is the highest-scope, highest-dependency theme and likely needs confirmed
child issues before it can fit the PR line cap.

## Theme 6 — Scope corrections

These imported issues appear satisfied in the current repository. Confirm the
evidence, then close/synchronize them rather than implementing them again.

| Issue | Current evidence |
|---|---|
| PSP-181 — Add Dream Team subagents to the repo | Dream Team Claude and ensemble playbooks plus matching documentation exist. Mirrors GitHub #3. |
| PSP-182 — Add license | `LICENSE.md` exists on `main`. Mirrors GitHub #4. |

## After the user chooses a theme

1. Select at most seven issues from that theme in dependency order.
2. Check each issue for overlap, already-complete scope, and PR-size risk.
3. Materialize the final Sprint Annapurna issue list in this file.
4. Obtain explicit sprint confirmation.
5. Only then reserve the sprint letter, create the first OpenSpec specification,
   and obtain Plannotator review approval before implementation.

## Theme choice requested

Choose Theme 1–5 for Sprint Annapurna. Theme 1 is the recommended foundation;
Theme 6 is a cleanup decision rather than implementation work. No sprint issue
selection, tracker status change, branch, OpenSpec plan, or product code will
occur until the theme choice is made.
