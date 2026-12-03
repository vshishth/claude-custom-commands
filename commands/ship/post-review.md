---
description: Publish findings from the review already in this conversation as one GitHub review of short inline comments
argument-hint: optional PR number or URL; optional min severity (critical | high | medium); optional "approve" or "request-changes"
allowed-tools: Read, Grep, Bash(git remote:*), mcp__github__get_pull_request, mcp__github__get_pull_request_files, mcp__github__get_pull_request_comments, mcp__github__get_pull_request_reviews, mcp__github__create_pull_request_review
---

# Post Review

Publish the review you just finished as a single GitHub review. Do not re-review. The findings already in this conversation are the source of truth, whether they came from `/review`, `/commands:ship:review`, or an ad-hoc discussion.

```
$ARGUMENTS
```

Current repo remote:
!`git remote get-url origin 2>/dev/null`

## Process

1. **Resolve the target PR.** Use the PR in `$ARGUMENTS` if there is one. Otherwise use the PR this conversation reviewed. If the conversation reviewed more than one PR, or none, or `$ARGUMENTS` names a different PR than the one reviewed, **ask which PR to use and stop**. A bare number resolves against the remote above.
2. **Collect the findings** from the conversation in their latest state. Drop any finding that was:
   - resolved, fixed, or withdrawn, or that the user said not to post or called a false positive
   - already posted, either earlier in this conversation or by matching an existing comment from `get_pull_request_comments` / `get_pull_request_reviews` on the same file and issue
   - not actionable: praise, a "what's done well" note, a verdict, or a question already answered
   - below the minimum severity, if `$ARGUMENTS` sets one (e.g. `high` keeps High and Critical)
   If the user picked specific findings ("post 1, 2 and 5"), post only those.
   **If nothing is left, post nothing.** Say why in one line and stop.
3. **Anchor each finding** on a line in the PR diff. Fetch `get_pull_request` for the head SHA and `get_pull_request_files` for the patches. Choose the changed (`+`) or context line on the new side where the problem actually lives. If the cited line is outside the diff, use the nearest changed line in the same file that the issue affects. If no line in the diff fits, leave the finding out and list it in the report. If the head SHA moved after the review, re-check that each anchor still points at the code in question.
4. **Write each comment** in one or two plain sentences: what goes wrong (the concrete failure, input, or consequence), then the fix when it's clear. Add a GitHub ```` ```suggestion ```` block only for an exact replacement of the commented line. Merge findings that share a root cause into one comment on the most relevant line.
5. **Decide the review body.** Leave it empty by default. Add one or two sentences only for a cross-cutting issue that no single inline comment can carry, e.g. a missing migration across the whole change or a design problem that spans files.
6. **Submit once** with `create_pull_request_review`: `commit_id` = head SHA, every comment in the `comments` array, and `event` = `COMMENT`. Use `APPROVE` or `REQUEST_CHANGES` only when `$ARGUMENTS` says so. If GitHub rejects a line, fix that anchor and resubmit the whole review once. Do not post comments one at a time.

## When Information is Insufficient

- PR ambiguous or not found: ask, giving the expected form `NUMBER` or `https://github.com/owner/repo/pull/NUMBER`.
- No review findings in this conversation: say so and suggest running `/review <PR>` first. Do not generate findings here.
- Finding has no file or line: anchor it using step 3, or list it as not posted.

## Output

After posting: the review URL, the event type, and one line per comment (`path:line` plus its first few words). Then list any findings skipped as unanchorable or already posted.

## Constraints

- One review per run. Never post a standalone issue comment or a separate summary comment.
- Write like a human reviewer: no headings, no severity labels (except a `nit:` prefix for Low), no "Finding #3", no preamble.
- NEVER mention Claude, AI, or tooling in any posted text.
- Never approve or request changes unless `$ARGUMENTS` says so.
- Do not edit code, push, reply to other people's threads, or resolve threads. Use `/commands:ship:pr-fix` for that.
