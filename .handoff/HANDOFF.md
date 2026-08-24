# Session Handoff — roam-weave

Active: no open ticket. Two small follow-on doc tweaks committed directly
to `main` this session (`7b97853`, `4c20d92`) — both tied to already-closed
tickets, not new scope, and small enough the user asked for a direct commit
rather than a branch/PR.

Previous: PR #5 (`travel-planner-xiaohongshu-login-visibility` +
`travel-planner-doc-reference-resolution`, bundled) merged to `main` —
commit `aa154cc`. PR #4 (`travel-planner-planning-correctness`) merged
earlier — see its `handoff.md`.

## Status

`main` is ahead of the `origin/main` this session started from
(`aa154cc`) by 2 local-only commits, not yet pushed:

- `7b97853` — `chore: backfill PR #5 link in ticket context files`:
  `workspace/tickets/travel-planner-doc-reference-resolution/context.md`
  and `workspace/tickets/travel-planner-xiaohongshu-login-visibility/context.md`
  — filled in the blank `PR:` line with
  `https://github.com/weiwei-tsao/roam-weave/pull/5`.
- `4c20d92` — `docs: point travel-planner to setup-xhs-mcp/xhs-login skills`:
  `skills/travel-planner/references/destination-research.md` — in the
  "Found but not logged in" Xiaohongshu section, added a pointer to the
  general-purpose `setup-xhs-mcp` (deploy+connect) and `xhs-login`
  (QR-code login) skills for a user who wants to fix the login gap
  themselves. No login logic added to `travel-planner` itself — stays
  within `docs/superpowers/specs/2026-08-02-social-media-sourcing-design.md`
  §2.3 ("no login/session/cookie handling logic anywhere in
  `travel-planner`").

Both committed directly to `main` (no branch/PR) — user explicitly asked
"你帮我进行操作" this session, overriding the usual stage-and-stop default
for these two commits specifically. Not pushed yet.

Also this session (outside this repo, no commit needed here): fixed
`~/.claude/skills/xhs-login/SKILL.md`'s QR-code fallback — the documented
`echo <base64> | base64 -d` step doesn't actually work in Claude Code
(the image arrives as an image content block, not inline text). Replaced
it with a working method: extract the `get_login_qrcode` tool result's
base64 `source.data` from the current session's `.claude/projects/*/*.jsonl`
transcript (`toolUseResult` field), decode, save as PNG, open it.

## Repo state (anchors)

- Branch: `main`, HEAD `4c20d92`, 2 commits ahead of `origin/main`
  (`aa154cc`) — not yet pushed.
- No open PR right now.

## Decisions carried forward (slow-decay)

- User does their own `git commit`s by default in `roam-weave` — stage
  and stop. Overridden again this session ("你帮我进行操作") for the two
  small commits above — now 3 confirmed explicit overrides total (PR #4,
  PR #5, this session's 2-commit cleanup). Default still applies unless
  asked again.
- Prefer extending existing documentation-checklist mechanisms
  (`quality-check.md`, `SKILL.md` anchor notes) over introducing new
  schema fields, executable code, or folder restructuring, unless
  investigation shows the checklist genuinely can't carry the check.
- The larger "make `skills/travel-planner/` fully self-contained" question
  (for `npx skills add` sharing) stays explicitly deferred — see `.claude`
  memory `project_travel-planner-sharing.md`.
- **New this session**: `travel-planner`'s no-login-logic constraint
  (§2.3) extends naturally to "don't build a dedicated XHS-setup skill
  inside `travel-planner`" — when this came up, the fix was a one-line
  doc pointer to the existing global `setup-xhs-mcp`/`xhs-login` skills,
  not a new travel-planner-scoped skill. Reuse this reasoning if a
  similar "should this live inside travel-planner" question recurs for
  another MCP source.

## Next steps

1. Push `main` (`7b97853`, `4c20d92`) to `origin/main` if the user wants
   these commits on the remote — not done automatically this session.
2. If pursuing further travel-planner work: the still-unverified claims
   from the original 3-plan review (transport topology, vague transit
   blocks, pace-model concreteness — see
   `workspace/tickets/travel-planner-planning-correctness/investigation.md`
   Open questions) each still need their own verification pass before
   becoming ticket scope.

## Do-not-do / dead-ends

- Don't reopen `workspace/tickets/travel-planner-milestone-1/`,
  `travel-planner-milestone-1-polish/`, `travel-planner-planning-correctness/`,
  `travel-planner-xiaohongshu-login-visibility/`, or
  `travel-planner-doc-reference-resolution/` — all closed/merged.
- Don't rename `.handoff/HANDOFF.md` or `workspace/tickets/<slug>/handoff.md`
  — fixed paths this skill suite expects.
- Don't build an executable constraint-solver/state-machine/topology
  engine for `travel-planner` — rejected in the
  `travel-planner-planning-correctness` ticket; `quality-check.md` is
  documentation-only by design.
- Don't restructure `skills/travel-planner/` to be self-contained (moving
  `docs/`/`schemas/` inside it) without a fresh ticket — explicitly
  deferred twice now (2026-08-07 and 2026-08-08).
- Don't add login/session/cookie handling logic anywhere in
  `travel-planner`, including a dedicated XHS-setup sub-skill — confirmed
  out of scope again this session (2026-08-23); use the global
  `setup-xhs-mcp`/`xhs-login` skills instead.
- A `/code-review` sub-agent once hallucinated a branch/ticket-slug
  mismatch during milestone-1 (claimed branch was
  `feat/travel-planner-phase-2`) — verified false at the time. Re-verify
  any such claim directly rather than trusting it, if it resurfaces.
