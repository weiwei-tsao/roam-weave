# travel-planner-xiaohongshu-login-visibility Implementation

## Current branch

```text
Repo: roam-weave
Branch: main
```

## Change scope

Add a "found but not logged in" case to
`skills/travel-planner/references/destination-research.md`'s Xiaohongshu
section, instructing the Agent to surface it inside the Destination
Brief's own output (e.g. `general_notes`), not just chat prose.

## Files to change

| Repo | File | Intended change |
|---|---|---|
| roam-weave | `skills/travel-planner/references/destination-research.md` | Add "Found but not logged in" paragraph after "What it is not for" |

## Actual changes made

- Added a new paragraph (6 lines) covering the login-gated case.

## Diff summary

- +7 lines, 0 removed, 1 file.

## Constraints followed

- [x] Minimal diff
- [x] No unrelated formatting
- [x] No broad refactor
- [x] Ownership confirmed
- [x] No login-handling logic added (out of scope, per `context.md`)

## Risks

- Low — documentation only.

## Rollback notes

Revert the single paragraph addition in `destination-research.md`.
