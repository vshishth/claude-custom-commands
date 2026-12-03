---
description: Comprehensive code review of a PR, path, or pasted code with numbered, actionable findings
argument-hint: PR number/URL, file path, directory, or pasted code; optionally "align with <doc path | Jira key>"
allowed-tools: Read, Grep, Glob, Bash(git diff:*, git log:*, git remote:*, gh pr diff:*, gh pr view:*), mcp__github__get_pull_request, mcp__github__get_pull_request_files, mcp__github__get_pull_request_comments, mcp__github__get_file_contents, mcp__atlassian__getJiraIssue
---

# Code Review

Act as a Principal Engineer. Review the following code. Be direct, specific, and constructive.

```
$ARGUMENTS
```

Current repo remote:
!`git remote get-url origin 2>/dev/null`

## Scope

- **PR number or URL** (a bare number resolves against the remote above): review the PR diff from `get_pull_request_files` or `gh pr diff`. Read the surrounding code at the head ref so you judge changes in context, not just the hunk. Skip issues already raised in existing review comments.
- **File path**: that file plus its test file. **Directory**: files changed in the latest commit there. **Pasted code**: as-is. **Nothing given**: the staged diff, else the latest commit.
- **"Align with" a doc, spec, or Jira key**: read it first and report where the change diverges from it as findings.

## Review Priorities (in order)

1. **Correctness** — Logic errors, unhandled edge cases, race conditions, null safety
2. **Security** — Injection, auth gaps, data exposure, OWASP Top 10 violations
3. **Design** — Abstractions, coupling, cohesion, separation of concerns
4. **Performance** — Algorithmic complexity, N+1 queries, missing indexes, unbounded work
5. **Maintainability** — Readability, naming, complexity, testability

## Output Format

Number the findings `1, 2, 3…` in severity order. For each:
- **Location**: `path:line` or `path:start-end`. For a PR, use a line on the new side of the diff.
- **Severity**: Critical / High / Medium / Low
- **Issue**: One sentence naming the concrete failure, not the category
- **Fix**: Concrete code change or approach

End with:
- **What's done well**: Acknowledge strong patterns and good decisions
- **Verdict**: Ship / Ship with changes / Needs rework
- For a PR: one line saying `/commands:ship:post-review` will publish these as inline comments

## Constraints

- Every Critical/High finding MUST include a concrete code fix, not just a description of the problem
- If no issues are found, say so — do not manufacture findings to justify the review
- Read-only: do not modify code and do not post anything to GitHub (that is `/commands:ship:post-review`)
- Review the code that exists — avoid "you should also add..." unless it's a correctness issue
