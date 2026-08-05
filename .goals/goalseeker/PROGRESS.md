# goalseeker progress

## Setup — active (2026-08-05)

### Decisions

- Use Linear team `Sideprojects` and project `Coding orchestration frameworks`, with no text search and the required `pied-piper` label; target GitHub `main` with one feature-branch PR per issue.
- The team-scoped Linear label `pied-piper` was created for repository/product classification.
- Use mountains as the A–Z sprint naming theme. No sprint letter has been consumed yet.
- Keep the configured seven-issue/open-PR caps, 500-line soft PR cap, OpenSpec planning review, and code-review gate.
- Use OpenSpec for per-issue specifications and Plannotator to review each specification before implementation.

### Next

- Obtain the user's first-theme choice from the expanded 21-issue tagged backlog.

## Setup notes

- Repository settings were validated from `.goals/goalseeker/settings.yml` before issue selection began.
- Pre-existing unrelated worktree changes: `.beads/beads.jsonl` and `.beads/.local_version`; preserve them.

## GitHub import — complete (2026-08-05)

All 12 currently open GitHub issues were mirrored into Linear in the configured
project with `pied-piper`, a source attachment, the GitHub URL, and the original
body in the description.

| GitHub | Linear | GitHub | Linear |
|---|---|---|---|
| #3 | PSP-181 | #9 | PSP-186 |
| #4 | PSP-182 | #10 | PSP-187 |
| #5 | PSP-180 | #11 | PSP-188 |
| #6 | PSP-183 | #12 | PSP-189 |
| #7 | PSP-184 | #13 | PSP-190 |
| #8 | PSP-185 | #14 | PSP-191 |

Verification found exactly one Linear issue for each GitHub URL. The live tagged
backlog now contains 21 open issues.

## Sprint Annapurna — awaiting theme choice (2026-08-05)

| Priority | Theme | Issues |
|---:|---|---:|
| 1 | Delivery foundation & quality automation | 5 |
| 2 | Agent authoring & skills | 5 |
| 3 | Workflow runtime & orchestration | 6 |
| 4 | Release & distribution | 1 |
| 5 | Operator UI | 1 |
| cleanup | Already-satisfied scope corrections | 2 |

### Decisions

- Do not select the seven sprint issues until the user chooses the first theme.
- Treat Linear dependency order as inferred: none of the 21 tagged issues has an explicit tracker dependency or priority.
- PSP-181 (Dream Team) and PSP-182 (license) appear already satisfied by current repository files; confirm and synchronize instead of reimplementing.
- PSP-111 (Reverse OpenSpec) was marked Done in Linear on 2026-08-05 and removed from the open foundation theme.

### Not verified

- Which theme should be worked first.
- Overlap among PSP-186, PSP-108, and PSP-189 requires OpenSpec clarification if the agent/skills theme is selected.
- No product code, issue status change, branch, or per-issue OpenSpec plan has started.

### Bugs found by testing

- None. Baseline `go test ./...` and `go vet ./...` pass; no GitHub Actions workflow exists.

### Next

- After the user chooses Theme 1–5, select at most seven issues in that theme, materialize the final dependency order, and request sprint confirmation.
