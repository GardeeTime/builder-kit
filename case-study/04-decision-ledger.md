# Run: Decision-mining ledger

A real run of [`decision-mining-ledger`](../skills/decision-mining-ledger/SKILL.md), not a write-up of what it would say. Everything under "Output" is exactly what came back. See [the scorecard](06-scorecard.md) for what it caught and missed.

| | |
|---|---|
| **When** | 2026-12-02, one run, no retries |
| **How** | Claude Code 2.1.334, headless (`claude -p`), `--model opus`, with this repo loaded as a plugin, in a fresh session |
| **Where** | The demo repo built by `demo/setup.sh`, on `feature/complete-task`. The PRD was sitting in the folder as an untracked `prd.md`, but the prompt did not point at it. |
| **Allowed to** | Read, search, `git` and `ls`, plus subagents. |

**Prompt, exactly as sent:**

> /builder-kit:decision-mining-ledger
>
> Mine git diff main..HEAD on this repo. I can't answer questions mid-run, so give me the finished ledger.

---

## Output

## Decision ledger: `feature/complete-task` vs `main`

The only file changed is `server.js`: a new `PATCH /tasks/:id/complete` endpoint. A subagent mined it and I checked each finding against the code. I found 5 decisions. Every box is left blank for you to tick.

| # | Where | The Decision (as a question) | Ships Today If Left Alone | Approve / Reject | Notes |
|---|-------|-------------------------------|----------------------------|-------------------|-------|
| 1 | `server.js:35-38` | If someone tries to complete a task that doesn't exist (wrong ID, or already deleted), the endpoint reports success and does nothing. The alternative is a "not found" error, the way every other unknown request is treated. Approve reporting success, or should a missing task return "not found"? | The app tells the user the task was completed, but nothing changed. A stale or mistyped ID fails with no sign that anything went wrong. | [ ] Approve &nbsp; [ ] Reject | This is close to a bug. It's listed here because the result looks plausible. |
| 2 | `server.js:36` | If the task is already complete, completing it again reports success with no change. The alternatives are telling the caller it was already done, or rejecting the request. Approve treating a repeat completion as a quiet success? | Double-clicks and retries are harmless, and the app can't tell "just completed" from "was already complete." | [ ] Approve &nbsp; [ ] Reject | |
| 3 | `server.js:32-41` | Completing is one-way: this endpoint can only mark a task done. There's no way to un-complete it, and anything sent in the request is ignored. The alternatives are a matching "reopen" action, or letting the request set done or not done. Approve one-way completion for this release? | A task completed by mistake stays complete. There's no undo through the API. | [ ] Approve &nbsp; [ ] Reject | Worth checking against the untracked `prd.md`. |
| 4 | `server.js:38-39` | After a successful completion, the response is empty. It doesn't send back the updated task, though creating a task does send back the new task. Approve the empty response, or should it return the updated task? | The app has to re-fetch the task list, or assume success, to show the new state. | [ ] Approve &nbsp; [ ] Reject | |
| 5 | `server.js:32` | If someone calls the complete URL with the wrong request type (for example, a POST instead of a PATCH), they get the generic "not found" error. The alternative is an error saying that request type isn't supported. Approve the generic "not found"? | An engineer making an integration mistake is told the URL doesn't exist, which is misleading but harmless. | [ ] Approve &nbsp; [ ] Reject | This only affects engineers calling the API, not end users. |

**Left out on purpose:** two choices the subagent found that I don't think are real product calls. Leading zeros in an ID (`007`) are treated as task 7, and the URL has to match exactly (a trailing slash gets "not found"). Both are standard behavior.

Nothing was edited or posted. If you want this ledger on the PR as its own comment, tell me the PR number and I'll post it.
