# configsync (cs)

Stop hand-syncing AI tool configs.

`cs` manages your AI assistant configuration from a single source and keeps tools like Claude, OpenCode, and Cursor in sync — safely and predictably.

## Install

```bash
go install github.com/you/cs@latest
```

## How it works

`cs` tracks your AI tool configs in a central store. Nothing is written without a preview. Nothing is applied without a snapshot. Everything can be undone.

```
~/.config/cs/
  store/            # your skills, commands, and rules
  state.json        # tracks what changed since last sync
  snapshots/        # backups for undo
```

## Quick start

```bash
$ cs init
Detected tools:
  claude     ~/.claude/
  opencode   ~/.config/opencode/
  cursor     ~/.cursor/

? Select tools to manage:
  [x] claude
  [x] opencode
  [ ] cursor

Created: ~/.config/cs/
Ready. Run "cs import" to see what's available.
```

## Import

Run `cs import` with no arguments to see what your tools have that cs doesn't:

```bash
$ cs import
Changes available to import:

  claude:
    ~ CLAUDE.md             (modified 2h ago, +12 -3 lines)
    + skill/new-api-thing   (new, 45 lines)
    + command/harvest        (new, 12 lines)

  opencode:
    (no changes)

  cs import claude/skill/new-api-thing     import this item
  cs import claude --type skills           import all skills from claude
  cs import claude --all                   import everything from claude
  cs diff claude/CLAUDE.md                 inspect what changed
```

Pass arguments to act:

```bash
$ cs import claude/skill/new-api-thing
Imported skill/new-api-thing from claude.
```

Or import in bulk:

```bash
$ cs import claude --type skills
Imported 10 skills from claude.
```

## Apply

Run `cs apply` with no arguments to see what would change across your tools:

```bash
$ cs apply
Changes to apply:

  opencode:
    + skill/frontend-design    (create)
    ~ skill/api-patterns       (update, +5 -2 lines)

  claude:
    (in sync)

  cs apply opencode/skill/frontend-design    apply this item
  cs apply opencode --all                    apply everything to opencode
  cs apply --all                             apply to all tools
  cs diff opencode/skill/frontend-design     inspect the diff
```

Pass arguments to act:

```bash
$ cs apply opencode/skill/frontend-design
Snapshot saved. Applied 1 change to opencode.
```

Or apply everything:

```bash
$ cs apply --all
Snapshot saved. Applied 2 changes.
```

## Diff

Inspect any item — live or from a past operation:

```bash
$ cs diff claude/CLAUDE.md
  (~, +1 -1)
  - instructions: "Be concise"
  + instructions: "Be concise and direct"

$ cs diff opencode/skill/frontend-design
  (new file, +45)
  + # Frontend Design
  +
  + Guidelines for building clean, accessible UIs.
  +
  + ## Rules
  + - Use semantic HTML
  + - Mobile-first responsive design
  + ...
```

## Log

```bash
$ cs log
#3  2026-02-15 10:32  apply  2 changes to opencode
    + skill/frontend-design
    ~ skill/api-patterns

#2  2026-02-14 16:05  import  3 items from claude
    + skill/new-api-thing
    + command/harvest
    ~ CLAUDE.md

#1  2026-02-14 09:00  init

  cs diff #3                     see all diffs for an operation
  cs diff #3 skill/api-patterns  see one specific diff
```

## Undo

```bash
$ cs undo
Will undo operation #3 (apply, 2 changes to opencode):
    - skill/frontend-design    (remove)
    ~ skill/api-patterns       (revert)

  cs diff #3                              see all diffs
  cs diff #3 skill/api-patterns           see one diff

Undo? [y/n] y
Restored. Done.
```

Want to go further back? Run `cs undo` again.

## Commands

| Command | No args | With args |
|---------|---------|-----------|
| `cs init` | Detect tools, select which to manage | — |
| `cs import` | Show what's available to import | Import specific items |
| `cs apply` | Show what would change | Apply specific changes |
| `cs diff` | — | Show diff for an item or operation |
| `cs log` | Show operation history with changes | — |
| `cs undo` | Preview + undo last operation | — |

## Safety guarantees

- `cs import` and `cs apply` with no args never write anything
- Every apply creates a snapshot first
- Files outside managed paths are never touched
- Full operation history with `cs log`
- Undo any operation with `cs undo`

## Supported tools

| Tool | Import | Apply | Status |
|------|--------|-------|--------|
| Claude Code | yes | yes | supported |
| OpenCode | yes | yes | supported |
| Cursor | - | - | planned |
| GitHub Copilot | - | - | planned |
