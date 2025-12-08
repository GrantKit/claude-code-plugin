# Grant Status

Quick status check on grants - deadlines, completion, validation.

## Usage

```
/grant-status [grant-name]
```

## Prompt

Show the status of grants:

1. **Get status from CLI**
   ```bash
   grantkit status
   ```

2. **If a specific grant was requested**, also show:
   - Deadline and days remaining
   - Completion percentage per section
   - Any validation errors
   - Recent changes (if in git)

3. **Format output clearly**

   ```
   # Grant Status

   ## NSF CSSI Elements
   Deadline: Jan 15, 2025 (38 days)
   Status: In Progress (72% complete)
   Validation: 2 warnings

   Sections:
   - [x] Project Summary (298/300 words)
   - [x] Technical Approach (4,821/5,000 words)
   - [ ] Broader Impacts (1,200/2,500 words) ⚠️
   - [x] Budget Justification
   - [ ] Data Management Plan (empty)

   ## Arnold Foundation - Labor
   Deadline: Feb 28, 2025 (82 days)
   Status: Draft (34% complete)
   ...
   ```

4. **Highlight urgent items**
   - Grants due within 14 days
   - Sections with validation errors
   - Empty required sections
