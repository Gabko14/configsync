# configsync (cs)

You wrote a great skill in Claude Code. Now you want it in OpenCode too. So you copy the file, tweak the path, and hope you remember to do it again next time something changes. Repeat for every skill, every MCP server, every global instruction — across every tool.

`cs` keeps your global AI tool configs in sync. One store, backed by git. Import from any tool, apply to any other. No copying, no drift.

## Install

```bash
go install github.com/you/cs@latest
```

## How it works

`cs` tracks your global AI tool configs in a git repo. You import configs from your tools into the repo, and apply them back out. Git handles history, undo, and versioning. `cs` handles the syncing.

```
~/.config/cs/
  skills/          # your skills
  commands/        # your commands
  rules/           # your rules
```

That's it. A git repo with your files. No metadata, no state files, no magic.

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

Initialized git repo: ~/.config/cs/
Ready. Run "cs import" to see what's available.
```

## Import

Run `cs import` with no arguments to preview changes:

```bash
$ cs import
Changes available to import:

  claude:
    ~ CLAUDE.md              (modified 2h ago, +12 -3 lines)
    + skills/new-api-thing   (new, 45 lines)
    + commands/harvest       (new, 12 lines)

  opencode:
    (no changes)

  cs import claude/skills/new-api-thing    import this item
  cs import claude --type skills            import all skills from claude
  cs import claude --all                    import everything from claude
  cs diff claude/CLAUDE.md                  inspect what changed
```

Example import action:

```bash
$ cs import claude/skills/new-api-thing
Imported skills/new-api-thing from claude.
You have uncommitted changes in ~/.config/cs/.
Suggested: git add -A && git commit -m "import(claude): sync new-api-thing"
```

If the store already has uncommitted edits to a file `cs import` would overwrite, the import aborts unless you pass `--force`.

Auto-commit options: `--commit` (one run), `cs config set import.autoCommit true` (always), `--no-commit` (skip once).

## Apply

Run `cs apply` with no arguments to preview changes:

```bash
$ cs apply
Changes to apply:

  opencode:
    + skills/frontend-design   (create)
    ~ skills/api-patterns      (update, +5 -2 lines)

  claude:
    (in sync)

  cs apply opencode/skills/frontend-design   apply this item
  cs apply opencode --all                    apply everything to opencode
  cs apply --all                             apply to all tools
  cs diff opencode/skills/frontend-design    inspect the diff
```

Example apply action:

```bash
 $ cs apply opencode/skills/frontend-design
Backed up current opencode state.
Applied 1 change to opencode.
```

## Restore

If an apply broke something, restore the tool files to their pre-apply state:

```bash
$ cs restore
Restored opencode to pre-apply state. Done.
```

## Diff

Inspect any item before importing or applying:

```bash
$ cs diff claude/CLAUDE.md
  (~, +1 -1)
  - instructions: "Be concise"
  + instructions: "Be concise and direct"

$ cs diff opencode/skills/frontend-design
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

For history, diffs of past changes, and undo — use git:

```bash
$ git log --oneline          # history
$ git diff HEAD~1            # what changed last commit
$ git revert HEAD            # undo last change
```

## Commands

| Command | No args | With args |
|---------|---------|-----------|
| `cs init` | Detect tools, select which to manage | — |
| `cs import` | Show what's available to import | Import specific items |
| `cs apply` | Show what would change | Apply specific changes |
| `cs diff` | — | Show diff for a specific item |
| `cs config` | Show current settings | Set options like `import.autoCommit` |
| `cs restore` | Restore tool files to pre-apply state | — |

## Safety guarantees

- `cs import` and `cs apply` with no args never write anything
- `cs import` never overwrites uncommitted store edits unless you pass `--force`
- `cs` never auto-commits by default
- Auto-commit is opt-in (`--commit` or `import.autoCommit=true`)
- `--no-commit` always skips commit for a single import
- Every apply backs up the files it's about to overwrite
- `cs restore` puts tool files back to their pre-apply state
- Files outside managed paths are never touched
- Full history and undo through git
- Everything is a plain file in a git repo — no lock-in

## Supported tools

| Tool | Import | Apply | Status |
|------|--------|-------|--------|
| Claude Code | yes | yes | supported |
| OpenCode | yes | yes | supported |
| Cursor | - | - | planned |
| GitHub Copilot | - | - | planned |
