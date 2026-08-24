# travel-planner-doc-reference-resolution Context

## Goal

An Agent invoking `travel-planner` reliably reads
`docs/itinerary-data-model.md` / `docs/HANDOFF.md` / `schemas/*.json`
when SKILL.md tells it to — it doesn't silently skip them because it
guessed the wrong base path.

## User-visible problem / business need

Found as a side effect while investigating a separate report
(`travel-planner-xiaohongshu-login-visibility`). A fresh-session test
(2026-08-08) showed an Agent operating through
`.claude/skills/travel-planner/` tried to read
`.claude/skills/travel-planner/docs/itinerary-data-model.md` — which
doesn't exist, since `docs/` only exists at the repo root — got a failed
read, ran a malformed `find` that returned a false "not found," and then
silently generated a Destination Brief without ever reading
`docs/itinerary-data-model.md`, despite `SKILL.md` line 12 explicitly
saying "Read `docs/itinerary-data-model.md` before generating or editing
any itinerary."

This is a more consequential instance of the self-containment gap noted
in `travel-planner-planning-correctness/investigation.md` Fact 4-5 (there
raised as a blocker for external `npx skills add` installs) — this ticket
shows it can misfire during ordinary in-repo use too, not only for
external installs.

## Expected behavior

`SKILL.md` and its references state unambiguously that `docs/`,
`schemas/`, and `tests/fixtures/` paths are relative to the repository
root, not to the skill's own bundle directory — so an Agent that's just
been reading files inside `skills/travel-planner/` doesn't guess wrong.
If a referenced doc still can't be found at the stated path, the Agent
should say so rather than proceeding silently.

## Current behavior

- `SKILL.md` references `docs/itinerary-data-model.md`, `docs/HANDOFF.md`,
  `schemas/itinerary.schema.json` as bare paths with no anchor stating
  they're repo-root-relative (verified: `grep -n
  "itinerary-data-model\|docs/HANDOFF" skills/travel-planner/SKILL.md`).
- Confirmed empirically: neither `skills/travel-planner/` nor
  `.claude/skills/travel-planner/` contains a `docs/` subdirectory
  (`find .claude/skills/travel-planner -iname "*.md" -path "*docs*"` →
  no results); the real file is only at `./docs/itinerary-data-model.md`.
- No instruction anywhere tells the Agent what to do if a referenced doc
  isn't found at the path it tried — current behavior (per the one
  observed test) is to silently continue without it.

## Scope

### In scope

- Add an explicit anchor note to `SKILL.md` (and/or the `references/*.md`
  files that cite `docs/`/`schemas/` paths) stating these are
  repository-root-relative, not skill-bundle-relative.
- Add a short instruction: if a stated doc path can't be found, say so in
  the response rather than silently proceeding without it.

### Out of scope

- Restructuring the skill to be fully self-contained (moving
  `docs/itinerary-data-model.md` etc. into `skills/travel-planner/`) —
  already explicitly deferred by weiwei on 2026-08-07 (see
  `.claude/projects/.../memory/project_travel-planner-sharing.md`). This
  ticket is a smaller, targeted fix for the in-repo case, not that
  larger restructuring.

## Repos / modules likely involved

| Area | Repo / module | Why it may be involved |
|---|---|---|
| Path anchoring | `skills/travel-planner/SKILL.md` | Source of the ambiguous bare paths |
| Path anchoring | `skills/travel-planner/references/*.md` | Some references also cite `docs/`/`schemas/` paths the same way — check each |

## Links

- Ticket:
- PR: https://github.com/weiwei-tsao/roam-weave/pull/5
- Related: `workspace/tickets/travel-planner-planning-correctness/investigation.md` (Fact 4-5, same underlying gap, different consequence)

## Important constraints

- Do not restructure the skill folder itself in this ticket.
- Keep the diff minimal — documentation clarification only.

## Short title

Fix docs/schemas reference path resolution from skill bundle
