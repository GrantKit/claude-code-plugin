# GrantKit Claude Code Plugin

AI-native grant writing workflows for [Claude Code](https://claude.com/claude-code). Skills and commands for working with the [GrantKit CLI](https://github.com/GrantKit/grantkit).

## What This Plugin Does

This plugin provides Claude Code with knowledge about:

- **GrantKit CLI workflows** - pull, edit, validate, push patterns
- **NSF grant writing best practices** - formatting, structure, common pitfalls
- **Slash commands** for common tasks like reviewing proposals and improving sections

It does NOT duplicate CLI functionality - it helps Claude use the CLI effectively.

## Installation

### Prerequisites

1. [Claude Code](https://claude.com/claude-code) installed
2. [GrantKit CLI](https://github.com/GrantKit/grantkit) installed and authenticated:
   ```bash
   pip install grantkit
   grantkit auth login
   ```

### Install the Plugin

```bash
claude plugins add GrantKit/claude-code-plugin
```

Or clone and add locally:
```bash
git clone https://github.com/GrantKit/claude-code-plugin.git
claude plugins add ./claude-code-plugin
```

## Usage

### Skills

Skills are automatically available when relevant. Ask Claude about grant writing and it will use the appropriate skill.

| Skill | Description |
|-------|-------------|
| `grantkit-workflow` | CLI commands, file structure, sync patterns |
| `grantkit-writing` | NSF best practices, section guidance, templates |

### Slash Commands

| Command | Description |
|---------|-------------|
| `/grant-improve [section]` | Improve a specific response section |
| `/grant-review [grant]` | Full proposal review with actionable feedback |
| `/grant-status [grant]` | Quick status, deadlines, completion |
| `/grant-sync [pull\|push]` | Sync with cloud |

### Examples

**Improve a section:**
```
/grant-improve broader_impacts
```

**Review before submission:**
```
/grant-review nsf-cssi
```

**Check deadlines:**
```
/grant-status
```

**Start a work session:**
```
/grant-sync pull
```

## Skills Reference

### grantkit-workflow

Teaches Claude about:
- `grantkit sync pull/push/watch` commands
- Local file structure (grant.yaml, responses/*.md)
- YAML frontmatter format
- Validation workflow

### grantkit-writing

Teaches Claude about:
- NSF proposal structure (Summary, Description, Budget, etc.)
- Intellectual Merit vs Broader Impacts
- PAPPG formatting requirements
- Common pitfalls and how to avoid them
- Program-specific guidance (CSSI, CAREER, etc.)

## Development

### Plugin Structure

```
claude-code-plugin/
├── .claude-plugin/
│   └── plugin.json          # Plugin metadata
├── skills/
│   ├── grantkit-workflow/
│   │   └── SKILL.md         # CLI workflow knowledge
│   └── grantkit-writing/
│       └── SKILL.md         # NSF writing guidance
├── commands/
│   ├── grant-improve.md     # /grant-improve command
│   ├── grant-review.md      # /grant-review command
│   ├── grant-status.md      # /grant-status command
│   └── grant-sync.md        # /grant-sync command
└── README.md
```

### Contributing

1. Fork the repo
2. Add/improve skills or commands
3. Test with `claude plugins add ./your-fork`
4. Submit a PR

## Related

- [GrantKit CLI](https://github.com/GrantKit/grantkit) - The command-line tool
- [GrantKit Web App](https://app.grantkit.io) - Browser-based editing
- [GrantKit Docs](https://docs.grantkit.io) - Full documentation
- [grantkit.io](https://grantkit.io) - Project homepage

## License

Apache 2.0
