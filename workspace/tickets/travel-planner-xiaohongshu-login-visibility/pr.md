# travel-planner-xiaohongshu-login-visibility PR Notes

## PR title

```text
docs: surface Xiaohongshu login-gate inside the Destination Brief
```

## PR description

```md
## Summary
- A fresh-session test showed the Xiaohongshu availability-check
  mechanism (from the prior `travel-planner-milestone-1-polish` Task 3
  fix) works correctly — the Agent does call `check_login_status` — but
  when the account isn't logged in, the gap was only mentioned in a
  one-line chat aside, not inside the Destination Brief itself. Easy to
  misread as "it didn't try."
- Added a "Found but not logged in" case to
  `skills/travel-planner/references/destination-research.md`'s
  Xiaohongshu section, instructing the Agent to surface this inside the
  document's own `general_notes`, not only as chat prose.

## Test
- Re-ran the same fresh-context prompt that surfaced the issue: the
  login gap now appears as the first bullet in the rendered Destination
  Brief's "特别说明 (General Notes)" section.

## Notes
- No login-flow handling added — still explicitly out of scope.
```

## Commit message

```text
docs: surface Xiaohongshu login-gate inside the Destination Brief
```

## Reviewer notes

- Companion ticket `travel-planner-doc-reference-resolution` was found in
  the same investigation session but is a separate root cause/fix.
