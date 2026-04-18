# GrantKit Workflow Skill

Use this skill when working with grant proposals using the GrantKit CLI. This skill provides patterns for the pull → edit → validate → push workflow.

## Prerequisites

GrantKit CLI must be installed:
```bash
pip install grantkit
```

And authenticated:
```bash
grantkit auth login
```

## Core Workflow

### 1. Pull grants from cloud

```bash
grantkit sync pull
```

This downloads all grants to local markdown files in the current directory structure:
```
my-grants/
├── nsf-cssi/
│   ├── grant.yaml          # Grant metadata
│   └── responses/
│       ├── abstract.md
│       ├── broader_impacts.md
│       └── technical_approach.md
├── arnold-labor/
└── ...
```

### 2. Edit responses

Grant responses are markdown files with YAML frontmatter:

```markdown
---
title: Broader Impacts
key: broader_impacts
word_limit: 2500
status: draft
---

# Broader Impacts

Your content here...
```

Edit these files directly. The AI can read and modify them like any other file.

### 3. Validate before pushing

```bash
grantkit validate
```

Or validate a specific grant:
```bash
grantkit validate nsf-cssi-elements
```

Validation checks:
- Word/character limits
- Required sections present
- NSF PAPPG formatting rules (80+ checks)
- Budget arithmetic

### 4. Check what would happen before pushing

```bash
grantkit sync status
```

This prints a plan table of what's changed locally, what's changed on
cloud, and whether anything conflicts. Exits 2 if conflicts exist.
Always run this before `push` when you don't know the history.

### 5. Push changes back

```bash
grantkit sync push
```

If cloud has been modified since you last pulled for any entity you're
trying to push, `push` exits 1 with a conflict plan and does **not**
upsert. Resolve by pulling (adopt cloud) or re-running with `--force`
(overwrite cloud). Preview with `--dry-run` at any time.

`grantkit sync watch` is still available for auto-sync during active
editing, but prefer explicit `push` when collaborating — conflicts
surface immediately instead of after several silent watches.

## Common Commands

| Command | Description |
|---------|-------------|
| `grantkit sync pull` | Download grants from cloud; updates baseline |
| `grantkit sync push` | Upload local changes; blocks on conflicts |
| `grantkit sync status` | Show local/cloud/conflict differences |
| `grantkit sync diff` | Textual diffs for response files that differ |
| `grantkit sync push --dry-run` | Preview a push without touching cloud |
| `grantkit sync push --force` | Overwrite cloud even if conflicted |
| `grantkit sync watch` | Auto-sync on file changes |
| `grantkit validate` | Run all validation checks |
| `grantkit validate <grant>` | Validate specific grant |
| `grantkit status` | Show grant status and deadlines |
| `grantkit list` | List all grants |

## Conflict-safe sync baseline

GrantKit tracks what the cloud looked like at your last pull/push in
`.grantkit/state.json`. This is what lets `push` detect that a
teammate edited the cloud copy since you last pulled, and refuse to
silently overwrite their work.

`.grantkit/state.json` is per-machine metadata — it should be
gitignored. Each client rebuilds its own baseline on pull. If you
delete it, conflict detection is downgraded to "trust local" until
the next pull establishes a fresh baseline.

## Working with Responses

When asked to improve a grant response:

1. Read the response file to understand current content
2. Check the `word_limit` in frontmatter
3. Make improvements while respecting the limit
4. Run `grantkit validate` to verify compliance
5. Use `grantkit sync push` when ready

## File Locations

Grants are stored in the directory specified by `grantkit config get grants_dir` (default: `~/grants` or current working directory if a `.grantkit` folder exists).

## Tips

- Always pull before starting work to get latest changes
- Validate frequently during editing, not just at the end
- Use `grantkit sync watch` for real-time collaboration
- Check `grant.yaml` for deadlines and submission requirements

## Version Control with Git (Optional)

GrantKit stores grants as local markdown files, which means you can track them with Git for full version history, branching, and collaboration via GitHub.

### Setting Up Git for Your Grants

```bash
# Navigate to your grants directory
cd ~/grants  # or wherever grantkit stores files

# Initialize git repo
git init

# Create .gitignore (optional - exclude any local config)
echo ".grantkit-local" > .gitignore

# Initial commit
git add .
git commit -m "Initial grant setup"

# (Optional) Push to GitHub for backup/collaboration
gh repo create my-grants --private --source=. --push
```

### Recommended Git Workflow

```bash
# Start of work session
grantkit sync pull              # Get latest from GrantKit cloud
git add . && git commit -m "Sync from cloud"

# ... do your editing with Claude Code, Cursor, etc ...

# Before pushing back
git add . && git commit -m "Improve broader impacts section"
grantkit validate               # Check compliance
grantkit sync status            # Confirm nothing on cloud has moved
grantkit sync push              # Upload to cloud; blocks on conflicts

# End of session
git push                        # Backup to GitHub
```

### Branching for Draft Versions

```bash
# Create a branch for experimental changes
git checkout -b radical-rewrite

# Make big changes...
# If they work out:
git checkout main
git merge radical-rewrite

# If not:
git checkout main
git branch -D radical-rewrite
```

### Collaboration via GitHub

If multiple people are working on a grant:

1. Share the GitHub repo (add collaborators)
2. Each person works on their branch
3. Use pull requests to review changes
4. Merge to main, then `grantkit sync push` to update cloud

**Note:** GrantKit cloud is the source of truth for the web app. Git is for local version history and backup. Always `grantkit sync pull` before starting work to avoid conflicts.
