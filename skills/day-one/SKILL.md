---
name: day-one
description: "Set this kit up for a new company or a new codebase: learn how the team actually ships by reading the repos, ask only what can't be read, write a private profile the other skills use, and draft working rules for your own CLAUDE.md. Use when starting a new job, joining a new team, pointing the kit at a new codebase, or when asked to 'set up builder-kit' or 'fill in the placeholders'."
argument-hint: "[org/repo ...] (empty = the repo you're in)"
---

# Day One

You've just been given access to a codebase you didn't build, at a company whose habits you don't know yet. This skill does the reading for you, asks you the handful of things that aren't written down anywhere, and leaves you with three things:

1. **A private profile** that `product-lens-pr-review` and `review-queue` read, so you never edit a placeholder by hand.
2. **A short brief on how this team ships**, with the questions worth asking a person in your first week.
3. **A draft of working rules** for your own `CLAUDE.md` or `AGENTS.md`, for you to accept, edit or throw away.

It is read-only everywhere except the two files it writes for you, and it writes neither without showing you first.

Arguments: `$ARGUMENTS` (repos to learn; empty means the repository you're in).

## Before anything else: are you allowed to do this?

Ask this first, and stop if the answer is no or "I don't know":

> Does this company allow AI assistants on its code, and is this tool on the approved list?

A new hire who pastes the codebase into an unapproved tool on day one has a different kind of first week. If they don't know, the right next step is asking their manager or reading the security policy, not running this skill.

Then hold to these throughout:

- **Read-only.** No commits, no pushes, no comments, no branch checkouts in a working clone, no changes to any company repo. That includes not adding a `CLAUDE.md` to a company repo: that's a team decision, so it goes in the brief as a suggestion.
- **No secrets.** Never open `.env` files, key files, credential stores or CI secret values. Knowing that a secret *exists* is enough.
- **The profile is private.** It describes a company's internals. It lives outside every repository and is never committed, pasted into a public place, or carried to the next job.

## 1. Read what's written down

Do all of this before asking the person anything. For each repo:

| What to learn | Where to look |
|---|---|
| Who you are here | `gh api user --jq .login` |
| How work gets merged | `gh api repos/<org>/<repo>/rulesets` and `gh api repos/<org>/<repo>/branches/<default>/protection`. Note required approvals, whether a push dismisses approvals, and whether the last push needs someone else's approval. These three decide what a comment, an approval and a change request each *do* here. |
| What the team asks of a PR | The PR template, `CONTRIBUTING`, `CODEOWNERS`, and any `CLAUDE.md` or `AGENTS.md` already in the repo. An existing agent file is the team's own rules: read it closely and never contradict it. |
| How reviews really go | The last 20 merged PRs: who reviews whom, how long reviews are, how many rounds, how long to merge. `gh pr list --state merged --limit 20 --json number,title,author,reviews,createdAt,mergedAt` |
| How code reaches users | CI workflow files: what runs on a PR, what deploys, and whether a deploy is automatic on merge or started by a person. Feature-flag tooling, if any. |
| How to run and test it | The README, setup scripts, the test command, and whether the suite passes on the default branch today. |
| How the product is measured | Search for the analytics library and for a wrapper around it. Find where event names are defined, and the naming pattern they follow. |
| Where tickets live | Ticket-id patterns in branch names, PR titles and commit messages. |
| Which repos travel together | Recent PRs in different repos that share a ticket id or a branch name. |

Read enough to answer; this is not an audit. If something isn't there, record that it isn't there. Absence is a finding: "no PR template" and "no tests run on PRs" are both worth knowing on day one. Check an absence the same way you'd check a presence, by looking in the other places it could be.

## 2. Ask what isn't written down

One batch, short, with what you found filled in so the person only corrects it:

- **Who uses this product, and how technical are they?** Be specific: "restaurant managers, on a phone, mid-shift" is useful, "users" is not.
- **Which two or three tools do those users live in every day?** Design gets judged next to these.
- **What are the strategic bets right now?** The features where you'd always want to know whether people use them.
- **Anything found in step 1 that looked wrong or surprising.** "I see approvals are dismissed on every push. Is that intended?"

If they don't know an answer yet, which is normal in week one, write "not known yet" and put it on the list of questions for a person. Never guess a company fact.

## 3. Write the profile

Show the draft, get a yes, then write it to `~/.claude/builder-kit/profile.md`, or to a path the person names. If the path is inside a git repository, stop and say so.

```markdown
# Builder Kit profile: <company or team>
_Written <date>. Private. Not for any repository._

## For the review skills
- **Users:** <who, and how technical>
- **Comparable tools:** <two or three>
- **Repos that travel together:** <list>
- **Tracker:** <tool, and what a ticket id looks like>
- **Analytics:** <tool, the wrapper to use, where events are defined, the naming pattern>
- **Strategic features:** <list>
- **My GitHub login:** <login>

## How merging works here
- Required approvals: <n>. Push dismisses approvals: <yes/no>. Last push needs another approver: <yes/no>.
- So: <one line on what COMMENT, APPROVE and REQUEST_CHANGES each do in this repo>.
- Deploys: <automatic on merge / started by a person, and by whom>.

## Not known yet
- <each open question, and who could answer it>
```

## 4. Write the brief

In the conversation, not in a file unless asked. One screen:

- **How this team ships**, in five or six plain sentences. Review size and pace, what blocks a merge, how a change reaches a customer.
- **What surprised you**, good and bad, each with where you saw it.
- **Five questions for a person this week.** The ones whose answers aren't in any repo: who decides what, what happened the last time something broke, what nobody wants to touch.
- **What you'd hold off on.** A newcomer's first pull request is read differently from their tenth. Say what a sensible first one would look like here, given what the last 20 looked like.

Keep observations as observations. "Reviews average two rounds" is useful. "The review process is slow" is a judgment a new person hasn't earned yet.

## 5. Draft the working rules

Read [`working-rules.md`](working-rules.md) in this skill's folder (`${CLAUDE_SKILL_DIR}/working-rules.md`). Propose the rules that fit, adjusted to what you learned: if deploys here are automatic on merge, the rule about deploys says so. Drop any rule the team's own agent file already covers, and anything that contradicts it.

Show the result as a diff against the person's own `CLAUDE.md` or `AGENTS.md`, the personal one in their home directory and not the company's. Write it only on a yes. If they keep both files, keep them in step.

## When you're done

Say what was written and where, list what's still "not known yet," and stop. Run this again after a month: half of that list will have answers, and the profile is only useful while it's true.
