# Grant Status

Quick status check on a grant — completion, word counts, deadline, and
lint health.

## Usage

```text
/grant-status [path]
```

## Prompt

Show the status of a grant project:

1. **Get completion and word counts.**

   ```bash
   grantkit status --json <path>
   ```

   `--json` both prints and writes `status.json` — the stable, versioned
   status contract (see the `grantkit-workflow` skill). Read:

   - `grant.title` / `grant.funder` / `grant.program` / `grant.deadline`
   - `completion.percent`, `completion.sections_complete` /
     `sections_total`, `completion.words_total`
   - `sections[]` — each has `id`, `title`, `words`, `word_limit`,
     `status` (`complete` / `partial` / `empty` / `over_limit`), `issues`

   If you only need the human-readable table, `grantkit status <path>`
   (no `--json`) is enough and skips writing the file.

2. **Get lint health.**

   ```bash
   grantkit check --json <path>
   ```

   Read `errors`, `warnings`, and `items[]` (`level`, `rule`, `section`,
   `message`). This is the same data that ends up in `status.json`'s
   `checks` block after a `build`, but `check --json` alone doesn't
   require compiling a document first.

3. **Compute the deadline countdown** from `grant.deadline` (`YYYY-MM-DD`)
   against today's date, if you need something beyond what the
   human-readable `grantkit status` table already prints.

4. **Format output clearly**, for example:

   ```text
   # NSF CSSI Elements
   Deadline: 2026-01-15 (in 38 days)
   Status: 72% complete (13/18 sections) — 2 warnings, 0 errors

   Sections:
   - [x] Project Summary (298/300 words)
   - [x] Technical Approach (4,821/5,000 words)
   - [ ] Broader Impacts (1,200/2,500 words) — partial
   - [x] Budget Justification
   - [ ] Data Management Plan — empty
   ```

5. **Highlight urgent items:**

   - Deadline within 14 days
   - Any `check` errors — these block a clean `build`/submission
   - Sections with `status: empty` that are `required` in `grant.yaml`
   - Sections with `status: over_limit`

## Notes

- `status` never fails on lint problems — it only reports them. Use
  `check`'s exit code (`0`/`1`/`2`) for a pass/fail gate, and hand
  specific findings to `/grant-improve`.
- If there's no `grant.yaml` at the given path, `grantkit status` exits
  `2` pointing at `grantkit init` — offer to run `/grant-init` instead.
