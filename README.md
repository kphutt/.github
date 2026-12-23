# Cross-Project Conventions

Standards and patterns shared across [kphutt](https://github.com/kphutt) repositories.

## Project Documentation Lifecycle

This is the documentation structure for these repositories. Many have only part of it so far:

```
ROADMAP.md                              # root — prioritized big rocks
<project>-backlog.md                    # root — open work
<project>-archive.md                    # root — closed work
<project>-notes.md                      # root — facts git can't show
docs/
  decisions/
    0001-short-title.md                 # one decision per file
    0002-short-title.md
  design/
    {initiative}/
      brainstorm.md                     # required scratchpad per initiative
```

**Lifecycle:** Roadmap item &rarr; brainstorm &rarr; decisions &rarr; code

## ROADMAP.md

The PM view. Prioritized list of what's next. It is the plan, not the work queue. Open work lives in the backlog files, described next, or in GitHub issues where a repository has none. Items are big rocks (features, refactors, architectural changes). Mark completed items with ~~strikethrough~~ and checkmark.

## Backlog files

Repositories under active work keep their work in three root files, each named for the project:

| File | Holds |
|---|---|
| `<project>-backlog.md` | Open work. The section a row sits in is its status |
| `<project>-archive.md` | Closed work, newest first |
| `<project>-notes.md` | Facts git can't show, and dated decisions |

The format, its rules and a setup guide are in the [backlog standard](https://github.com/kphutt/skills/tree/main/skills/backlogs).

Feature pull requests never edit the three files. Only the maintainer's separate backlog pull request does, opened from the main branch after other pull requests merge. Its title starts with `chore(backlog):`. The files are written for a public reader: no local paths, no personal data, no private links, no unfixed security findings.

The other repositories have not moved to these files yet, this one included. A next step that stays open after a commit goes in the backlog files, or in a GitHub issue where a repository has none. It does not go in the commit message.

## Decision Records (`docs/decisions/`)

One file per decision, numbered sequentially (`0001`, `0002`, ...). Append-only — never edit after writing. If a decision is reversed, write a new record that supersedes it.

### Template

```markdown
# Short title (verb phrase)

## Status
Accepted | Superseded by 0042

## Context
What's the situation? What forces are at play? Value-neutral facts.

## Decision
What did we decide? "We will..." in active voice.

## Consequences
What follows from this — good, bad, and neutral.
```

### When to write one

- You chose between alternatives (language, library, architecture)
- You discovered something surprising that changed your approach
- You'd be annoyed if future-you had to re-derive the reasoning
- You wouldn't — skip it. Not every choice needs a record.

## Initiative Brainstorms (`docs/design/{name}/brainstorm.md`)

Required for every initiative. Dump sub-tasks, open questions, half-baked ideas, trade-off analysis before building. Messy by design. When something settles, it graduates to a decision record in `docs/decisions/`.

## AGENTS.md Convention

Most repos have an `AGENTS.md` at their root — the tool-agnostic ([agents.md](https://agents.md)) entry point that AI coding assistants read: build commands, architecture overview, key patterns, testing notes, and a pointer to the docs structure.

Not a substitute for `README.md`. The README is for humans browsing GitHub. `AGENTS.md` is for AI coding assistants that need to understand the codebase fast.

## Commit Style

The subject starts with a type prefix, then a short summary in the imperative mood, present tense. A scope in brackets after the type is optional. The subject describes the change, not the file.

The usual types:
- `feat:` for new behaviour
- `fix:` for a repair
- `docs:` for text
- `test:` for tests
- `ci:` for build and check setup
- `chore:` for upkeep

Examples:
- `fix: download the server jar once when two runs start together`
- `docs: say what the sandbox leaves open`
- `chore(backlog): sync to 31a6bd9`

The prefix format comes from [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).

## Bootstrapping a New Project

1. Create the repo and clone it
2. Add `README.md` — what it is, how to use it
3. Add `AGENTS.md` — architecture, build commands, conventions
4. Add `ROADMAP.md` — initial priorities
5. Create `docs/decisions/` and `docs/design/` directories
6. Add the three backlog files, following the backlog standard's [setup guide](https://github.com/kphutt/skills/blob/main/skills/backlogs/HOW-TO-START.md)

## What We Don't Do

- No second project-level backlog file. The archive and notes files are not backlogs. An initiative whose phases ship separately may keep a phased plan in `docs/design/{name}/backlog.md`
- No decisions inside initiative folders — they're project-wide, not initiative-scoped
- No formal RFC process for solo/small team work — that's for collecting feedback from others
- No maintaining a decision index file — `ls docs/decisions/` is the index
