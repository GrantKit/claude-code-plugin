# Improve Grant Response

Improve a grant proposal section, driven by `grantkit check` findings.

## Usage

```text
/grant-improve [section-id]
```

## Prompt

You are helping improve a grant proposal response. GrantKit's `check` is
the source of truth for what's wrong — read its findings before guessing.

1. **Run the linter.**

   ```bash
   grantkit check --json <path>
   ```

   Read `items[]` (`level`, `rule`, `section`, `message`). If a section
   was named, filter to items whose `section` matches it; otherwise work
   through sections in order of severity — errors first, then
   `over_limit`/`empty` sections from `grantkit status`, then warnings.

2. **Find the response file.** Look up the section's `file` in
   `grant.yaml` (default `responses/<id>.md`). Read it along with its
   `word_limit` / `char_limit` / `page_limit` and `format` (`prose` — the
   default — or `fields`).

3. **Address every finding for this section:**

   - `word_limit_exceeded` / `char_limit_exceeded` — cut to comfortably
     under the limit (target ~95%, not exactly 100%, to leave buffer for
     later edits).
   - `placeholder_text` — resolve every `TODO`/`TBD`/`FIXME`/`XXX`/`lorem
     ipsum` and every bracketed directive (`[MAX: phone number]`,
     `[NEED INPUT]`, `[AK: confirm]`, and similar). If a directive is
     asking the human for a fact you don't have — a phone number, a
     figure, a decision — leave it in place rather than inventing an
     answer, and call it out in your summary.
   - `markdown_in_plain_text` — only applies when `accepts_markdown:
     false` in `grant.yaml`. Warnings (headers, emphasis, links, inline
     code, lists) are fine to leave as-is — `grantkit build` strips them
     cleanly for the plain-text copy blocks, so paste from the build
     output rather than editing the source for these. Errors (tables,
     HTML comments) don't survive that conversion — restructure them as
     plain prose, or move a field table into a `format: fields` section.
   - `unresolved_citation` — add the entry to `references.bib`, or fix
     the `[@key]` typo.
   - `budget_inconsistency` / `budget_over_total_cap` /
     `budget_over_annual_cap` / `budget_schema_mismatch` — fix
     `budget.yaml`, not the response file.
   - `nsf_*` findings (NSF PAPPG content engine) — see the
     `grantkit-writing` skill for what each rule expects.
   - `spelling_locale` — convert to the funder's locale (`en-US` /
     `en-GB`, from `grant.yaml` or the pack).
   - Beyond what the linter flags: strengthen vague claims with
     specifics and metrics, tighten passive voice, and make sure
     Intellectual Merit / Broader Impacts (or the funder's equivalent)
     are explicit where the pack calls for them.
   - `format: fields` sections aren't prose — improve them by filling in
     accurate field values, not by rewriting them as narrative.

4. **Re-run the linter on this section until clean.**

   ```bash
   grantkit check --json <path>
   ```

   Repeat steps 3–4 until no `items` remain for this section, other than
   ones that genuinely need the human per step 3.

5. **Report results:**

   - New word/char count vs. limit.
   - What changed and why — one line per finding resolved.
   - Any placeholder directives still open, and what they're waiting on.
   - Remind the user to run `/grant-status` or `grantkit build --share`
     when ready to see the whole proposal.

## Example

User: `/grant-improve broader_impacts`

Assistant runs `grantkit check --json`, filters to the `broader_impacts`
section, reads `responses/broader_impacts.md`, resolves each finding,
re-checks until clean, and reports the new word count and what changed.
