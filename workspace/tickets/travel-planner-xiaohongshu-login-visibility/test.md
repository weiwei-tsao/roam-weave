# travel-planner-xiaohongshu-login-visibility Test Plan

No automated runner — documentation-only checklist change. Verified with
a second fresh-context subagent test (2026-08-08, same prompt as the
original repro: "研究一下大阪有什么好玩的").

## Manual verification

| Check | Result |
|---|---|
| `check_login_status` still gets called (trigger mechanism intact) | ✅ Called, returned not-logged-in |
| Login gap appears inside the Destination Brief's own structure, not just chat prose | ✅ Appears as the first bullet in the document's own "特别说明 (General Notes)" section |
| No login-flow (`get_login_qrcode`) was attempted | ✅ Not called, as expected (out of scope) |

Single before/after test pair (one run pre-fix showing the gap only in
chat prose, one run post-fix showing it inside `general_notes`) — not a
large sample, but a direct A/B on the same prompt.

## Regression checks

- [x] Existing checklist/reference content unchanged except the addition
- [x] No unrelated area affected

## Acceptance

| Person | Role | Status | Date | Notes |
|---|---|---|---|---|
| weiwei cao | Owner | Pending | | Self-review only |

## Final test notes for PR

```text
Re-ran the same fresh-context prompt used to find this issue. The login
gap now appears inside the Destination Brief's own general_notes section
instead of only as chat prose before the document.
```
