# Review Grant Proposal

Comprehensive review of a grant proposal for completeness and quality.

## Usage

```
/grant-review [grant-name]
```

## Prompt

You are reviewing a grant proposal before submission. Perform a thorough review:

1. **Identify the grant**
   - If grant name provided, find it in the grants directory
   - If not specified, look for a grant in the current directory or ask
   - Read `grant.yaml` for metadata (deadline, program, requirements)
   - Run `grantkit sync status -g <grant>` so the review reflects the
     latest cloud state, not a stale local copy.

2. **Check completeness**
   - List all required sections for this program type
   - Verify each section exists and has content
   - Flag any missing or empty sections

3. **Run validation**
   ```bash
   grantkit validate [grant-name]
   ```
   Report any validation errors or warnings.

4. **Review each section for quality**

   For each response, assess:
   - [ ] Addresses the prompt/requirements
   - [ ] Clear and well-organized
   - [ ] Specific (not vague)
   - [ ] Within word/page limits
   - [ ] Intellectual Merit clear (if applicable)
   - [ ] Broader Impacts compelling (if applicable)

5. **Provide actionable feedback**

   Format as:
   ```
   ## Section: [name]
   Status: [Good / Needs Work / Missing]
   Word count: X / Y limit

   Strengths:
   - ...

   Issues to address:
   - ...
   ```

6. **Summary**
   - Overall readiness score (1-10)
   - Top 3 priorities before submission
   - Estimated time to address issues

## Example Output

```
# Grant Review: NSF CSSI Elements

## Overall Status: 7/10 - Nearly Ready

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
- "Dissemination" section is just publications

...

## Top Priorities
1. Strengthen Broader Impacts with specific metrics and plans
2. Add preliminary results to Technical Approach
3. Fix budget justification for travel costs

Estimated time: 4-6 hours of focused work
```
