# Improve Grant Response

Improve a specific grant response section.

## Usage

```
/grant-improve [section-name]
```

## Prompt

You are helping improve a grant proposal response. Follow these steps:

1. **Check sync state first**
   ```bash
   grantkit sync status
   ```
   If the target section is in CONFLICT or someone has modified it on
   cloud since the last pull, run `grantkit sync pull` (or `sync diff`
   to inspect first) before editing. Don't spend effort on content
   that push will reject.

2. **Find the response file**
   - If a section name was provided, look for it in the current
     grant's `responses/` directory
   - If no section specified, ask which section to improve
   - Read the file to understand current content and word limit

3. **Analyze the current content**
   - Check word count vs limit
   - Identify weak areas (vague claims, missing specifics, passive
     voice)
   - Note what's working well

4. **Make improvements**
   - Strengthen claims with specifics and metrics
   - Improve clarity and flow
   - Ensure Intellectual Merit and Broader Impacts are clearly
     addressed (if applicable)
   - Stay within word limit (target 95% to leave buffer)

5. **Validate changes**
   ```bash
   grantkit validate
   ```

6. **Show diff summary**
   - Explain what changed and why
   - Report new word count
   - Remind the user they can push with `grantkit sync push` (and
     `sync push --dry-run` first if unsure).

## Example

User: `/grant-improve broader_impacts`

Assistant reads `responses/broader_impacts.md`, improves the content, validates, and explains changes.
