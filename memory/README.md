# Memory: what replaced `todo.md` and `lessons.md`

An AI assistant forgets everything between sessions unless you give it something to read. For a while my answer was two hand-kept files, [`todo.md` and `lessons.md`](../task-tracking/). They worked, then they stopped scaling: the lessons file grew until nobody (human or model) read all of it, and the todo file went stale the moment work moved faster than I updated it.

What I use now is a memory directory the assistant maintains itself. Claude Code has this built in. Any assistant that can read and write files in a folder can follow the same shape.

## The shape

**One fact per file.** Each memory is a small markdown file with a short header:

```markdown
---
name: review-bar-customer-harm
description: Request changes only when a customer would get something wrong; cut the rest
type: feedback
---

Request changes on a PR only where a customer could get something wrong if it merged.
Everything else is a short question in the review, or it's deleted.

**Why:** thorough reviewers always find something in new code, and each ask costs
a full round trip. I asked "are we being nitpicky?" after round seven on one PR.

**How to apply:** when triaging findings, sort by "does a customer get something
wrong?" Say plainly when a draft's asks are nitpicks.
```

**One index, loaded every session.** A single `MEMORY.md` holds one line per memory: a link and a hook. The assistant reads the index at the start of every session and opens a file only when its line looks relevant. The index never holds the content itself.

```markdown
## How to work with me
- [review bar = customer harm](feedback_review_bar.md) — request changes only for customer-facing wrongness.
- [verify absence claims](feedback_verify_absence.md) — "it doesn't exist" needs its own check.

## In flight
- [Bulk export](project_bulk_export.md) — API merged, UI in review. Decision open: row cap.
```

**Four types**, so the assistant knows how to treat each one:

| Type | What it holds |
|---|---|
| `user` | Who you are: role, expertise, preferences. |
| `feedback` | How you want the work done, including corrections. Always with the why. |
| `project` | Ongoing work that isn't recorded anywhere else: status, open decisions, what's owed. |
| `reference` | Pointers: where a dashboard, a doc or a runbook lives. |

## The rules that make it work

- **Record the why and the how-to-apply, not just the rule.** A rule without its reason gets over-applied. The reason is what lets the assistant judge an edge case.
- **Memory is a lead, not a fact.** It was true when it was written. Before acting on a memory that names a file, a flag or a status, check that it still holds.
- **Mark what's owed and what's dangerous.** I put a 🚨 on any line that carries an open obligation or a warning, so it survives a skim.
- **Use absolute dates.** "Next Thursday" is meaningless in three weeks.
- **Update, don't duplicate.** Before saving, look for the file that already covers it. Delete memories that turn out to be wrong.
- **Don't save what's already recorded.** Code structure, git history and merged work are in the repo. Memory is for what isn't written down anywhere else.
- **Prune the index.** When it gets long, move closed work and older topics to sub-index files that aren't loaded by default, and leave one line pointing at each. An index too long to read is the same failure as the lessons file.

## What I'd tell you if you're starting

Start by correcting the assistant out loud and asking it to remember the correction with the reason. That one habit builds the `feedback` set, which is the part that pays back fastest. The `project` files follow naturally once work spans more than one session.
