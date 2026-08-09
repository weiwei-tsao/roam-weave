# Handoff - travel-planner-doc-reference-resolution

## Current status

Done, all 3 phases complete, fix verified with a second fresh-context
test. Bundled with `travel-planner-xiaohongshu-login-visibility` into one
PR per user's choice.

## Completed

- Root cause: `SKILL.md` and every `references/*.md`/`templates/*` file
  cite `docs/`/`schemas/` paths as bare strings with no anchor. An Agent
  navigating from inside `skills/travel-planner/` guessed
  folder-relative, failed to find `docs/itinerary-data-model.md`, ran a
  malformed `find` that returned a false negative, and silently
  proceeded without ever reading it — despite `SKILL.md` explicitly
  requiring that read.
- Fix: one anchor note in `SKILL.md` stating `docs/`/`schemas/`/`tests/`
  paths are repo-root-relative, plus one `quality-check.md` checklist
  item requiring the Agent to say so if a cited doc can't be found.
- Verified: re-ran the same fresh-context prompt. Post-fix,
  `docs/itinerary-data-model.md` resolved and read successfully on the
  first attempt (previously it never succeeded in the whole session).
  The "say so if not found" fallback branch was not exercised this run
  (read succeeded) — still unverified against an actual failure.

## Current branch / repo state

```text
Repo: roam-weave
Branch: fix/travel-planner-xiaohongshu-and-doc-paths (shared with
  travel-planner-xiaohongshu-login-visibility)
```

## Important files

| Repo | File | Why it matters |
|---|---|---|
| roam-weave | `skills/travel-planner/SKILL.md` | New anchor note, lines ~15-20 |
| roam-weave | `skills/travel-planner/references/quality-check.md` | New checklist item (now first in the list) |

## Key findings (code facts — anchor each: path :: symbol)

- `skills/travel-planner/SKILL.md` — new paragraph after the
  `docs/itinerary-data-model.md` read instruction, stating repo-root
  relativity.
- `skills/travel-planner/references/quality-check.md` — new first
  checklist item requiring cited docs to have actually been read.

## Key decisions

- Did not restructure the skill folder to be self-contained (moving
  `docs/`/`schemas/` inside `skills/travel-planner/`) — that's a larger,
  separate decision weiwei already deferred on 2026-08-07 (see
  `.claude` memory `project_travel-planner-sharing.md`). This ticket is
  the smaller, targeted in-repo fix only.

## Dead-ends (append-only — do not retry these)

- 

## Next steps

- The "say so if a doc reference can't be found" fallback is documented
  but not yet exercised by a real failure in testing — if this class of
  bug resurfaces, that's the part to check first.
- If the larger self-containment restructuring is ever revisited (for
  `npx skills add` sharing), this ticket's anchor note becomes partly
  redundant — check before duplicating effort.

## Blockers

- None.

## Do not do

- Do not restructure `skills/travel-planner/` to embed `docs/`/`schemas/`
  in this ticket — that decision was explicitly deferred separately.
- Do not refactor unrelated code.

## Prompt for next AI session

```text
This ticket is done. If revisiting, read context.md and investigation.md
first, then verify skills/travel-planner/SKILL.md still has the
repo-root-relative anchor note and quality-check.md still has the
matching checklist item before assuming they're still in place.
```
