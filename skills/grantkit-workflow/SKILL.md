# GrantKit Workflow Skill

Use this skill when working with grant proposals using the GrantKit CLI —
a stateless, local-first linter and compiler for grant proposals. GrantKit
reads files and writes files; it makes no cloud calls and no AI calls of
its own (the only network calls are opt-in: `check --urls`, and BLS/GSA
lookups when those API keys are set).

## Prerequisites

```bash
pip install grantkit               # core engine
pip install "grantkit[pdf]"        # + PDF output (WeasyPrint)
pip install "grantkit[docx]"       # + DOCX output (python-docx)
pip install "grantkit[mcp]"        # + MCP server for agents
pip install "grantkit[all]"        # everything
```

No login, no account, nothing to sync — a grant project is just a
directory containing a `grant.yaml`.

## The five verbs

GrantKit has exactly five commands. Each takes an optional path to the
grant directory as its last argument (default `.`).

| Verb | What it does |
|------|--------------|
| `grantkit init [--funder PACK] [--force]` | Scaffold `grant.yaml`, `responses/`, `budget.yaml`, `references.bib`. |
| `grantkit check [--json] [--strict] [--urls]` | Lint the proposal. Non-zero exit on errors (warnings too, with `--strict`). |
| `grantkit build [--format md\|html\|pdf\|docx] [--share] [--output PATH]` | Compile responses into one document; always writes `status.json`. |
| `grantkit review [--pack] [--output FILE]` | Emit a structured review packet for an AI agent to critique (no AI calls). |
| `grantkit status [--json]` | Completion %, per-section word counts, deadline countdown. |

Exit codes: `0` success · `1` `check` found errors (or warnings under
`--strict`) · `2` usage error (no `grant.yaml`, unknown `--funder`, or a
missing optional dependency for a `--format`).

## Project layout

```text
my-grant/
├── grant.yaml            # funder, program, deadline, section table
├── responses/            # one Markdown file per section
│   ├── project_summary.md
│   └── broader_impacts.md
├── budget.yaml            # budget line items
└── references.bib         # BibTeX, resolved against [@key] citations
```

`grant.yaml`:

```yaml
title: "Open-Source Policy Analysis Infrastructure"
funder: National Science Foundation
program: "CSSI: Elements"
pack: nsf-pappg             # funder rule pack id — drives limits + checks
deadline: "2026-02-15"
accepts_markdown: true      # false = plain-text portal (see below)
locale: en-US                # en-US | en-GB, for spelling checks
references: references.bib
budget: budget.yaml

sections:
  - id: project_summary
    title: Project Summary
    file: responses/project_summary.md
    word_limit: 300
    required: true
  - id: principal_investigator_details
    title: Principal Investigator details
    file: responses/principal_investigator_details.md
    format: fields           # portal form fields, not pasted prose — see below
    required: true
```

Response files are Markdown with optional YAML frontmatter (ignored by
both the linter and the word count):

```markdown
---
title: Broader Impacts
status: draft
---

Your content here...
```

## `format: prose` vs `format: fields`

Most sections are `format: prose` (the default) — free text pasted into
one portal box, or assembled into the compiled document. Some funder
portals instead present a section as individual typed-in fields (PI name,
email, organisation address, and similar). Mark those sections
`format: fields` and write them as a Field/Value Markdown table:

```markdown
| Field | Value |
|---|---|
| Name | Ada Lovelace |
| Email | ada@example.org |
| Phone | [MAX: phone number] |
```

`format: fields` sections are exempt from plain-text-portal linting (a
table would otherwise trip `markdown_in_plain_text`) and `grantkit build`
renders them verbatim as an on-screen reference — labelled "(form fields —
enter individually)" — instead of a word-counted paste block, since you
type them into the portal one field at a time rather than pasting a block.

## What `check` catches

| Rule (examples) | Level | Notes |
|---|---|---|
| `required_section_missing`, `required_section_empty` | error | |
| `word_limit_exceeded`, `char_limit_exceeded` | error | From `grant.yaml`. |
| `page_limit_estimate_exceeded` | warning | Rough estimate — confirm in the built PDF. |
| `placeholder_text` | warning | `TODO`/`TBD`/`FIXME`/`XXX`/`lorem ipsum`, the scaffold's `[TO BE COMPLETED]`, and bracketed directives: `[MAX: phone number]`, `[AK: confirm]`, `[NEED INPUT]`. Markdown links and `[@citekey]` citations are not flagged. |
| `markdown_in_plain_text` | warning **or** error | Only when `accepts_markdown: false`. Headers/emphasis/links/inline code/lists are **warnings** — `build` strips them cleanly, so paste from the build output, not the source file. Tables and HTML comments are **errors** — they don't survive that conversion; restructure them, or move a table into a `format: fields` section. Doesn't apply to `format: fields` sections at all. |
| `unresolved_citation` | error | `[@key]` not in `references.bib`. |
| `missing_references_bib`, `citation_syntax` | warning | |
| `budget_inconsistency` | warning | Stated fringe/indirect doesn't match `rate × base`. |
| `budget_over_total_cap`, `budget_over_annual_cap` | error | From the pack's `budget_rules`. |
| `budget_schema_mismatch` | warning | `budget.yaml` doesn't match GrantKit's schema — arithmetic/cap checks skipped rather than crashing. |
| `salary_above_market`, `salary_market_check` | error/warning | Only when `BLS_API_KEY` is set. |
| `nsf_compliance`, `nsf_missing_intellectual_merit`, … | error/warning | NSF PAPPG content engine — packs with `content_engine: nsf_pappg` only. |
| `spelling_locale` | warning | US spelling in an `en-GB` grant, or vice versa. |
| `dead_url` | warning | `--urls` only — the only check that touches the network by default. |

`check --json` emits `{"errors": N, "warnings": N, "items": [...]}` — the
same shape as `status.json`'s `checks` block.

## Placeholder conventions

Leave a marker rather than inventing a fact you don't have. GrantKit's
placeholder detector catches all of these:

- `TODO`, `TBD`, `FIXME`, `XXX`, `lorem ipsum`
- `[TO BE COMPLETED]` — what `grantkit init` stubs use
- Bracketed directives naming who or what is needed: `[MAX: phone
  number]`, `[AK: confirm wording]`, `[NEED INPUT]`

When drafting or improving a section and you hit a fact only the human
knows — a budget figure, a decision, a bio detail — leave one of these in
place instead of guessing. `check` surfaces it as a `placeholder_text`
warning so it can't slip through to submission unnoticed.

## Building

```bash
grantkit build --format pdf --share
```

- `--format`: `md` (default), `html`, `pdf` (needs `grantkit[pdf]`),
  `docx` (needs `grantkit[docx]`). A missing optional dependency exits
  `2` with a clear message, not a stack trace.
- Plain-text portals (`accepts_markdown: false`) get labelled **copy
  blocks** instead of one flowing document — paste each block into its
  portal box. `format: fields` sections render verbatim in the same
  output, labelled for manual entry instead of paste.
- `--share` also writes a self-contained `assembled.html` review page
  (per-section cards, word counts, status badges, check findings) — safe
  to open locally or publish as a CI artifact.
- Every `build` refreshes `status.json`.

## Tracking status

```bash
grantkit status              # human table + deadline countdown
grantkit status --json       # also writes status.json
```

## `status.json`

Written by `grantkit status --json` and every `grantkit build`. The
stable, versioned contract other tools (dashboards, CRMs, agents) read:

```json
{
  "grantkit_version": "0.2.1",
  "generated_at": "2026-07-07T12:00:00+00:00",
  "grant": {
    "title": "PolicyEngine UK",
    "funder": "Nuffield Foundation",
    "program": "Research, Development and Analysis Fund",
    "deadline": "2026-01-14"
  },
  "completion": {
    "sections_total": 14,
    "sections_complete": 9,
    "words_total": 6421,
    "percent": 64.3
  },
  "sections": [
    {
      "id": "project_summary",
      "title": "Project Summary",
      "words": 240,
      "word_limit": 250,
      "status": "complete",
      "issues": []
    }
  ],
  "checks": { "errors": 0, "warnings": 2, "items": [] }
}
```

`sections[].status` is one of `complete` / `partial` / `empty` /
`over_limit`. New keys may appear in minor releases — ignore ones you
don't recognize. Full contract: `docs/artifacts.md` in the grantkit repo.

## Funder rule packs

A rule pack (`grantkit/data/funders/*.yaml`) encodes one funder's
sections, limits, formatting rules, budget caps, portal quirks, locale,
and review rubric. Three ship today:

| Pack id | Funder | Notes |
|---|---|---|
| `nsf-pappg` | National Science Foundation | PAPPG 24-1; full content engine + 5-criterion merit-review rubric. |
| `nuffield-rda` | Nuffield Foundation | RDA full application; `en-GB`; plain-text portal. |
| `pbif` | Public Benefit Innovation Fund | Six-section narrative, 8 pages combined; 5-criterion reviewer rubric; no published per-section limits. |

`grantkit init --funder <id>` scaffolds from one. Never invent a limit a
pack doesn't publish — a missing limit means unknown, not unlimited.

## Reviewing

```bash
grantkit review --pack | claude -p "Review this proposal against the rubric."
```

Emits a JSON packet — funder rubric, assembled section content, and
current check results. GrantKit makes no AI calls; the agent on the
receiving end does the actual review. See `/grant-review`.

## MCP server

```bash
pip install "grantkit[mcp]"
grantkit-mcp          # stdio transport
```

Registration:

```json
{ "mcpServers": { "grantkit": { "command": "grantkit-mcp" } } }
```

Tools: `grant_check(path)`, `grant_status(path)`, `grant_build(path,
format)` — each returns the same JSON the CLI emits.

## CI for grants

```yaml
# .github/workflows/grant.yml
name: Grant
on: [push, pull_request]
jobs:
  grantkit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: GrantKit/grantkit@v0.2.1
        with:
          path: .          # directory containing grant.yaml
          strict: "false"  # "true" also fails the job on warnings
```

Errors always fail the job; `assembled.html`, `status.json`, and
`check.json` upload as artifacts on every run regardless of outcome.

## Version control with Git (optional but recommended)

A grant project is a plain directory — track it with Git like any other
codebase, with full history, branches, and PRs for review.

```bash
git init
git add . && git commit -m "Initial grant scaffold"

# ... draft with Claude Code, an editor, whatever ...

git add . && git commit -m "Draft broader impacts"
grantkit check                # confirm it's still clean
grantkit build --share        # generate a review page before circulating
```

Local files are the only source of truth — there's no cloud copy to drift
out of sync with, so ordinary Git workflows (feature branches for drafts,
PRs for collaborator review) apply without any GrantKit-specific conflict
handling.

## Tips

- Run `grantkit check` after every edit, not just before submission.
- `grantkit status` for a quick read on what's left.
- `grantkit build --share` early and often — the review page catches
  layout and formatting issues text alone won't show.
- Check `grant.yaml` for the deadline and required sections before
  diving into a specific one.
