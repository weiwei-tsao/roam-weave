# travel-planner-doc-reference-resolution Implementation

## Current branch

```text
Repo: roam-weave
Branch: main
```

## Change scope

Disambiguate `docs/`/`schemas/` path anchoring in `SKILL.md`, and add a
matching `quality-check.md` item so a failed reference isn't silently
skipped.

## Files to change

| Repo | File | Intended change |
|---|---|---|
| roam-weave | `skills/travel-planner/SKILL.md` | Add repo-root-relative anchor note after the existing `docs/itinerary-data-model.md` read instruction |
| roam-weave | `skills/travel-planner/references/quality-check.md` | Add checklist item: confirm cited docs were actually read; say so if not found |

## Actual changes made

- `SKILL.md`: +6 lines, one anchor-note paragraph.
- `quality-check.md`: +5 lines, one new checklist item (placed first,
  since it gates whether the rest of the checklist's citations were even
  read).

## Diff summary

- +11 lines, 0 removed, 2 files.

## Constraints followed

- [x] Minimal diff
- [x] No unrelated formatting
- [x] No broad refactor
- [x] Ownership confirmed
- [x] Did NOT restructure the skill folder (out of scope, already deferred
      by weiwei on 2026-08-07)

## Risks

- Low — documentation only, additive.

## Rollback notes

Revert the two additions independently; neither depends on the other.
