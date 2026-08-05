# Sprint Annapurna — Delivery foundation

Status: **Confirmed; PSP-112 PR #16 and PSP-185 PR #17 open**
Letter: A (reserved)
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

## Current priority recommendation

```text
1. Agent authoring & skills
       ├──→ 2. Delivery foundation
       └──→ 3. Playbook platform & first playbooks
                    ↓
       4. Long-running & swarm orchestration
              ↙                    ↘
  5. Release & distribution   6. Operator UI

7. Scope corrections (verify/close; not implementation work)
```

The user selected Delivery foundation for Sprint Annapurna on 2026-08-05,
overriding the earlier recommendation to begin with Agent authoring & skills.

## Confirmed sprint scope

All three issues are Backlog items in Linear project `Coding orchestration
frameworks`, carry `pied-piper`, and fit under the seven-issue sprint cap.

| Execution order | Issue | Dependency status |
|---:|---|---|
| 1 | PSP-112 — PiedPiper Development - CI | Root issue; establishes canonical repository checks. |
| 2 | PSP-185 — Go equivalent of a Ruff pre-commit hook | Inferred dependency on PSP-112 so local hooks reuse CI commands. |
| 3 | PSP-110 — Skills workflow using OpenSpec, Plannotator, PR reviewer, PR shepherding | No hard tracker dependency; scheduled after the quality-gate chain to keep execution linear. |

```text
PSP-112 ──→ PSP-185

PSP-110 (independent; preferred third)
```

Linear records no formal relations or priorities among these issues. The order
above is the confirmed goalseeker execution order inferred from their scope.

## Theme 1 — Delivery foundation

Recommended second. Its CI, local gates, and repository-development workflows
can follow the first agent/skills slice or run alongside it when they do not
expand the sprint boundary.

| Suggested order | Issue | Rationale/dependency |
|---:|---|---|
| 1 | PSP-112 — PiedPiper Development - CI | No GitHub Actions workflow exists; current `go test ./...` and `go vet ./...` are green. |
| 2 | PSP-185 — Go equivalent of a Ruff pre-commit hook | Make CI checks fast and reproducible locally after their canonical commands exist. Mirrors GitHub #8. |
| 3 | PSP-110 — Skills workflow using OpenSpec, Plannotator, PR reviewer, PR shepherding | Establish the repeatable developer workflow for larger product changes. |

Parallel branches: `PSP-112 → PSP-185` and PSP-110. PSP-111 (Reverse OpenSpec)
was marked Done on 2026-08-05 and is excluded from selection. PSP-190 and
PSP-191 are Pied Piper playbooks, not foundation work, and have moved to Theme 2.

## Theme 2 — Playbook platform & first playbooks

Provides the workflow runtime and launch surface, then proves the platform with
two concrete Pied Piper playbooks.

| Suggested order | Issue | Rationale/dependency |
|---:|---|---|
| 1 | PSP-114 — Static/dynamic workflow support | Core repeated coding-agent invocation contract. |
| 2 | PSP-115 — PiedPiper playbooks | Define executable playbooks over the workflow runtime. |
| 3 | PSP-183 — One-click playbook launch command | User-facing vertical slice over runtime and playbook loading. Mirrors GitHub #6. |
| 4 | PSP-190 — Dependency-update and VM-test playbook | Updates dependencies, tests in a VM, and raises a PR when green. Mirrors GitHub #13. |
| 5 | PSP-191 — Class/method autodoc playbook | Generates class/method documentation through a reusable workflow. Mirrors GitHub #14. |

Dependency chain: `PSP-114 → PSP-115 → PSP-183 → {PSP-190, PSP-191}`.

## Theme 3 — Agent authoring & skills

Closest to the repository's current core: define/enrich subagents, automate their
generation, and add Codex skill output. This is the current first-theme
recommendation.

| Suggested order | Issue | Rationale/dependency |
|---:|---|---|
| 1 | PSP-180 — Optimize subagent enricher and add LLM flags | Tighten the existing enrichment step first. Mirrors GitHub #5. |
| 2 | PSP-107 — PiedPiper Subagent generation automation | Automate enrichment plus SDK/CLI generation paths. |
| 3 | PSP-186 — Add skills support in PiedPiper | Introduce the general skill model/configuration. Mirrors GitHub #9. |
| 4 | PSP-108 — PiedPiper Subagent mode to Skills mode | Convert subagent definitions through the skill model. |
| 5 | PSP-189 — Export PiedPiper Subagents as Codex skills | Expose the conversion as a user-facing export. Mirrors GitHub #12. |

PSP-186, PSP-108, and PSP-189 may overlap; OpenSpec planning must clarify whether
they are a chain, parent/children, or duplicates before implementation.

## Theme 4 — Long-running & swarm orchestration

Extends the workflow and agent foundations to durable remote execution and
parallel problem decomposition.

| Suggested order | Issue | Rationale/dependency |
|---:|---|---|
| 1 | PSP-109 — Long-running workflow mode | Add local/remote durability after the workflow contract exists. |
| 2 | PSP-184 — AWS execution and per-run/job tracing | Concrete remote deployment and observability over long-running mode. Mirrors GitHub #7. |
| 3 | PSP-187 — PiedPiper swarm | Add problem decomposition and process-based parallel agents after single-workflow execution is stable. Mirrors GitHub #10. |

Dependencies on other themes: Theme 2's runtime precedes PSP-109/PSP-184, and
Theme 3's stable agent/skill model precedes PSP-187.

## Theme 5 — Release & distribution

| Suggested order | Issue | Rationale/dependency |
|---:|---|---|
| 1 | PSP-113 — Publish to Homebrew and Go libraries | Depends on PSP-112 plus a stable product slice from Theme 2 or 3. |

This is a one-issue theme and could be paired with remaining capacity from the
chosen prerequisite theme after its release boundary is clear.

## Theme 6 — Operator UI

| Suggested order | Issue | Rationale/dependency |
|---:|---|---|
| 1 | PSP-188 — Slack-like UI for agents, skills, messaging, and session streams | Depends on stable agent/skill identities and runtime execution/session APIs; mirrors GitHub #11. |

This is the highest-scope, highest-dependency theme and likely needs confirmed
child issues before it can fit the PR line cap.

## Theme 7 — Scope corrections

These imported issues appear satisfied in the current repository. Confirm the
evidence, then close/synchronize them rather than implementing them again.

| Issue | Current evidence |
|---|---|
| PSP-181 — Add Dream Team subagents to the repo | Dream Team Claude and ensemble playbooks plus matching documentation exist. Mirrors GitHub #3. |
| PSP-182 — Add license | `LICENSE.md` exists on `main`. Mirrors GitHub #4. |

## Sprint execution protocol

For each issue in order:

1. Create its OpenSpec planning artifact.
2. Obtain Plannotator review approval before implementation.
3. Implement on a dedicated feature branch and run the configured code review.
4. Open one PR against `main`, apply `goalseeker`, update Linear, and offer
   asynchronous review before continuing.

PSP-110 has an empty Linear description and a broad title. Its OpenSpec must set
a sub-500-line first-PR boundary or propose confirmed Linear child issues before
implementation.

No issue status changes or product implementation begin until the corresponding
OpenSpec receives the configured Plannotator approval.
