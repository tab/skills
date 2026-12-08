# <img src="plugins/core/assets/toolbox.svg" alt="" width="28">&nbsp;Agent Tools

Usable workflows for Claude Code and Codex

[tab.github.io/skills](https://tab.github.io/skills/)

## Install

Claude Code:

```bash
claude plugin marketplace add tab/skills

claude plugin install core@skills
claude plugin install thinking@skills
claude plugin install workflow@skills
```

Codex:

```bash
codex plugin marketplace add tab/skills

codex plugin add core@skills
codex plugin add thinking@skills
codex plugin add workflow@skills
```

Start a new session after installation.

`core` and `workflow` cover daily research and feature work.
`thinking` adds the optional `council` workflow for important decisions.

## Upgrade

Claude Code:

```bash
claude plugin marketplace update skills

claude plugin update core@skills
claude plugin update thinking@skills
claude plugin update workflow@skills
```

Codex:

```bash
codex plugin marketplace upgrade skills

codex plugin add core@skills
codex plugin add thinking@skills
codex plugin add workflow@skills
```

Start a new session after upgrading.

## Skills

| Skill              | Plugin     | Description                                                            |
| ------------------ | ---------- | ---------------------------------------------------------------------- |
| `clarify`          | `core`     | Explain expectation mismatches with current evidence                   |
| `cmt`              | `core`     | Draft a Conventional Commit message for the current Git changes        |
| `humanify`         | `core`     | Make prose, Markdown and code comments clear and natural               |
| `ste`              | `core`     | Write English prose using ASD-STE100 Simplified Technical English      |
| `council`          | `thinking` | Stress-test an engineering decision with five independent perspectives |
| `backlog`          | `workflow` | Track deferred work and preserve closed decisions                      |
| `coverage`         | `workflow` | Raise test coverage to tiers by testability                            |
| `feature`          | `workflow` | Plan and deliver a feature with clear scope and durable context        |
| `feature-backfill` | `workflow` | Restore feature artifacts from repository history                      |
| `research`         | `workflow` | Delegate source research and combine verified evidence                 |

Use:

- `/cmt` in Claude Code
- `$cmt` in Codex

If `/cmt` conflicts with another command, use `/core:cmt` in Claude Code.

Use `/workflow:research` in Claude Code or `$workflow:research` in Codex to delegate source research.
The main session assigns research, selects each agent's model and effort and combines the evidence.
The skill also applies when a request needs source research before a review, decision or plan.
Source tools and domain skills supply the source-specific procedures.

## Feature workflow

The `feature` skill runs six visible phases with human checkpoints and independent plan and code reviews.
The files stop at the PR, where CI and any PR reviewer write comments and no file.
For Claude Code, `workflow` ships five role agents: `architect`, `developer`, `code-reviewer`, `qa` and `technical-writer`.
The primary agent briefs each role for its part of a phase.
In the build, a `developer` and a `code-reviewer` take each plan step.
The primary agent commits each accepted step as an unsigned checkpoint, and plan approval covers those local commits.
Before the push, it rewrites the unpushed history into a few atomic commits, and the human signs them.
After the last step, `qa` raises coverage with the `coverage` skill.
After a passing code gate, the human can ask for a challenge pass.
See [the feature workflow guide](plugins/workflow/skills/feature/README.md) for the pipeline, artifacts, review modes and settings.

## Hooks

`hooks/` holds optional `PreToolUse` hooks.
Install them manually:

```bash
hooks/install.sh
```

`block-git-commit` denies `git commit` from a tool call, so the commit stays with the user.
See [hooks/README.md](hooks/README.md).

## Repository layout

```text
.
├── .agents/plugins/              # Codex marketplace
├── .claude-plugin/               # Claude Code marketplace
├── .github/                      # CI workflows and review guides
├── AGENTS.md                     # Repository instructions for agents
├── docs/
│   ├── features/
│   │   ├── backlog.md            # Prioritized deferred work and closed decisions
│   │   └── YYYYMMDD-<slug>/
│   │       ├── code-review.md     # Current code review handoff, created when needed
│   │       ├── feature.md        # Goal, scope and behavior
│   │       └── plan.md           # Markdown tasks, checks and current progress
│   └── src/                      # Astro landing page source
├── hooks/                        # Optional hooks, installed manually
└── plugins/
    ├── core/
    │   ├── .claude-plugin/
    │   ├── .codex-plugin/
    │   └── skills/                # Daily shared skills
    ├── thinking/
    │   ├── .claude-plugin/
    │   ├── .codex-plugin/
    │   └── skills/                # Optional decision workflows
    └── workflow/
        ├── .claude-plugin/
        ├── .codex-plugin/
        ├── agents/                # Role agents for Claude Code
        └── skills/                # Feature lifecycle skills
```

Claude Code and Codex use the same `SKILL.md` for each skill.
Host-specific metadata stays in the matching manifest or `agents/openai.yaml`.

## Developer notes

- Add new skills under `plugins/<plugin-name>/skills/`
- Bump the version of each changed plugin in both of its manifests
- Run `make test` to test installation with Claude Code and Codex
- Run `make validate` to validate the repository and plugin manifests
- Run `make hooks:test` to check the optional hooks
- Run `make docs:install` once and `make docs` to build the landing page
- Run `make docs:dev` for Astro or `make docs:up` for Docker preview

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full checks.

## License

Distributed under the MIT License. See `LICENSE` for more information.
