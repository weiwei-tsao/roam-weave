# travel-planner-doc-reference-resolution PR Notes

## PR title

```text
docs: anchor travel-planner's docs/schemas paths to repo root
```

## PR description

```md
## Summary
- A fresh-session test found an Agent invoking `travel-planner` never
  successfully read `docs/itinerary-data-model.md` — it tried
  `.claude/skills/travel-planner/docs/itinerary-data-model.md` (folder-
  relative, doesn't exist), a follow-up `find` was malformed and returned
  a false negative, and it silently proceeded to generate output without
  ever reading the file `SKILL.md` says to read first.
- Added one anchor note to `SKILL.md` stating that `docs/`, `schemas/`,
  and `tests/` paths throughout this skill and its references are
  repository-root-relative, not relative to the skill's own folder — plus
  a `quality-check.md` item requiring the Agent to say so if a cited doc
  can't be found, instead of proceeding silently.
- Deliberately did not restructure the skill to be fully self-contained
  (moving `docs/`/`schemas/` inside `skills/travel-planner/`) — that's a
  separate, larger decision already deferred by the repo owner.

## Test
- Re-ran the same fresh-context prompt that surfaced the bug:
  `docs/itinerary-data-model.md` now resolves and reads successfully on
  the first attempt. The "say so if not found" fallback wasn't exercised
  in this run (the read succeeded) — still unverified for the actual
  failure path.

## Notes
- The same bare-path pattern exists in every `references/*.md` and
  `templates/*` file (see ticket `investigation.md` for the full list);
  the fix is a single anchor note in `SKILL.md` rather than editing all
  of them individually, since they all already assume the same anchor.
```

## Commit message

```text
docs: anchor travel-planner's docs/schemas paths to repo root
```

## Reviewer notes

- Companion ticket `travel-planner-xiaohongshu-login-visibility` was
  found in the same investigation session but is a separate root
  cause/fix.
- The "fallback when a doc truly can't be found" behavior is documented
  but not yet tested against an actual failure — worth another live test
  if this class of bug resurfaces.
