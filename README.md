# GrantKit Claude Code Plugin

AI-native grant writing workflows for [Claude Code](https://claude.com/claude-code). Skills and commands for working with the [GrantKit CLI](https://github.com/GrantKit/grantkit).

## What This Plugin Does

This plugin provides Claude Code with knowledge about:

- **GrantKit CLI workflows** - the five verbs (`init`, `check`, `build`, `review`, `status`) and the files they read and write
- **NSF grant writing best practices** - formatting, structure, common pitfalls
- **Slash commands** for common tasks like scaffolding a project, tracking status, improving sections, and reviewing a proposal before submission

It does NOT duplicate CLI functionality - it helps Claude use the CLI effectively. GrantKit itself is a stateless, local-first engine: no account, no cloud service, no AI calls of its own.

## Installation

### Prerequisites

1. [Claude Code](https://claude.com/claude-code) installed
2. [GrantKit CLI](https://github.com/GrantKit/grantkit) installed:

   ```bash
   pip install grantkit
   # or: uv tool install grantkit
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
| `grantkit-workflow` | CLI mechanics: the five verbs, project layout, funder rule packs, `status.json`, plain-text portals |
| `grantkit-writing` | NSF best practices, section guidance, templates |

### Slash Commands

| Command | Description |
|---------|-------------|
| `/grant-init [funder-pack]` | Scaffold a new grant project from a funder rule pack |
| `/grant-status [path]` | Completion, word counts, deadline, and lint health |
| `/grant-improve [section]` | Improve a section, driven by `check` findings |
| `/grant-review [path]` | Full-proposal review: rubric-based panel simulation |

### Examples

**Start a new grant:**

```text
/grant-init nsf-pappg
```

**Check status and deadlines:**

```text
/grant-status
```

**Improve a section:**

```text
/grant-improve broader_impacts
```

**Review before submission:**

```text
/grant-review
```

## Skills Reference

### grantkit-workflow

Teaches Claude about:

- The five verbs (`init`, `check`, `build`, `review`, `status`) and their flags
- Project layout: `grant.yaml`, `responses/*.md`, `budget.yaml`, `references.bib`
- `format: prose` vs `format: fields` sections
- What `check` catches, including placeholder directives (`[MAX: ...]`, `[NEED INPUT]`) and the plain-text-portal paste-from-build-output rule
- The `status.json` contract
- Funder rule packs (`nsf-pappg`, `nuffield-rda`, `pbif`)
- The MCP server and the composite GitHub Action for CI

### grantkit-writing

Teaches Claude about:

- NSF proposal structure (Summary, Description, Budget, etc.)
- Intellectual Merit vs Broader Impacts
- PAPPG formatting requirements
- Common pitfalls and how to avoid them
- Program-specific guidance (CSSI, CAREER, etc.)

## Development

### Plugin Structure

```text
claude-code-plugin/
├── .claude-plugin/
│   └── plugin.json          # Plugin metadata
├── skills/
│   ├── grantkit-workflow/
│   │   └── SKILL.md         # CLI mechanics knowledge
│   └── grantkit-writing/
│       └── SKILL.md         # NSF writing guidance
├── commands/
│   ├── grant-init.md        # /grant-init command
│   ├── grant-improve.md     # /grant-improve command
│   ├── grant-review.md      # /grant-review command
│   └── grant-status.md      # /grant-status command
└── README.md
```

### Contributing

1. Fork the repo
2. Add/improve skills or commands
3. Test with `claude plugins add ./your-fork`
4. Submit a PR

## Related

- [GrantKit CLI](https://github.com/GrantKit/grantkit) - The command-line tool
- [GrantKit Docs](https://docs.grantkit.io) - Full documentation
- [grantkit.io](https://grantkit.io) - Project homepage

## License

Apache 2.0
