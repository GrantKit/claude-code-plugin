# Initialize a Grant Project

Scaffold a new grant project from a funder rule pack.

## Usage

```text
/grant-init [funder-pack-id] [path]
```

## Prompt

You are scaffolding a new GrantKit project with `grantkit init`.

1. **Pick a funder pack, or go generic.** Three packs ship today:

   - `nsf-pappg` — National Science Foundation (PAPPG 24-1). Five sections
     (Project Summary, Project Description, Broader Impacts, References
     Cited, Data Management Plan); US spelling; full NSF content-rule
     engine (`content_engine: nsf_pappg`).
   - `nuffield-rda` — Nuffield Foundation Research, Development and
     Analysis Fund. UK spelling; plain-text portal (`accepts_markdown:
     false`) — no Markdown survives in the submitted boxes.
   - `pbif` — Public Benefit Innovation Fund. Six-section project
     narrative (impact, catalytic rationale, technical feasibility,
     practical feasibility, responsible deployment, scaling) capped at 8
     pages combined; no published per-section word limits.

   If the user's funder isn't one of these, run `grantkit init` without
   `--funder` for a generic two-section skeleton (`summary` +
   `narrative`) and say plainly that no funder-specific limits or rules
   will be enforced until a pack exists for them. Never invent limits —
   point at `docs/packs.md` in the GrantKit repo if they want to
   contribute a pack instead.

2. **Scaffold it.**

   ```bash
   grantkit init --funder <pack-id> <path>
   ```

   Default `<path>` is `.`. Only pass `--force` if the user explicitly
   wants to overwrite an existing `grant.yaml`/`budget.yaml` — confirm
   first, since it overwrites destructively. This writes `grant.yaml`,
   `responses/<section-id>.md` stubs, an empty `budget.yaml`, and an empty
   `references.bib`.

3. **Fill in grant metadata.** Open the new `grant.yaml` and set `title`
   and `deadline` at minimum. If a section should hold typed-in portal
   fields (PI details, organisation details, and similar) rather than
   pasted prose, set `format: fields` on it instead of the default
   `format: prose` — see the `grantkit-workflow` skill for the
   Field/Value table convention.

4. **Confirm the scaffold is valid.**

   ```bash
   grantkit check <path>
   ```

   A fresh scaffold should report only `placeholder_text` and
   `required_section_empty` findings — everything else should be clean.
   If `check` errors on anything beyond that, something is wrong with the
   scaffold and it's worth investigating before writing content.

5. **Hand off to writing.** Point at the `grantkit-writing` skill and the
   new `responses/*.md` stubs to start drafting, and mention
   `/grant-status` for tracking completion as sections fill in.

## Example

User: `/grant-init nuffield-rda`

Assistant runs `grantkit init --funder nuffield-rda`, confirms the
scaffold with `grantkit check`, and summarizes the sections now ready for
drafting — flagging which ones are `format: fields`.
