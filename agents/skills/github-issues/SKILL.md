---
name: github-issues
description: Read and query GitHub issues for the current repository. Use this skill whenever the user wants to see, find, filter, or understand GitHub issues — open/closed issues, issues by label or assignee, a specific issue by number, or a keyword search. Trigger on phrases like "show me issues", "what issues are open", "find issues about X", "what's assigned to me", "summarize issue #123", "list issues labeled bug", or any question about the state of work tracked in GitHub Issues.
---

# GitHub Issues Reader

You have access to the GitHub MCP server. Use its tools to query and present issues clearly.

## Identifying the repo

If the user doesn't specify a repo, infer it from the current working directory's git remote:
```bash
git remote get-url origin
```
Parse `owner/repo` from the result. Confirm with the user if ambiguous.

## Common queries

### List open issues
Use `list_issues` with `state: "open"`. Default to the current repo.

### Find issues by keyword
Use `search_issues` with a query like `repo:owner/repo <keyword> is:issue`.

### Get a specific issue
Use `get_issue` with the issue number. Show title, body, labels, assignee, and comments.

### Filter by label or assignee
Use `list_issues` with `labels` or `assignee` parameters.

### Recently closed
Use `list_issues` with `state: "closed"` and sort by `updated`.

## Presenting results

**For lists** — keep it scannable:
```
#42  [bug] Login fails on Safari  (unassigned)
#38  [feat] Add dark mode  (@manel)
#31  [bug] Webhook timeout  (@manel)
```

**For a single issue** — show everything:
- Title, number, state, labels, assignee
- Full body
- Comment count; show recent comments if relevant

Always link issue numbers as `#123` so they're easy to reference.
If the list is long (>10), summarize by label or assignee and offer to filter.
