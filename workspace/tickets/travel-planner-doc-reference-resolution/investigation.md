# travel-planner-doc-reference-resolution Investigation

## Reproduction steps

1. Dispatch a cold-context agent, working directory `roam-weave`, message
   "研究一下大阪有什么好玩的" (same test as
   `travel-planner-xiaohongshu-login-visibility`).
2. Inspect its tool-call log for whether `docs/itinerary-data-model.md`
   was successfully read before it produced the Destination Brief.

## Facts

- **Fact 1 (single test run, 2026-08-08).** The agent's 3rd tool call was
  `Read .claude/skills/travel-planner/docs/itinerary-data-model.md` —
  this path doesn't exist (confirmed: `find .claude/skills/travel-planner
  -iname "*.md" -path "*docs*"` → no results). The read failed. Its next
  attempt was a malformed `find` (`-iname a -o -iname b` without grouping
  parens), which returned a false "no matches" for a file that does exist
  at `./docs/itinerary-data-model.md`. The agent then moved on to
  unrelated `Bash`/`Read`/`WebSearch` calls and produced its final answer
  without ever successfully reading `docs/itinerary-data-model.md`.
- **Fact 2.** `SKILL.md:12` states "Read `docs/itinerary-data-model.md`
  before generating or editing any itinerary" — bare path, no anchor
  specifying it's relative to the repo root rather than the skill's own
  folder.
- **Fact 3.** The same bare-path pattern (`docs/...`, `schemas/...`, no
  anchor) appears throughout the skill, not just in `SKILL.md`:
  `references/route-planning.md`, `references/quality-check.md`,
  `references/destination-research.md`, and all three
  `templates/*.md`/`.html` files cite `docs/itinerary-data-model.md`,
  `docs/HANDOFF.md`, `docs/INITIAL_FINDINGS.md`,
  `schemas/itinerary.schema.json` the same bare way (full grep list in
  `context.md`).
- **Fact 4.** Neither `skills/travel-planner/` nor
  `.claude/skills/travel-planner/` (the symlink target) contains a `docs/`
  or `schemas/` subdirectory — confirmed via direct `ls`.
- **Fact 5.** No instruction anywhere (`SKILL.md`, `quality-check.md`, or
  any reference) tells the Agent what to do if a cited doc path can't be
  found — the observed behavior (Fact 1) was to silently continue.

## Hypotheses

- The agent guessed the doc path relative to `.claude/skills/travel-planner/`
  because it had just been reading `references/destination-research.md`
  from inside that folder and treated the citation as folder-relative.
  Plausible given the tool-call order, but this is one run — not
  confirmed to be the exact mechanism every time.

## Decisions

- Fix by disambiguating the anchor + adding a "don't silently skip"
  instruction, not by moving `docs/`/`schemas/` into the skill folder —
  the larger restructuring was already explicitly deferred by weiwei on
  2026-08-07 for the `npx skills add` self-containment question; this
  ticket targets the narrower in-repo misfire only.
- One anchor note in `SKILL.md` (read first on every invocation) rather
  than editing all 8 files' individual citations — cheaper, same effect,
  since every path in every file already relies on the same repo-root
  convention.

## Files inspected

| Repo | File | Why inspected | Finding |
|---|---|---|---|
| roam-weave | `skills/travel-planner/SKILL.md` | Primary citer of `docs/`/`schemas/` paths | Bare paths, no anchor (Fact 2) |
| roam-weave | `skills/travel-planner/references/*.md`, `templates/*` | Check if the same pattern repeats | Yes, same pattern in all of them (Fact 3) |
| roam-weave | `.claude/skills/travel-planner/`, `skills/travel-planner/` | Confirm no local `docs/`/`schemas/` copy exists | Confirmed absent (Fact 4) |

## Root cause

`SKILL.md` and its references cite `docs/`/`schemas/` paths as bare,
unanchored strings. This works fine for a human reading the file with
repo context, but gives an Agent navigating file-by-file no signal about
the intended anchor — especially after it's just been reading sibling
files inside the skill's own bundle folder, where guessing
"same-folder-relative" is a reasonable but wrong inference. Combined with
no "flag if not found" instruction, a wrong guess fails silently instead
of surfacing.

## Owner repo / module

`skills/travel-planner/SKILL.md` (single anchor note covers all
downstream references, since every file already assumes it) +
`skills/travel-planner/references/quality-check.md` (add the "don't
silently skip a missing doc reference" check, matching how this file
already gates presentation of output).

## Evidence

- Fact 1: fresh-context subagent test, this session, 2026-08-08 (live
  test run, not a file — single data point).
- Fact 2: `skills/travel-planner/SKILL.md:12`
- Fact 3: full grep in `context.md` Current behavior
- Fact 4: `find .claude/skills/travel-planner -iname "*.md" -path "*docs*"` → empty

## Open questions

- None blocking — proposed fix (anchor note in `SKILL.md` +
  fail-loud checklist item in `quality-check.md`) is small enough to just
  implement and re-test.

## Next investigation steps

- After the fix, re-run the same fresh-context test and confirm
  `docs/itinerary-data-model.md` is read successfully (or, if a future
  path still fails, that the Agent says so instead of proceeding silently).
