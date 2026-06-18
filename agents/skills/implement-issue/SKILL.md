---
name: implement-issue
description: >
  Full issue-to-PR workflow for Cal.diy. Use this skill whenever the user wants to act on
  a GitHub issue — implementing it, working on it, picking it up, fixing it, or building it.
  Trigger on phrases like "implement issue #N", "work on issue #N", "pick up issue #N",
  "do this issue", "fix issue #N", "build what's in #N", "take on #N", "start on issue #N",
  or any request to turn a GitHub issue into code. The skill reads the issue, proposes a
  structured plan for human approval, implements it using specialist agents in parallel
  when possible, then creates a draft PR — all in one guided flow. Always use this skill
  instead of ad-hoc issue implementation, even if the user just pastes an issue URL or says
  something casual like "let's do #456".
---

# Implement Issue

End-to-end flow: read issue → plan → human approval → implement → auto-review → fix gaps → human review → open PR.

## Step 1 — Read the issue

Use the `github-issues` skill to fetch the issue. It handles MCP vs `gh` CLI fallback
automatically. Ask for the specific issue by number (e.g., "get issue #123").

Extract and note:
- Title and full description
- Labels (they signal `backend`, `frontend`, `bug`, `enhancement`, etc.)
- Any acceptance criteria or sub-tasks listed
- Linked PRs or related issues if mentioned

## Step 2 — Build an implementation plan

Think through what the issue requires. Consider:
- What layers are touched? (database schema, backend service/repository, tRPC router,
  frontend component, translations, tests)
- Are there dependencies between steps that force a sequence, or can steps run in parallel?
- Does the issue scope fit one PR, or should it be split per the PR size guidelines
  (<500 lines, <10 files)?

Write the plan as a numbered list. For each step, note:
- What to do
- Which layer / files are likely affected
- Whether it's backend, frontend, or shared

**Present the plan to the user and stop.** Do not implement anything yet. Ask:
> "Here's my plan — does this look right, or would you like to adjust anything before I start?"

Wait for explicit approval (e.g., "looks good", "go ahead", "yes", or direct edits to the plan).

## Step 3 — Implement

Once approved, implement the plan. Apply these delegation rules:

### Delegation rules

| Work type | Who handles it |
|-----------|---------------|
| Backend only (schema, services, repos, tRPC routers, API) | `backend-implementer` agent |
| Frontend only (React components, hooks, translations, UI) | `frontend-implementer` agent |
| Both backend and frontend | Spawn **both agents in parallel** |
| Small/simple changes that don't clearly fit a specialist | Handle inline |

When spawning agents, give each a complete, self-contained brief:
- The issue title and relevant excerpts from the body
- The specific steps they are responsible for (from the approved plan)
- Any constraints from CLAUDE.md relevant to their layer
- Where to find related existing code (be specific: file paths, function names)
- What "done" looks like for their part

If the implementation requires sequential steps (e.g., schema change must land before service
code can reference the new field), implement them in order rather than forcing false parallelism.

### Branch

Before implementing, ensure you're on a feature branch:
```bash
git branch --show-current
```
If on `main`, create a branch named after the issue:
```bash
git checkout -b feat/issue-<number>-<short-slug>
```

### Finishing up

After all agents complete (or after inline implementation):
- Run `yarn type-check:ci --force` to catch type errors
- Run `yarn biome check --write .` to lint and format
- Run relevant unit tests: `TZ=UTC yarn test`
- Commit with a conventional commit message referencing the issue:
  `feat(scope): short description (closes #<number>)`

## Step 4 — Automatic review

Before opening a PR, review the implementation against the original issue and the approved
plan. The goal is to catch gaps, misunderstandings, or missed requirements while you still
have full context — before a human has to find them in code review.

### What to check

Go through the diff (`git diff main...HEAD`) and cross-reference it against:

1. **Issue requirements** — Does every acceptance criterion or described behaviour have
   corresponding code? Flag anything in the issue body that has no clear implementation.

2. **Approved plan coverage** — Did every step in the plan get done? Note any steps that
   were skipped, partially implemented, or changed in scope without explanation.

3. **Code quality** — Spot-check against the constraints in CLAUDE.md:
   - `select` not `include` in Prisma queries
   - No `as any`
   - Correct error class (`ErrorWithCode` vs `TRPCError`)
   - New UI strings in `packages/i18n/locales/en/common.json`
   - No barrel imports, no `credential.key` exposure

4. **Tests** — Are new code paths covered? If the plan included tests and they're absent,
   that's a gap.

5. **PR size** — Is the diff within the <500 lines / <10 files limit? If not, flag it.

### Eval gates (hard requirements)

These two gates must pass before the auto-review can be considered clean. Treat a failing
gate the same as a gap — fix it before presenting to the human.

#### Gate 1 — Test coverage ≥ 80%

Run coverage scoped to the files changed in this branch:

```bash
TZ=UTC yarn vitest run --coverage --reporter=json 2>/dev/null | \
  node -e "
    const r = require('fs').readFileSync('/dev/stdin','utf8');
    const j = JSON.parse(r);
    const files = Object.entries(j.coverageMap || {});
    files.forEach(([f, d]) => {
      const s = d.s, b = d.b;
      // print file + statement % for review
      console.log(f, JSON.stringify(s));
    });
  "
```

If the project's coverage tooling doesn't support per-file JSON output, run the full suite
and read the summary. The threshold is **80% statement coverage** for every new or modified
file in the diff. If any file is below 80%, add the missing tests before proceeding.

#### Gate 2 — Happy path + failure scenario per feature

For every new function, service method, tRPC procedure, or API handler introduced by this
branch, verify the test file contains:

- **At least one happy-path test** — the normal successful execution with valid inputs.
- **At least one failure/edge-case test** — what happens when input is invalid, a resource
  is missing, permissions are denied, or an external call fails. Only skip this if the code
  path is genuinely incapable of failing (e.g., a pure formatting function with no branches).

Check by scanning the test files for the changed code:

```bash
git diff main...HEAD --name-only | grep -E '\.(ts|tsx)$' | grep -v '\.test\.' | \
  while read f; do
    base="${f%.ts}"
    base="${base%.tsx}"
    echo "=== $f ===" && \
    (find . -name "$(basename $base).test.ts" -o -name "$(basename $base).test.tsx" 2>/dev/null | \
     head -1 | xargs grep -c "it\|test" 2>/dev/null || echo "NO TEST FILE")
  done
```

If a test file is missing entirely, or if it has only happy-path cases with no failure
scenarios, write the missing tests before marking the gate as passed.

### Output format

Produce a concise review report:

```
## Auto-review

### ✅ Covered
- <requirement or plan step> → <where it's implemented>
...

### 🚦 Eval gates
- Coverage ≥ 80%: PASS | FAIL (<file>: X%)
- Happy path + failure scenario: PASS | FAIL (<function/procedure missing a case>)

### ⚠️ Gaps / issues found
- <gap description> — <suggested fix>
...

### ℹ️ Deviations from plan
- <what changed and why>
...
```

The review is only clean when both eval gates show PASS and the gaps section is empty.

### Fix the gaps and failing gates

For each item in "Gaps / issues found" and each failing eval gate, implement the fix
immediately — write the missing tests, raise coverage, or fix the code issue. Delegate to
the appropriate specialist agent if the fix is non-trivial, otherwise fix inline.

Re-run type check, linting, and tests after every round of fixes:

```bash
yarn type-check:ci --force
yarn biome check --write .
TZ=UTC yarn test
```

Commit any fixes before re-evaluating:
```bash
git add -p   # stage only relevant changes
git commit -m "fix: address review gaps for #<number>"
```

Repeat the full auto-review (including both eval gates) on the updated diff until both gates
pass and the gaps section is empty.

## Step 5 — Human review

Present the auto-review report (final, gap-free version) to the user alongside a summary of
what was built. Ask:

> "Here's what was implemented and the auto-review result. Does everything look right, or is
> there anything you'd like changed before I open the PR?"

**Stop and wait.** Do not open the PR until the user explicitly signs off (e.g., "looks
good", "ship it", "go ahead", or similar). If the user requests changes, implement them,
re-run the auto-review, and present again.

## Step 6 — Create PR

Use the `create-pr` skill to open a draft pull request. The PR description should:
- Reference the issue with "Closes #<number>"
- Summarize what was implemented, matching the approved plan
- Note any intentional deviations from the plan and why

## Key constraints (from CLAUDE.md)

- Use `select` not `include` in Prisma queries
- No `as any` — proper TypeScript types only
- `ErrorWithCode` in services/repos, `TRPCError` only in tRPC routers
- Add translations to `packages/i18n/locales/en/common.json` for all new UI strings
- Import directly from source files, not barrels
- PR size limit: <500 lines, <10 files — split if the issue is large
- Never expose `credential.key` in any query or response
