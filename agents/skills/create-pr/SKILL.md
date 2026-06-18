---
name: create-pr
description: >
  End-to-end pull request creation for Cal.diy. Use this skill whenever the user asks to
  create a PR, open a pull request, push changes as a PR, ship changes, or submit work for
  review — even if they say something casual like "make a PR", "open a PR for this",
  "submit this", or "can you create a PR?". The skill runs pre-checks, analyzes the diff
  for risk, writes a structured PR description (Summary / Risk / Test Plan), and creates
  the PR as a draft using the GitHub MCP. Always use this skill instead of running
  `gh pr create` manually.
---

# Create PR

End-to-end flow: pre-checks → risk analysis → PR description → GitHub MCP creation.

## Step 1 — Validate branch

```bash
git branch --show-current
```

If on `main` or `master`, stop and ask the user which branch to use. Never create a PR from the default branch.

## Step 2 — Gather diff context

Run these in parallel:

```bash
git diff main...HEAD          # full diff
git diff main...HEAD --stat   # files + lines changed
git log main..HEAD --oneline  # commits on this branch
```

Also note which packages are touched (e.g. `packages/prisma`, `packages/trpc`, `apps/web`, `packages/features/...`).

## Step 3 — Run pre-checks

Run in parallel:

```bash
yarn type-check:ci --force 2>&1 | tail -20
yarn biome check . 2>&1 | tail -20
```

If either fails, **stop**. Report the errors to the user and ask them to fix before proceeding. Do not create the PR with failing checks.

## Step 4 — Assess risk

Read the diff and classify risk for each area below. Only include areas where something was actually changed.

| Area | What to look for | Risk level |
|------|-----------------|------------|
| Database schema / migrations | Any file under `packages/prisma/migrations/` or changes to `schema.prisma` | 🔴 High |
| Auth / session | Changes to NextAuth config, session handling, middleware | 🔴 High |
| API surface (tRPC / REST) | New or modified routers in `packages/trpc/server/routers/` or `apps/api/v2/` controllers | 🟡 Medium — check for breaking changes |
| DI wiring | Changes to `*.module.ts`, `*.container.ts`, `tokens.ts` | 🟡 Medium — wrong wiring fails silently at runtime |
| Multiple packages changed | >3 packages touched | 🟡 Medium — higher blast radius |
| PR size | >500 lines or >10 code files | 🟡 Medium — harder to review |
| `credential.key` exposure | Any Prisma query or API response that may return `credential.key` | 🔴 High — security |
| Generated files modified | `*.generated.ts` files edited directly | 🔴 High — will be overwritten |
| i18n | New UI strings without entries in `en/common.json` | 🟡 Medium |
| Performance-sensitive paths | Nested loops, `.find`/`.filter` inside loops | 🟡 Medium |

If no risks apply, write: _No significant risks identified._

## Step 5 — Write the PR title

Follow conventional commits:
- `feat(scope): description` — new feature
- `fix(scope): description` — bug fix
- `refactor(scope): description` — restructure with no behavior change
- `chore(scope): description` — tooling, deps, config

Keep it under 72 characters. Be specific — not "fix bug" but "fix timezone edge case in slot calculation".

## Step 6 — Write the PR description

Use this exact template:

```
## Summary
- [bullet: what changed and why]
- [bullet: ...]

## Risk
[One bullet per identified risk, with the emoji prefix from the table above.]
[If none: _No significant risks identified._]

## Test plan
- [ ] [specific thing to verify manually or via test]
- [ ] `yarn type-check:ci --force` passes
- [ ] `yarn biome check .` passes
- [ ] [relevant test command, e.g. `TZ=UTC yarn vitest run path/to/file.test.ts`]

🤖 Generated with [Claude Code](https://claude.ai/claude-code)
```

Keep bullets tight — one idea per bullet, no filler.

## Step 7 — Push and create the PR

First, push the branch if it hasn't been pushed yet:

```bash
git push -u origin HEAD
```

Then use the GitHub MCP `create_pull_request` tool to create the PR with:
- `title`: the conventional commit title from Step 5
- `body`: the full description from Step 6
- `draft`: `true` (always create as draft)
- `base`: `main`

Return the PR URL to the user when done.

## What NOT to do

- Don't create PRs from `main` or `master`
- Don't skip pre-checks — failing type-check or lint means the PR shouldn't exist yet
- Don't use `gh pr create` directly — use the GitHub MCP
- Don't force-push to shared branches
- Don't add `--no-verify` to bypass hooks
