# Handoff - travel-planner-xiaohongshu-login-visibility

## Current status

Done, all 3 phases complete, fix verified with a second fresh-context
test. Bundled with `travel-planner-doc-reference-resolution` into one PR
per user's choice — see that ticket's branch/commit info.

## Completed

- Root cause: `destination-research.md`'s Xiaohongshu section had no
  guidance for "tool found, checked, requires login" — only "available"
  vs. "not available." Agent (correctly, given the gap) mentioned the
  login block only in one line of chat prose, not in the Destination
  Brief itself.
- Fix: added a "Found but not logged in" paragraph instructing the Agent
  to surface this inside the document's own `general_notes`.
- Verified: re-ran the same fresh-context prompt
  ("研究一下大阪有什么好玩的") that surfaced the issue. Post-fix, the
  login gap appears as the first bullet of the rendered Destination
  Brief's "特别说明 (General Notes)" section.

## Current branch / repo state

```text
Repo: roam-weave
Branch: fix/travel-planner-xiaohongshu-and-doc-paths (shared with
  travel-planner-doc-reference-resolution)
```

## Important files

| Repo | File | Why it matters |
|---|---|---|
| roam-weave | `skills/travel-planner/references/destination-research.md` | The fix — new paragraph after "What it is not for" |

## Key findings (code facts — anchor each: path :: symbol)

- `skills/travel-planner/references/destination-research.md` — new
  "Found but not logged in" paragraph, added after the existing "What it
  is not for" paragraph.

## Key decisions

- No login-flow handling (`get_login_qrcode` etc.) added — stays out of
  scope per the original social-media-sourcing design spec.

## Dead-ends (append-only — do not retry these)

- 

## Next steps

None queued — ticket done pending PR merge.

## Blockers

- None.

## Do not do

- Do not add actual Xiaohongshu login/auth handling.
- Do not refactor unrelated code.

## Prompt for next AI session

```text
This ticket is done. If revisiting, read context.md and investigation.md
first, then verify skills/travel-planner/references/destination-research.md
still has the "Found but not logged in" paragraph before assuming it's
still in place.
```
