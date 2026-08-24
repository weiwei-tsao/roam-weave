# travel-planner-xiaohongshu-login-visibility Context

## Goal

When Xiaohongshu is configured as an MCP source but not logged in, the
Destination Brief output says so clearly and consistently — not as a
single easy-to-miss aside — so "the skill didn't use Xiaohongshu" and
"Xiaohongshu was checked but isn't logged in" don't look the same to the
reader.

## User-visible problem / business need

Weiwei reported "看起来现在的skill并不会主动调用小红书" (it looks like the
skill doesn't proactively call Xiaohongshu). A fresh-session test (2026-08-08,
see `investigation.md`) showed the trigger mechanism from the prior
`travel-planner-milestone-1-polish` Task 3 fix actually works — the Agent
did check availability and call `mcp__xiaohongshu__check_login_status` —
but because the account wasn't logged in, the Agent stopped there and
mentioned it in a single inline sentence at the top of an otherwise
unrelated final answer. That's easy to read as "it just didn't try."

## Expected behavior

`references/destination-research.md`'s Xiaohongshu section instructs the
Agent on what to do specifically when the tool is found but returns
"not logged in" (or an equivalent auth-required state) — surface it as
part of the Destination Brief's own output structure, not just a
one-off chat aside, so it's visible even if the user only reads the
final document.

## Current behavior

- `references/destination-research.md` (lines 48-80, unchanged since the
  prior ticket) covers two states: tool available → may use it; tool not
  available → skip entirely and don't mention installing one. It has no
  guidance for a third state: tool available, invoked, but blocked on
  missing login.
- Observed fresh-session behavior: `check_login_status` called, returned
  not-logged-in, Agent silently dropped Xiaohongshu sourcing and added
  one sentence ("小红书插件已配置但当前未登录...") before the Destination
  Brief content, not inside it.

## Scope

### In scope

- Add guidance to `destination-research.md`'s Xiaohongshu section for the
  "found but not logged in" case, instructing the Agent to surface this
  as part of the Destination Brief's own structure (e.g. a note near the
  top of the output, not just chat prose).

### Out of scope

- Adding actual login-flow handling (calling `get_login_qrcode`, etc.) —
  explicitly out of scope per `docs/superpowers/specs/2026-08-02-social-media-sourcing-design.md`
  §2.3, unchanged by this ticket.
- The separate `travel-planner-doc-reference-resolution` ticket (path
  resolution bug found in the same test) — different root cause, tracked
  separately.

## Repos / modules likely involved

| Area | Repo / module | Why it may be involved |
|---|---|---|
| Xiaohongshu sourcing guidance | `skills/travel-planner/references/destination-research.md` | Owns the Xiaohongshu section; missing the "not logged in" case |

## Links

- Ticket:
- PR: https://github.com/weiwei-tsao/roam-weave/pull/5
- Design/spec: `docs/superpowers/specs/2026-08-02-social-media-sourcing-design.md`

## Important constraints

- Do not add login/auth-handling logic — documentation-only fix, matching
  this skill's existing architecture.
- Keep the diff minimal.

## Short title

Surface Xiaohongshu login-gate more clearly
