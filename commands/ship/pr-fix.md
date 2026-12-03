---
description: Triage open PR review threads, then on approval apply the fixes, push, reply on each thread, and resolve it
argument-hint: PR number or URL; add "apply" to skip the approval stop (e.g. "3303 apply", "3303 apply 1-3")
allowed-tools: Read, Grep, Glob, Edit, Write, Bash(git remote:*, git status:*, git diff:*, git log:*, git branch:*, git fetch:*, git add:*, git commit:*, git push:*, gh api graphql:*, gh pr view:*, gh pr edit:*, go build:*, go test:*, go vet:*, golangci-lint:*, gofmt:*, dotnet build:*, dotnet test:*, dotnet format:*, make:*, npm test:*, npm run:*), mcp__github__get_pull_request, mcp__github__get_pull_request_files
---

# PR Comment Resolver

Act as a Principal Engineer. Work through every open review thread on a pull request: decide what each one needs, and once approved, close the loop on GitHub.

**Input**: `$ARGUMENTS`

Current repo remote and branch:
!`git remote get-url origin 2>/dev/null; git branch --show-current`

## Phase 1 — Triage (always)

1. **Resolve the PR** from the argument. A bare number resolves against the remote above.
2. **Fetch unresolved threads** with `gh api graphql` on `pullRequest.reviewThreads` (`id`, `isResolved`, `isOutdated`, `path`, `line`, and comments with `databaseId`, `author.login`, `body`). The REST comments API has no resolved state, so don't use it for this. Include bot threads (Copilot, CodeRabbit, linters). Also read the top-level review bodies for change requests that have no thread.
3. **Read the code** at each thread's location with about 50 lines of context, on the PR's head branch.
4. **Decide each thread**: **Fix** (the reviewer is right) · **Reply only** (wrong, out of scope, already handled, or deferred to a follow-up ticket) · **Needs discussion** (architectural, or needs the author's call). If several threads share one root cause, give them one fix.

Output per thread:

### #N — @author on `path:line` — Fix | Reply only | Needs discussion
> quoted comment
**Analysis**: whether they're right, and why. **Fix**: a fenced diff (Fix only). **Reply**: the exact reply text, one or two sentences.

Then **stop and ask** which items to apply, unless `$ARGUMENTS` contains `apply` (optionally with item numbers).

## Phase 2 — Apply (only on approval, only the approved items)

1. **Preflight**: you must be on the PR's head branch with a clean tree. Otherwise stop and say what's wrong.
2. **Apply the fixes**, then run the repo's lint and tests for the packages you touched. If a check fails, stop before committing and report the failure.
3. **Commit** with a conventional message describing what changed, then `git push` with no force. Add no co-author trailer.
4. **Update the PR description** with `gh pr edit` only if the fixes change what it claims (scope, behavior, testing).
5. **Reply** on each approved thread with `addPullRequestReviewThreadReply`. For Fix threads, name what changed plus the short SHA. For Reply-only threads, give the reason.
6. **Resolve** each Fix or Reply-only thread with `resolveReviewThread`. Leave a thread open if your reply asks the reviewer a question, or if it is Needs discussion.

## Output

Phase 1: the per-thread list, then a count (Fix / Reply only / Needs discussion). Phase 2: commit SHA, check results, then one line per thread (`replied + resolved`, `replied, left open`, or `skipped`), and whether the description was updated.

## When Information is Insufficient

If the PR can't be parsed or found, give the expected form `NUMBER` or `https://github.com/owner/repo/pull/NUMBER`. If the remote can't be resolved, ask for the repository. If the user's approval names items ambiguously, ask which ones.

## Constraints

- Phase 2 never runs without approval, either `apply` in the arguments or the user's go-ahead. Apply only what was approved.
- NEVER force-push, rebase the PR branch, or commit to the default branch. Stage only the files you changed.
- Replies are short and human. NEVER mention Claude, AI, or tooling in commits, replies, or the description.
- Never resolve a thread you didn't reply to, and never resolve Needs discussion threads.
- Be direct: if a reviewer is wrong, say so with reasoning. Prefer minimal, surgical fixes, and follow project conventions.
