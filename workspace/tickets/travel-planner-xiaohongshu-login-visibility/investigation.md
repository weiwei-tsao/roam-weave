# travel-planner-xiaohongshu-login-visibility Investigation

## Reproduction steps

1. Dispatch a cold-context agent (no memory of any prior conversation)
   with working directory `roam-weave` and the message "研究一下大阪有什么好玩的"
   (a plain Discover-flow request, doesn't name any skill or Xiaohongshu).
2. Observe whether/how it surfaces Xiaohongshu's availability in its
   final output.

## Facts

- **Fact 1 (single test run, 2026-08-08, not yet repeated).** The agent
  called, in order: `Skill(travel-planner)` →
  `Read references/destination-research.md` → `ToolSearch` for
  `mcp__xiaohongshu__search_feeds`/`check_login_status` →
  `mcp__xiaohongshu__check_login_status` (returned not-logged-in) → no
  further Xiaohongshu calls → proceeded with `WebSearch` only. This
  confirms the prior ticket's fix (checking the deferred-tools listing
  and loading via `ToolSearch`) works mechanically — the "主动调用"
  trigger itself is not broken.
- **Fact 2.** The only mention of the login gap in the agent's final
  answer was one sentence before the Destination Brief content: "小红书
  插件已配置但当前未登录，所以这次调研以公开网络信息为主；如果你想让我把
  小红书上的本地推荐也纳入，扫码登录一下我可以再补充。" Nothing about this
  appears inside the Destination Brief's own sections (must-see/recommended/
  optional, cost tips, general notes).
- **Fact 3.** `skills/travel-planner/references/destination-research.md`
  lines 48-80 (verified by direct read) covers exactly two states —
  "MCP tool available" and "no such tool available" — with explicit
  instructions for each. No third state ("tool available, checked,
  requires login not currently present") is covered.

## Hypotheses

- Weiwei's "看起来不会主动调用" perception plausibly traces to Fact 2's
  presentation, not to Fact 1's mechanism — but this is one test run;
  worth re-confirming after the fix, not assumed.

## Decisions

- Do not build login-flow handling — stays a documentation-only,
  presentation-level fix (`context.md` Out of scope).

## Files inspected

| Repo | File | Why inspected | Finding |
|---|---|---|---|
| roam-weave | `skills/travel-planner/references/destination-research.md` | Check what guidance exists for the login-gated case | Missing (Fact 3) |

## Root cause

`destination-research.md`'s Xiaohongshu section has no instruction for
the "tool found, checked, but requires login" case, so the Agent
(reasonably, given no other guidance) treated it as equivalent to "not
available" and mentioned it only in passing chat prose rather than as
part of the Destination Brief's structure.

## Owner repo / module

`skills/travel-planner/references/destination-research.md` — same file
already responsible for this whole section.

## Evidence

- Fact 1/2: fresh-context subagent test, this session, 2026-08-08 (not a
  file — a live test run; treat as a single data point, not a repeated
  measurement).
- Fact 3: `skills/travel-planner/references/destination-research.md:48-80`

## Open questions

- Should this note be a new `general_notes`-style bullet, or its own
  short subsection? Decide during implementation, keep it small either way.

## Next investigation steps

- After the fix, ideally re-run the same fresh-context test to confirm
  the login gap now appears inside the Destination Brief's own output
  structure, not just in chat prose.
