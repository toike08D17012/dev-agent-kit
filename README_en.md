---
title: Dev Agent Kit
description: Manage shared instructions, Skills, and Agents for Coding Agents and distribute them to repositories
---

# Dev Agent Kit

[日本語](README.md) | English

A repository for managing shared instructions, Skills, and Agents for Coding Agents. A CLI distributes the files in `agent-source/` to your repositories so Codex and Claude Code can use common development policies and workflows.

## 1. What this repository manages

| Type | Contents | Source |
| --- | --- | --- |
| Shared instructions | Development principles, decision policy, validation scope, and language policies | [agent-source/instructions/AGENTS.md](agent-source/instructions/AGENTS.md) |
| Language-specific instructions | Editing rules for Python, Markdown, and Shell | [agent-source/instructions/](agent-source/instructions/) |
| Skills | Procedures for repository research, implementation planning, and quality checks | [agent-source/skills/](agent-source/skills/) |
| Agents | Independent repository investigation and implementation review | [agent-source/agents/](agent-source/agents/) |

Shared content is maintained in the source files. The CLI adapts output paths and Agent definition formats for each tool. Claude Code-specific instructions are maintained in [agent-source/instructions/CLAUDE.md](agent-source/instructions/CLAUDE.md).

## 2. Add assets to a repository

Check out this repository and run the following from its root with `uv` and Python 3.14 or later available:

```bash
uv sync
uv run dev-agent-kit --target-dir /path/to/repository
```

By default, the command generates files for Codex and Claude Code. If `--target-dir` is omitted, files are distributed to the current directory.

### Output paths

Paths below are relative to the target repository root.

| Target | Output paths |
| --- | --- |
| Always generated | `AGENTS.md`, `.agents/instructions/*.md` |
| Any host enabled | `.agents/skills/`, `.agents/agents/` |
| Codex | `.codex/agents/*.toml` |
| Claude Code | `.claude/CLAUDE.md`, `.claude/skills`, `.claude/agents` |

`.claude/CLAUDE.md` references the root `AGENTS.md`.

### Select target tools

Use `--disable-codex` or `--disable-claude-code` to disable output for an individual tool. For example, to generate only Codex assets:

```bash
uv run dev-agent-kit --target-dir /path/to/repository --disable-claude-code
```

`AGENTS.md` and `.agents/instructions/*.md` are generated even when all tools are disabled. To use a different source directory, pass `--source-dir /path/to/agent-source`. The default source is `./agent-source`.

### Update existing files

Existing files with identical contents are left as they are. Files with different contents cause an error. Review the differences and use `--force` only when you intend to overwrite them.

```bash
uv run dev-agent-kit --target-dir /path/to/repository --force
```

Files are written one at a time, so an error can leave earlier outputs in place. Files removed from the source and existing files for disabled tools are not automatically deleted.

Claude Code uses relative symlinks from `.claude/agents` and `.claude/skills` to their corresponding directories under `.agents/`. To migrate an existing checkout, review and move any physical directories at those paths aside, then rerun the CLI. Merge any custom files you need into the shared directories. This requires a filesystem and permissions that allow symlink creation.

## 3. Maintain instructions, Skills, and Agents

To update shared policies or workflows, edit the relevant files in `agent-source/` and redistribute them to target repositories with the CLI. Supporting files such as Skill templates are distributed as well.

To apply changes to this repository itself, review the differences and run:

```bash
uv run dev-agent-kit --target-dir . --force
```

Edits made directly to generated files in a target repository do not update the source. A later run with `--force` can overwrite those edits, so maintain changes you want to keep sharing in the source files.

### Main Skills

| Skill | Responsibility |
| --- | --- |
| `repository-research` | Investigate a focused question with evidence or create and refresh a repository map |
| `implementation-plan` | Identify grounded change locations, implementation order, and validation |
| `implementation-review` | Review requirements coverage, regressions, and test adequacy |
| `verify-changes` | Run repository wrappers for the requested or affected scope |

For a typical implementation request, investigate, plan, implement, and verify in the same workflow. Ask for user input when an unresolved decision materially affects scope, compatibility, or another significant constraint.

When the request is limited to research, planning, or review, return the requested findings or plan. Share plans in the conversation by default and save them when requested or needed for handoff. Start with checks directly related to the change and expand coverage for changes that affect shared APIs, CI, or other broad surfaces.

Use `repository-investigator` for a bounded independent investigation and `code-reviewer` for independent review of a consequential change or plan. Both roles are read-only. The main agent synthesizes findings and applies authorized fixes.

The `verify-changes` skill uses wrappers under `scripts/pre-commit/`. Provide compatible wrappers in the target repository or adapt the skill to the available checks.

## 4. Develop and validate this repository

The distribution CLI is implemented in Python, with dependencies managed by `uv`. VS Code Dev Container and Docker configuration are also included.

### Quality checks

Use the dedicated wrappers in `scripts/pre-commit/`, starting with files or tests relevant to the change.

```bash
./scripts/pre-commit/pytest.sh tests/test_agent_distribution.py
./scripts/pre-commit/ruff-check.sh src/dev_agent_kit tests
./scripts/pre-commit/ruff-format.sh --check src/dev_agent_kit tests
./scripts/pre-commit/mypy.sh src/dev_agent_kit
```

Use read-only options for verification. Apply Ruff's `--fix` or a writing formatter only when automatic changes are intended, keeping the target scope focused.

The wrappers use tools from PATH. For host execution, install the development dependencies, ShellCheck, and shfmt.

`pytest.sh` treats exit code `5` (no tests collected) as a successful wrapper exit, but no tests were executed in that case.

### Main directories

| Path | Purpose |
| --- | --- |
| `agent-source/` | Source instructions, Skills, and Agents |
| `src/dev_agent_kit/` | Distribution CLI and tool-specific output logic |
| `tests/` | Tests for distribution and other behavior |
| `.agents/`, `.codex/agents/`, `.claude/` | Distributed assets used in this repository |
| `scripts/pre-commit/` | Quality-check wrappers |
| `.devcontainer/`, `docker/` | Development environment for this repository |
