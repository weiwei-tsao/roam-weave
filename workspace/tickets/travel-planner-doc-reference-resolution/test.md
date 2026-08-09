# travel-planner-doc-reference-resolution Test Plan

No automated runner. Verified with a second fresh-context subagent test
(2026-08-08, same prompt as the original repro).

## Manual verification

| Check | Result (pre-fix / post-fix) |
|---|---|
| `docs/itinerary-data-model.md` read attempt path | pre: `.claude/skills/travel-planner/docs/itinerary-data-model.md` (wrong, fails) → post: repo-root `docs/itinerary-data-model.md` (correct) |
| Read succeeded | pre: ❌ never succeeded all session → post: ✅ succeeded on first attempt |
| New `SKILL.md` anchor note present and quoted correctly by the agent | ✅ |
| New `quality-check.md` checklist item present and quoted correctly by the agent | ✅ |
| "Say so if not found" branch | Not exercised this run — the read succeeded on the first try, so the fallback instruction wasn't triggered. Still un-tested in the failure case. |

## Regression checks

- [x] Existing SKILL.md / quality-check.md content unchanged except the 2 additions
- [x] No unrelated area affected

## Acceptance

| Person | Role | Status | Date | Notes |
|---|---|---|---|---|
| weiwei cao | Owner | Pending | | Self-review only |

## Final test notes for PR

```text
Re-ran the same fresh-context prompt used to find this bug.
docs/itinerary-data-model.md now resolves and reads successfully on the
first attempt (repo-root-relative), where the pre-fix run never
successfully read it at all. The "say so if not found" fallback wasn't
exercised in this run since the read succeeded — still unverified for
the actual failure path.
```
