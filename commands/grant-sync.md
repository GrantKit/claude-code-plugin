# Sync Grants

Pull latest changes from cloud and/or push local changes, with conflict
safety.

## Usage

```
/grant-sync [pull|push|status|diff|both]
```

## Prompt

Sync grants with the GrantKit cloud:

1. **If no argument, or `status`, start here.** Always inspect state
   before acting:

   ```bash
   grantkit sync status
   ```

   This prints a table of modified/added/deleted entities (local vs
   cloud vs last-sync baseline) and exits 2 if there are conflicts.

2. **Pick the right action based on the status output:**

   - All entities "unchanged" → nothing to do.
   - Only local changes → `grantkit sync push`.
   - Only cloud changes → `grantkit sync pull`.
   - Both sides changed (no overlap) → `pull` then re-run `status`;
     usually safe to `push` after.
   - Conflict (same entity changed both sides) → surface to the user
     and show `grantkit sync diff` for the affected files before
     doing anything destructive.

3. **Preview first when unsure:**

   ```bash
   grantkit sync push --dry-run
   grantkit sync pull --dry-run
   ```

   Dry-run prints the plan with no side effects.

4. **If push reports a conflict:**

   - Read the plan it prints.
   - Run `grantkit sync diff` to see exact textual diffs for response
     files.
   - Offer the user a choice: `grantkit sync pull` (adopt cloud) or
     `grantkit sync push --force` (overwrite cloud). Never pick
     `--force` without asking.

5. **Report results** (counts, any warnings about `grant.yaml` being
   updated from `budget.yaml`, or bibliography regen skipped).

## Notes

- Start every work session with `sync status` + `sync pull`.
- Commit `.grantkit/state.json` to git — teammates share the baseline.
- `sync watch` is still available for real-time sync, but prefer
  explicit `push` while a human or agent is actively editing so
  conflicts surface immediately.
- The `amount_requested` in `grant.yaml` is overwritten from
  `budget.yaml` on every push. If you see a warning about that,
  commit the updated `grant.yaml` too.
- `responses/references.md` is regenerated from `[@citekey]` citations
  only when the file doesn't exist yet. Pass
  `--regenerate-bibliography` to force.
