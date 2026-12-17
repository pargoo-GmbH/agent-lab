# Runtime State

Use only the fields shown in this version 1 structure. The example shows a child Issue with an open PR targeting its parent's integration branch.

```json
{
  "schema_version": 1,
  "session_id": "<native-session-id>",
  "harness": "codex",
  "task": {
    "url": "https://github.com/example/project/issues/44",
    "title": "Preferences API",
    "parent_task": {
      "url": "https://github.com/example/project/issues/42",
      "title": "Account preferences"
    }
  },
  "phase": "Waiting for merge",
  "review": {
    "scope": "Preferences API implementation",
    "cycle": "completed",
    "completed_attempts": 2,
    "reserved_attempt": null,
    "last_result": "PASS",
    "stop_reason": null
  },
  "deliverables": [
    {
      "repository": "example/backend",
      "pr_requirement_id": "D1",
      "head": "44-preferences-api",
      "base": "42-account-preferences",
      "default_branch": "main",
      "pr": {
        "url": "https://github.com/example/backend/pull/56",
        "status": "open"
      },
      "checklist_sync": "in sync"
    }
  ],
  "blockers": [],
  "outstanding_operations": [],
  "next_step": "Review and merge PR",
  "awaiting": "Manual merge"
}
```

## Field conventions

- Keep the native `session_id` and originating `harness` with the schema version. Use full URLs and titles for Issue references.
- `task` always identifies the current work. Before Issue creation, use the task title and a null URL once absence is established. For a selected child, put the child in `task` and its parent in `parent_task`. For parent-level work, put the parent itself in `task`. Use null when no parent applies. Determine children from GitHub relationships.
- Use the existing workflow `phase`. Keep the current or most recent local Review Cycle in `review`, including its scope, completed count, last result and any stop reason. `reserved_attempt` is the outstanding attempt number or null. Review completion does not establish report publication.
- Scope `deliverables` to the current task. For each required PR, use the target `repository` and the existing `pr_requirement_id` from the owning Issue's Required Pull Requests section. IDs are unique within that Issue. Never invent one. Qualify `head` by repository when needed. Use the immediate intended destination for `base` and set `default_branch` when needed to show the full route.
- Keep the PR URL and verified status separate from `checklist_sync`. Empty deliverables or missing PR references alone establish neither a no-PR decision nor completion.
- Separate material `blockers` from `outstanding_operations` that allow independent progress. Identify the relevant deliverable or PR when needed. Record one recommended `next_step` and the decision or manual event it is `awaiting`.

## Values

Use `null` for known absence or an inapplicable field and `"unknown"` for an unreliable value. Distinguish activities that are `"not started"` or `"not applicable"`. Use `"none"` when no intervention is needed, `[]` for no recorded entries and `0` only for a known zero.
