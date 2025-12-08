# Sync Grants

Pull latest changes from cloud and/or push local changes.

## Usage

```
/grant-sync [pull|push|both]
```

## Prompt

Sync grants with the GrantKit cloud:

1. **Determine sync direction**
   - `pull` - Download latest from cloud
   - `push` - Upload local changes
   - `both` or no argument - Pull then push (safest)

2. **Execute sync**

   For pull:
   ```bash
   grantkit sync pull
   ```

   For push:
   ```bash
   grantkit sync push
   ```

   For both:
   ```bash
   grantkit sync pull && grantkit sync push
   ```

3. **Report results**
   - Number of grants/responses synced
   - Any conflicts or errors
   - Suggest next steps if issues

4. **If conflicts detected**
   - Explain what conflicted
   - Show both versions if helpful
   - Ask user how to resolve

## Notes

- Always pull before starting a work session
- Push frequently to avoid conflicts when collaborating
- Use `grantkit sync watch` for real-time sync during active editing
