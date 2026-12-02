# Scorecard: what the runs caught and what they missed

[`demo/`](../demo/) ships a 12-line feature with three gaps planted in it. The [PRD](01-prd.md) names all three as requirements, and the code meets none of them:

1. **Ownership.** Anyone can complete anyone else's task. Nothing checks who is calling.
2. **Silent success.** Completing a task that doesn't exist returns `200`, as if it worked.
3. **No measurement.** The `task_completed` event the PRD's success metric depends on is never sent.

Four skills were each run once, in a fresh session, on 2026-12-02. This is how they did.

| Skill | Given the PRD? | 1. Ownership | 2. Silent success | 3. No event |
|---|---|---|---|---|
| [Pre-code gate](02-pre-code-gate.md) (ran on the plan, before any code) | Yes | **Caught.** Called it the top risk and said the "S" estimate was wrong because the app has no concept of a user. | **Caught the gap, wrong about the form.** It saw the plan never says what happens for a missing task, but predicted a crash. The code that was actually written returns a silent `200`. | **Caught.** |
| [PR review](03-pr-review.md) | Yes | **Caught**, as a reason to request changes. | **Caught**, as a reason to request changes. | **Caught.** |
| [Decision ledger](04-decision-ledger.md) | No | **Missed.** Five decisions listed, and "anyone can complete any task" is not one of them. | **Caught**, as decision 1. | Not its job: it reads what the code decided, and an event that was never written isn't in the diff. |
| [Feature audit](05-feature-audit.md) (production + red team) | No, by design | **Under-rated.** Listed last, as "nice to have, pre-existing." The red team said it couldn't test swapping in another user's id because the app has no users. | **Caught and proven** by sending real requests. | **Missed.** Nothing in the code or the diff says an event should exist. |

## What I take from it

**The worst gap was only treated as serious by the skills that had the PRD.** Ownership isn't a bug in the diff. It's something the diff doesn't contain. The two skills that read the spec called it a blocker. The two that read only the code either missed it or filed it under "nice to have," and from where they stood that was a fair reading: the app had no auth before this branch either. If there is one lesson in this folder, it's that a review without the requirements can tell you the code is wrong, but not that it's incomplete.

**Running the code found things reading it didn't.** The red-team audit proved that the endpoint's empty "JSON" response throws in any client that tries to parse it, and it found a crash nobody planted: one malformed `POST /tasks` kills the server and wipes every task. That bug was in the app before the feature existed, and it wasn't one of the three planted gaps.

**The cheapest catch was the earliest.** The pre-code gate flagged ownership from a one-line plan, before there was any code to review.

**The decision ledger missed the thing it exists to find.** Leaving an endpoint open to everyone is a product decision, and surfacing those is the skill's whole job. I had already stopped using it, and this run doesn't argue for bringing it back.

**Two of these four are skills I've retired.** The decision ledger and the feature audit are both in the README's retired list. I ran them anyway, because a case study that only shows the tools I kept would be a sales pitch. The audit's red-team pass is the one retired piece that found something nothing else did.

## What this is not

- **One run each.** Model output varies. Run it again and the wording will differ, and a finding may too. Four runs on a 12-line diff are an illustration, not a benchmark.
- **A toy app.** No auth, no database, no frontend. Real codebases are where these skills earn or lose their keep.
- **Not the first attempt for the pre-code gate.** The first run was thrown away because the copy of the repo I gave it still contained the finished feature branch, so it could read the code it was supposed to be reviewing a plan for. The run published here used a clean copy.
- **Prompts written by someone who knew the answers.** They're printed in full at the top of each run so you can judge whether they led the witness.

Try it yourself: `demo/setup.sh` builds the same branch in a few seconds.
