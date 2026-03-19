---
name: legacy-docs
description: Use when documenting a legacy or unfamiliar codebase for both humans and LLMs. Generates concise, self-contained docs in docs/ that focus on knowledge NOT discoverable by code search. Trigger when the user says "document this repo", "write docs for this codebase", "create architecture docs", "make this repo understandable", "onboard me onto this project", or any request to make a codebase comprehensible to new engineers or AI tools. Also trigger when exploring a repo that lacks documentation or when the user wants to understand how a legacy system works. Even if the user just says "I need docs" or "this repo has no documentation", use this skill.
---

# Legacy Repo Documenter

Generate concise, consistent documentation for legacy codebases. Each document is self-contained and focuses on knowledge that **cannot be discovered by searching the code**. Document size varies by type — keep them as short as possible while still being useful. Hard ceiling: 250 lines. If any doc exceeds it, split into sub-docs.

## Core Principle: Document the Undiscoverable

Code search finds function signatures, imports, type definitions, and file contents. Don't repeat that. Instead, document:

- **How** components connect to each other
- **Why** patterns and decisions exist
- **What** the overall data/request flow looks like
- **Where** business rules span multiple files
- **When** things break — gotchas, edge cases, workarounds

If someone could find it with `grep`, it doesn't belong in these docs.

## Document Catalog

Not every repo needs every doc. After reconnaissance, select which ones apply.

| File Name | When to Include | Target Lines | Covers |
|-----------|----------------|-------------|--------|
| `architecture-overview.md` | Always | 150-250 | Components, tech stack, request flow, system boundaries |
| `data-model.md` | Has a database | 100-200 | Entities, relationships, non-obvious fields |
| `api-surface.md` | Exposes APIs | 80-150 | Endpoints, contracts, auth, versioning |
| `business-logic.md` | Has domain rules | 100-250 | Calculations, state machines, validation rules |
| `configuration.md` | Has config/env vars | 50-100 | Environment setup, feature flags, secrets structure |
| `integrations.md` | Talks to external services | 80-150 | Third-party APIs, queues, webhooks |
| `key-workflows.md` | Always | 100-200 | Critical paths through the system, end-to-end |
| `deployment.md` | Has deploy config | 80-150 | Infrastructure, CI/CD, how to deploy |
| `gotchas.md` | Always | 50-120 | Traps, workarounds, undocumented behaviors |
| `glossary.md` | Has domain jargon | 30-80 | Terms, acronyms, internal naming conventions |
| `INDEX.md` | Always | 20-40 | Links to all docs with one-line summaries |

Size principle: each doc should be as short as possible while remaining useful. A glossary with 5 terms should be 15 lines, not padded to 30. The ranges above are upper guides, not targets to fill. Hard ceiling is 250 lines — split into sub-docs if exceeded.

## Process

### Phase 1: Reconnaissance

Scan the repo to understand its shape. Use parallel exploration:

1. **File tree** — Glob patterns to map structure (`**/*.java`, `**/*.ts`, etc.)
2. **Tech stack** — Read package files (package.json, pom.xml, build.gradle, requirements.txt, go.mod, Gemfile, etc.)
3. **Entry points** — Find main files, server startup, route definitions
4. **Config files** — .env.example, docker-compose, CI configs, infrastructure-as-code
5. **Existing docs** — README, CLAUDE.md, wiki references
6. **Database** — Schema files, migrations, ORM models
7. **External integrations** — HTTP clients, SDK imports, queue consumers/producers

### Phase 2: Plan

Present a doc plan based on what you found:

```
Based on my scan of [repo-name]:

  architecture-overview.md  — [why: brief reason]
  data-model.md             — [why: brief reason]
  api-surface.md            — [why: brief reason]
  integrations.md           — [skip: no external service calls found]
  ...

Proceed with this plan, or adjust?
```

Wait for user confirmation before writing.

### Phase 3: Deep Analysis & Writing

For each selected doc:

1. **Targeted reading** — Read only source files relevant to this doc topic
2. **Write** — Follow the standard template and content guidelines (see `references/doc-guidelines.md`)
3. **Cross-reference** — Add "See Also" links to related docs in the set

Use parallel subagents for independent docs to speed things up. Each subagent gets the full context from Phase 1 plus the specific files it needs.

### Phase 4: Index & AI Agent Pointers

Create `docs/INDEX.md` as the entry point:

```markdown
# Documentation Index

> Documentation for [repo-name]. Each doc is self-contained and covers
> knowledge not easily discoverable by code search alone.

| Document | Summary |
|----------|---------|
| [Architecture Overview](architecture-overview.md) | One-line summary |
| [Data Model](data-model.md) | One-line summary |
| ... | ... |

Generated: YYYY-MM-DD
```

Then, if they don't already exist, create AI agent pointer files so tools auto-discover the docs:

1. **Create `AGENTS.md`** at the repo root (skip if it already exists):

```markdown
# AI Agent Guide

For architecture, data flow, business logic, and gotchas, see [docs/INDEX.md](docs/INDEX.md).
```

2. **Create `CLAUDE.md` symlink** at the repo root (skip if it already exists):

```bash
ln -s AGENTS.md CLAUDE.md
```

This ensures both Claude Code (reads `CLAUDE.md`) and GitHub Copilot (reads `AGENTS.md`) find the docs with zero duplication.

## Document Template

Every doc follows this exact structure:

```markdown
# [Title]

> One-line: what this doc covers and why you'd read it.

## Overview

2-3 paragraphs max. Set context — what problem does this part of the
system solve? What mental model helps you understand it?

## [Content Sections]

H2 for major sections, H3 for subsections.

## See Also

- [Related Doc](related-doc.md) — why it's related
```

### Formatting rules

- **Diagrams** (ASCII or mermaid) for: request/data flow, component relationships, state machines
- **Tables** for: config options, endpoint summaries, entity overviews
- **Code blocks** ONLY for: example requests/responses, config snippets that need explanation, commands
- **Never include**: full function implementations, complete type definitions, import lists, line-by-line code walkthroughs

### Writing style

- Concise, declarative sentences
- Present tense ("The service processes..." not "The service will process...")
- Name files and functions as `file:function` pointers, not code dumps
- Explain relationships and "why", not "what the code says"

For detailed content guidelines per doc type, read `references/doc-guidelines.md`.
