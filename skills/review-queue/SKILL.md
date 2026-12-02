---
name: review-queue
description: "Work through every pull request waiting on your review in one pass: scan the queue, skip the work on PRs whose diff hasn't changed, give each remaining PR its own reviewer that follows product-lens-pr-review, have an independent agent try to refute the findings, and come back with one decision list. Nothing posts until the human names the sign-off for each PR. Use when asked to 'work my review queue', 'what's waiting on my review', or when handed several PR links at once."
argument-hint: "[PR links | repo#num ...] (empty = whole queue)"
---

# Review Queue

Run this instead of working from review-request emails. It decides **who reviews what** and **how findings get double-checked**. It never adds review criteria: the review itself is [`product-lens-pr-review`](../product-lens-pr-review/SKILL.md), followed exactly.

That split is on purpose. I once grew the review skill into a pipeline with its own filters, caps and budgets, measured it, and deleted most of it. What survived is here: checking that a finding is *true* is worth an independent pass. Adding more things to look for is not.

Arguments: `$ARGUMENTS` (empty = everything requesting your review; otherwise only those PRs plus their siblings).

## Ground rules

- Nothing posts without the human naming the sign-off (`APPROVE` / `REQUEST_CHANGES` / `COMMENT`) for that PR in this conversation. Recommend one per PR using the review skill's rule.
- Read-only until then: no posting, no pushing, no checking out branches in a working clone someone is using. Read files at a commit with `git show <sha>:<path>`. Never read `.env` files, keys or secrets.
- Use your strongest model for every reviewer and checker, including on small PRs. A cheap reviewer's wrong finding costs the author more than the tokens saved.
- If `~/.claude/builder-kit/profile.md` exists, read it first: it holds the repos that travel together, your login, and how merging works here.
- If you keep notes between sessions, read what they say about each PR first, and treat it as a lead, not a fact.

## 1. Scan

```bash
gh search prs --review-requested=@me --state=open \
  --json repository,number,title,url,isDraft
```

For each PR, work out:

- **First review or re-review.** Find your prior reviews: `gh api repos/<org>/<repo>/pulls/<n>/reviews`, filtered to your login. Note the commit your last review was on.
- **What changed since your last review.** Compare that commit to the current head.
- **Siblings.** Open PRs that share a ticket id or a branch name across repos, and any PR this one is stacked on. Siblings are reviewed together: each gets its own reviewer, and each reviewer is told what the others cover.

Then sort every PR into one of three paths:

| Since your last review | Path |
|---|---|
| Nothing new, or only merges of the base branch and the PR's own diff is unchanged | **Fast path.** No reviewer. Your approval was dismissed by a push, not by a change. Confirm the merge brought in nothing of its own (`git show --remerge-diff <merge>` is empty), check CI (`gh pr checks`), and draft a short re-approval that restates any conditions from the earlier review. |
| New commits | **Re-review**, scoped to the new commits only. |
| No prior review | **Full review.** |

A red CI check that also fails on other open PRs in the same repo is the repo's problem, not this branch's. Say so rather than blocking on it.

Drafts: if the author requested your review on a draft, they want an early read. Review it. Skip sibling drafts nobody asked you to look at, and list stale ones at the end with "ask the author if this is still live."

## 2. Triage

Tell the human before spawning anything: one short table of PR, what it is, size, path, and group. Then start. Only wait for an answer if something needs a call, such as a very large PR with no linked ticket.

## 3. Reviewers

One agent per PR, all launched together, each with a self-contained prompt:

1. The PR URL, head commit, base branch, and its siblings with what *their* reviewer covers. Siblings are read only to check contracts: response shapes, error copy that surfaces in the other repo, deploy order.
2. "Follow `product-lens-pr-review` exactly."
3. For a re-review: the prior review, and "check whether each prior item actually closed by reading the behavior, not the line that changed. Review only commits since `<sha>`, then stop. Reply to still-open items in their existing threads."
4. **Leads**: four to eight specific things worth checking in *this* diff, picked after reading the description and the file list. Call them leads, not conclusions.
5. **Self-check before finishing:**
   - Read every changed file in full at the head commit, plus the callers of anything whose behavior changed.
   - Before writing a finding, open the cited line and confirm it says what the finding claims. Prefer running something (a test, a one-off script) over reasoning when it can settle the question.
   - Before claiming a test is missing, search the whole suite, not just the PR's new tests. Then break the line and run the tests that touch it. I have posted "no test covers this" when an existing suite already caught it.
   - For every should-fix or blocking finding: did this PR create the exposure?
   - Go back over the draft as a skeptic. Drop or downgrade what doesn't survive, and list what was dropped.
6. **Output**, one file per PR: the head commit; the review body; inline comments with every anchor checked against the diff; a recommended sign-off with a one-line reason; a **Verify these** table (finding, `file:line`, the exact command that proves it); and for anything that renders, a click-through checklist for what only looking at it can settle.

Do the fast-path PRs yourself while the reviewers run.

## 4. Double-check

For every draft with at least one should-fix or blocking finding, spawn one more agent that gets **only** the draft, the PR URL and the head commit. Not the reviewer's reasoning, not this conversation. Its job:

- Try to refute each should-fix or blocking finding against the code. Return CONFIRMED, REFUTED or DOWNGRADE with evidence.
- Check attribution, and that each inline anchor exists in the diff.
- Name anything important the reviewer missed, with evidence. A few items at most.

Then **you** re-run the decisive command for every finding that survived. A subagent's summary is a lead. Where reviewer and checker disagree, settle it from the code. If you can't, it becomes a question in the review, not a finding.

If a fix spans two PRs, make sure both drafts carry their half and point at each other.

## 5. Present one decision list

Lead with what needs the human. Per PR: the recommended sign-off and its one-line reason, the should-fix items in plain language, and any product call only they can make. Note deploy-order and pre-rollout items. Keep the detail in the draft files and link them.

## 6. Post only what was signed off

For each PR the human named a sign-off for, post the review as one call (body plus inline comments, as described in `product-lens-pr-review`). Before posting, confirm the head commit is still the one you reviewed. If it moved, review the new commits first.
