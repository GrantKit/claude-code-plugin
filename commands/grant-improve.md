# Improve Grant Response

Improve a specific grant response section.

## Usage

```
/grant-improve [section-name]
```

## Prompt

You are helping improve a grant proposal response. Follow these steps:

1. **Find the response file**
   - If a section name was provided, look for it in the current grant's `responses/` directory
   - If no section specified, ask which section to improve
   - Read the file to understand current content and word limit

2. **Analyze the current content**
   - Check word count vs limit
   - Identify weak areas (vague claims, missing specifics, passive voice)
   - Note what's working well

3. **Make improvements**
   - Strengthen claims with specifics and metrics
   - Improve clarity and flow
   - Ensure Intellectual Merit and Broader Impacts are clearly addressed (if applicable)
   - Stay within word limit (target 95% to leave buffer)

4. **Validate changes**
   ```bash
   grantkit validate
   ```

5. **Show diff summary**
   - Explain what changed and why
   - Report new word count

## Example

User: `/grant-improve broader_impacts`

Assistant reads `responses/broader_impacts.md`, improves the content, validates, and explains changes.
