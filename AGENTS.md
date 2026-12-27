# pied-piper

Pied Piper is a Go (Cobra) CLI that creates and manages teams of AI subagents
for coding agents such as Claude Code: roles, task and wiki workflows, and
repeatable playbooks. `README.md` has the product overview and every CLI
command.

## Commands

```sh
go build ./...        # go.mod asks for Go 1.24.2
go test ./...
go vet ./...
go run main.go help
```

Run build, vet and test before calling a change done.

To try the CLI end to end:

```sh
go run main.go team create -n demo
go run main.go subagent create -t demo -r engineer
go run main.go subagent list -t demo
```

This writes to `~/.pied-piper/demo/`, not the repo. Exported subagents go to
`~/.claude/agents`, or to the project given with `--project-dir`.

## Layout

- `main.go`, `cli/`: entry point and Cobra commands (team, subagent, import, export)
- `config/`: team, subagent and coding agent config, and the YAML and prompt templates
- `team/`, `subagent/`: team and subagent specs
- `generator/`: turns specs into subagent files for a coding agent
- `transporter/`: imports and exports subagents to a coding agent's folders
- `playbook/`, `docs/playbook/`: sample playbooks and their guides
- `openspec/`: specs of the current behaviour. Propose changes with the `openspec-*` skills.

## Conventions

- `.codex`, `.cursor`, `.opencode` and `.pi` hold their own copies of the OpenSpec skills, written by the OpenSpec CLI.

## Agent skills

Skills live in `.agents/skills`, and `.claude/skills` is a symlink to it.
`.agents/skills.yaml` lists the installed ones: the pstack skills (start with
`poteto-mode`, which picks the right workflow for a task), the `pdlc-*` product
development skills, `code2spec`, and `ponytail-review` for reviewing a change
before a PR. The `openspec-*` skills are normal folders in this repo.

The installed skills come from git repos pinned as submodules in
`.agents/skills-repos`, which `git clone --recurse-submodules` leaves out. After
cloning, and after editing `.agents/skills.yaml`, run
`.agents/install-skills.sh`. Don't edit files under `.agents/skills-repos`:
change a source's `ref` in `.agents/skills.yaml` instead. A skill made for this
repo alone goes in `.agents/skills/<name>/SKILL.md` as a normal folder.
Skills that need per-repo settings (the `pdlc-*` skills) keep them under
`config:` in `.agents/skills.yaml`, which is committed.
