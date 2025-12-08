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

### 4. Push changes back

```bash
grantkit sync push
```

Or watch for changes and auto-sync:
```bash
grantkit sync watch
```

## Common Commands

| Command | Description |
|---------|-------------|
| `grantkit sync pull` | Download grants from cloud |
| `grantkit sync push` | Upload local changes |
| `grantkit sync watch` | Auto-sync on file changes |
| `grantkit validate` | Run all validation checks |
| `grantkit validate <grant>` | Validate specific grant |
| `grantkit status` | Show grant status and deadlines |
| `grantkit list` | List all grants |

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
