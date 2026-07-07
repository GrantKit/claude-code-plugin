# GrantKit Writing Skill

Use this skill when writing or improving grant proposal content. Contains NSF-specific guidance, best practices, and common pitfalls.

## NSF Proposal Structure

### Required Sections (most programs)

1. **Project Summary** (1 page max)
   - Overview paragraph
   - Intellectual Merit paragraph
   - Broader Impacts paragraph
   - Keywords

2. **Project Description** (15 pages typical, varies by program)
   - Introduction and motivation
   - Background and related work
   - Technical approach / Research plan
   - Broader Impacts
   - Timeline and milestones
   - Results from prior NSF support (if applicable)

3. **References Cited** (no page limit)

4. **Budget and Budget Justification**

5. **Biographical Sketches** (3 pages per person)

6. **Data Management Plan** (2 pages)

7. **Facilities and Equipment**

## Writing Best Practices

### Intellectual Merit

Focus on:

- Scientific/technical innovation
- Potential to advance knowledge
- Qualifications of team
- Adequacy of resources

Strong phrases:

- "This research will advance understanding of..."
- "Novel contribution includes..."
- "Builds on preliminary results showing..."

### Broader Impacts

NSF cares deeply about this. Address:

- Societal benefits
- Broadening participation (underrepresented groups)
- Educational integration
- Infrastructure for research/education
- Dissemination and outreach

Weak: "Results will be published in journals."
Strong: "We will develop open-source tools used by 10,000+ researchers and create curriculum modules for undergraduate courses at minority-serving institutions."

### Common Pitfalls

1. **Too technical for reviewers** - Remember reviewers may not be specialists
2. **Vague broader impacts** - Be specific with metrics and plans
3. **Missing preliminary data** - Show you can execute
4. **Ignoring solicitation requirements** - Read the program solicitation carefully
5. **Budget mismatches** - Justify every expense, ensure math adds up

## Word Count Management

When editing to meet word limits:

1. Check current count: `wc -w responses/section.md`
2. Target 95% of limit (leave buffer)
3. Cut redundancy first, then examples, then detail
4. Never sacrifice clarity for brevity

## NSF PAPPG Formatting Rules

Key requirements (full list in PAPPG Chapter II):

- **Margins**: 1 inch all sides
- **Font**: 11pt minimum (Arial, Helvetica, Georgia, Times New Roman)
- **Spacing**: Single-spaced acceptable
- **Page limits**: Strictly enforced, varies by section
- **URLs**: Generally not allowed in project description
- **Supplementary docs**: Only if explicitly allowed by solicitation

## Program-Specific Notes

### CSSI (Cyberinfrastructure for Sustained Scientific Innovation)

- Elements: up to $600K, 3 years
- Framework: $1-5M, 5 years
- Emphasize sustainability and community adoption
- Software should be open source
- Include software management plan

### CAREER

- For pre-tenure faculty
- Requires integrated research + education plan
- 5 years, typically $400-800K
- Strong mentoring plan required

### Standard Research Grants

- Varies widely by directorate
- Check program page for specific requirements

## Response Templates

### Project Summary Template

```markdown
**Overview**: [2-3 sentences on what you'll do and why it matters]

**Intellectual Merit**: [How this advances scientific knowledge]

**Broader Impacts**: [Societal benefits, education, outreach]

**Keywords**: [5-7 relevant terms]
```

### Broader Impacts Template

```markdown
## Broader Impacts

### Societal Benefits
[Direct benefits to society from the research]

### Broadening Participation
[How you'll involve underrepresented groups]

### Education and Training
[Student involvement, curriculum development]

### Dissemination
[How results will be shared - open source, publications, workshops]

### Infrastructure
[Tools, datasets, or resources that benefit the community]
```

## Validation Checks

After writing, always run:

```bash
grantkit check
```

Add `--json` for machine-readable output, or `--strict` to also fail on
warnings. This catches:

- Word/character/page limit violations
- Missing or empty required sections
- Placeholder text left behind — including bracketed directives like
  `[MAX: phone number]` or `[NEED INPUT]` used to flag a fact only the
  human can supply; leave these in rather than guessing at a number or
  decision you don't have
- NSF PAPPG formatting and content rules (prohibited URLs/emails,
  required Intellectual Merit / Broader Impacts statements, and more)
- Budget arithmetic errors and funder budget caps
- Unresolved `[@citekey]` citations against `references.bib`

See the `grantkit-workflow` skill for the full rule list and the
`/grant-improve` command for working through findings section by section.
