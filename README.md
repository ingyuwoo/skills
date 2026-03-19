# Skills

A collection of [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code/skills) for software engineering workflows.

## Available Skills

| Skill | Description |
|-------|-------------|
| [legacy-docs](legacy-docs/) | Generate concise documentation for legacy codebases, focusing on knowledge not discoverable by code search |

## Installation

Copy a skill directory into `~/.claude/skills/`:

```bash
cp -r legacy-docs ~/.claude/skills/legacy-docs
```

Or symlink it:

```bash
ln -s "$(pwd)/legacy-docs" ~/.claude/skills/legacy-docs
```

## Usage

Once installed, invoke the skill in Claude Code by asking it to document a codebase:

> "document this repo"
> "write docs for this codebase"
> "create architecture docs"
