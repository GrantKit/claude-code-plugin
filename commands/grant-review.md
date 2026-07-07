# Review Grant Proposal

Full-proposal review: GrantKit assembles the packet, Claude runs the panel
simulation.

## Usage

```text
/grant-review [path]
```

## Prompt

You are reviewing a grant proposal before submission. GrantKit makes no AI
calls itself — `grantkit review` only assembles a structured packet; you
do the actual panel simulation.

1. **Get the review packet.**

   ```bash
   grantkit review --pack <path>
   ```

   `--pack` embeds the full funder rule pack (not just the rubric), which
   you need for section requirements, limits, and portal quirks — drop it
   only if you already have the pack loaded some other way. Use
   `--output FILE` to write it to disk first if it's large. The packet is
   JSON:

   ```jsonc
   {
     "grant": { "title": "...", "funder": "...", "program": "...", "deadline": "..." },
     "rubric": [
       { "id": "...", "name": "...", "description": "...", "citation": "...", "url": "..." }
     ],
     "sections": [
       { "id": "...", "title": "...", "words": 0, "word_limit": null, "status": "...", "body": "..." }
     ],
     "checks": { "errors": 0, "warnings": 0, "items": [] },
     "pack": { }
   }
   ```

2. **Simulate the review panel.**

   - Treat `rubric` as the actual criteria this proposal will be judged
     against — don't substitute a generic rubric. If `rubric` is empty
     (some packs don't publish a numeric rubric at every stage), fall
     back to general strength/clarity/feasibility criteria and say so
     explicitly.
   - Read every `sections[].body` in full, alongside its `word_limit` and
     `status`.
   - Fold in `checks.items` — an unresolved `error` is a concrete defect
     a real reviewer would also notice (a blown limit, an unresolved
     citation, leftover placeholder text). Cite these directly rather
     than re-deriving them by eye.
   - For each rubric criterion, assess which sections address it and how
     well.

3. **Report per-section verdicts:**

   ```text
   ## Section: [title]
   Status: [Good / Needs Work / Missing]
   Word count: [words] / [word_limit or "no limit"]

   Strengths:
   - ...

   Issues to address:
   - ... (cite the specific check finding if one applies)
   ```

4. **Report per-criterion verdicts**, one per `rubric` entry:

   ```text
   ## Criterion: [rubric name]
   How the proposal addresses it: [assessment]
   Strongest section(s): [...]
   Gap: [...]
   ```

5. **Summarize:**

   - Overall readiness score, 1–10.
   - Top 3 priorities before submission, ranked by impact on the score.
   - Estimated time to address issues.
   - Point unresolved `checks.items` errors at
     `/grant-improve <section-id>`.

## Example Output

```text
# Grant Review: NSF CSSI Elements

## Overall Readiness: 7/10 — Nearly ready

## Sections

### Project Summary
Status: Good
Word count: 298 / 300

Strengths:
- Clear overview of the problem
- Strong intellectual merit statement

Issues:
- Broader impacts paragraph is generic, needs specific metrics

### Broader Impacts
Status: Needs Work
Word count: 1,847 / 2,500

Issues:
- Missing concrete outreach plan
- No mention of undergraduate involvement
- unresolved_citation: [@smith2024] not in references.bib

## Criteria

### Intellectual Merit (PAPPG 24-1 III.A)
Strongest in Project Description's technical approach; Project Summary's
IM paragraph is thin — tighten it to name the specific gap being closed.

### Broader Impacts (PAPPG 24-1 III.A)
Underdeveloped relative to Intellectual Merit — see Broader Impacts
section issues above.

## Top Priorities
1. Fix unresolved_citation in Broader Impacts (blocks a clean check)
2. Strengthen Broader Impacts with specific metrics and plans
3. Add preliminary results to Technical Approach

Estimated time: 4-6 hours of focused work
```
