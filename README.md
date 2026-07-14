# superpowers-liftoff

An unofficial companion skill for [obra/superpowers](https://github.com/obra/superpowers) that turns settled plans into persistent, resumable, Git-auditable execution workflows for AI agents.

Long-running agent tasks often lose their working context between conversations. superpowers-liftoff gives those tasks a durable checkpoint structure that can be committed with the project, reviewed by humans, and resumed by a fresh agent session.

This is a deliberate **launch action**, not a passive memory system. Discuss and refine an idea wherever you prefer; invoke superpowers-liftoff only when the work is understood well enough to enter a formal implementation workflow.

## Relationship to superpowers

superpowers-liftoff is an **unofficial companion project**. It is not affiliated with, endorsed by, maintained by, or representative of the official [obra/superpowers](https://github.com/obra/superpowers) project.

The dependency is intentionally one-way and mandatory:

- [obra/superpowers](https://github.com/obra/superpowers) supplies the methodology and execution skills: brainstorming, planning, TDD, debugging, subagent-driven or plan-driven execution, review, and branch completion.
- superpowers-liftoff supplies only the persistent documentation layer: status, immutable task briefs, append-only execution logs, test records, and commit traceability.
- If the required superpowers skills are unavailable, superpowers-liftoff refuses to start. There is no reduced-function fallback.

superpowers' subagent-driven development uses `.superpowers/sdd/progress.md` as a lightweight recovery ledger. That file is useful working-session scratch, but it is git-ignored and `git clean -fdx` removes it. superpowers-liftoff is complementary: its records live under `docs/job/`, are intended to be committed, and provide a durable, cross-session audit trail.

## Core design

Each job gets one workspace:

```text
docs/job/<job-slug>/
├── 00-discussion.md
├── 01-plan.md
├── 02-tasks.md
├── 03-phases.md
├── 04-test-plan.md
├── 05-test-cases.md
├── 06-test-report.md
├── phases/
│   └── phase-N-log.md
└── tasks/
    └── phase-N-<name>/
        └── task-XX-<name>.md
```

The numbered files are stable workflow artifacts, while `phases/` and `tasks/` are independent top-level directories:

- `03-phases.md` is the single resume entry point. A new session reads it first to find the current phase, current task, blockers, and next action.
- Checkboxes in `02-tasks.md` are the source of truth for task completion.
- `tasks/` contains detailed task briefs. Once execution begins, those briefs remain unchanged.
- `phases/` contains append-only records of what actually happened, including deviations, verification evidence, and commit hashes.
- Commit messages connect each task to its implementation and execution log through a consistent `phaseN/taskNN` convention.

This separation keeps resumption cheap: agents do not need to reload every plan, task, and historical log just to discover where the work stopped.

## Typical usage

First, discuss the problem freely and settle the important decisions:

```text
You: We have agreed on the migration design and its constraints.
     superpowers-liftoff, help me start implementation.
```

That explicit invocation is the handoff from open-ended thinking to tracked execution. The skill verifies that superpowers is available, creates the initial durable workspace, and then delegates each methodology step to the appropriate superpowers skill.

Do not invoke it merely to record every conversation. Use it when you want to formalize an understood piece of work into a resumable implementation process.

## Installation

### Prerequisite

Install [obra/superpowers](https://github.com/obra/superpowers#installation) first, following the official instructions for every agent harness where you plan to use superpowers-liftoff.

### Claude Code

Project-level installation:

```bash
git clone https://github.com/joisun/superpowers-liftoff.git \
  .claude/skills/superpowers-liftoff
```

User-level installation:

```bash
git clone https://github.com/joisun/superpowers-liftoff.git \
  ~/.claude/skills/superpowers-liftoff
```

See the official [Claude Code skills documentation](https://code.claude.com/docs/en/skills) for discovery and precedence details.

### Codex

For Codex installations that use Codex-specific skill directories:

```bash
# Project-level
git clone https://github.com/joisun/superpowers-liftoff.git \
  .codex/skills/superpowers-liftoff

# User-level
git clone https://github.com/joisun/superpowers-liftoff.git \
  ~/.codex/skills/superpowers-liftoff
```

Current Codex documentation standardizes repository and user authoring locations under `.agents/skills/`. If Codex does not discover the paths above, use:

```bash
# Project-level
git clone https://github.com/joisun/superpowers-liftoff.git \
  .agents/skills/superpowers-liftoff

# User-level
git clone https://github.com/joisun/superpowers-liftoff.git \
  ~/.agents/skills/superpowers-liftoff
```

Alternatively, the open Agent Skills CLI supports Codex:

```bash
# Project-level
npx skills add https://github.com/joisun/superpowers-liftoff \
  --agent codex

# User-level
npx skills add https://github.com/joisun/superpowers-liftoff \
  --agent codex --global
```

See the official [Codex skills documentation](https://developers.openai.com/codex/skills) for the latest discovery locations. Codex can also use `$skill-installer` to install a skill from another repository.

### Verify the installation

Start or refresh the relevant agent, then ask:

```text
Can you see the superpowers-liftoff skill? Do not run it yet.
```

In Codex CLI or the IDE extension, `/skills` should also list the skill. If it does not appear, restart the agent and confirm that the repository root contains `SKILL.md` directly rather than another nested `superpowers-liftoff/` directory.

## License

See [LICENSE](LICENSE).

## Acknowledgments

Thanks to [Jesse Vincent](https://github.com/obra) and the contributors to [obra/superpowers](https://github.com/obra/superpowers) for the methodology, skill suite, and ideas that make this persistent execution layer useful.
