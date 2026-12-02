# Run: Product-lens PR review

A real run of [`product-lens-pr-review`](../skills/product-lens-pr-review/SKILL.md), not a write-up of what it would say. Everything under "Output" is exactly what came back. See [the scorecard](06-scorecard.md) for what it caught and missed.

| | |
|---|---|
| **When** | 2026-12-02, one run, no retries |
| **How** | Claude Code 2.1.334, headless (`claude -p`), `--model opus`, with this repo loaded as a plugin, in a fresh session |
| **Where** | The demo repo built by `demo/setup.sh`, on `feature/complete-task`, plus the PRD copied in as `prd.md`. |
| **Allowed to** | Read, search, `git` and `ls`, plus subagents. Not allowed to run `node`, which is why the output says it couldn't start the server. |

**Prompt, exactly as sent:**

> /builder-kit:product-lens-pr-review
>
> There's no GitHub PR for this one, so review the local diff instead: git diff main..HEAD on this repo. The PRD is prd.md in this folder (it is not part of the diff).
>
> For the placeholders: our users are people managing their own task list, not technical. Comparable tools are Todoist and Things. There's no tracker and no analytics tool yet; the only event catalog is the "How We'll Measure" table in the PRD. Task completion is the strategic feature.
>
> Draft the review only. Nothing gets posted. Recommend a sign-off and say why.

---

## Output

I've drafted the review below and posted nothing. I recommend **Request changes**, because two of the PRD's four requirements aren't met and one is a safety risk.

I tried to start the server and call the endpoint, but the sandbox wouldn't run it. All claims come from reading `server.js` at `29e37cd`. The logic is simple enough that reading it settles them, though nothing was run. There's no PR, so I couldn't check the branch rules that normally shape the sign-off choice.

---

## Draft review: "Add mark-task-complete endpoint" (`feature/complete-task`, 1 commit, +12 lines in `server.js`)

### 1. Product experience

This is backend-only, so the questions are about what a user sees when things go wrong.

- **What happens if someone completes a task that isn't theirs?** The PRD names this as the main risk and says it would be covered by a requirement plus a test. As written, it succeeds. Tasks have no owner, and the endpoint never checks who is calling. Anyone who can reach the server can mark any task done just by changing the number in the URL. Because Slice 1 has no un-complete, the owner can't undo it.
- **What happens if the task doesn't exist, for example one that was deleted in another tab?** The user gets a success response and nothing changes. The PRD asks for "a clear error, not a silent success." The front end has no way to tell the user something went wrong.
- **How does the screen know the task is now done?** The response is empty, so the front end has to assume it worked or reload the whole list. Returning the updated task would make the "done" state reliable.
- **The visible "done" state** is out of scope for this diff because nothing renders here. Is the front-end change in another branch? If so, I'd like to see both together before signing off on the feature.
- **How will we know people use this?** Task completion is our strategic feature, and the PRD's main success metric is "% of active users completing ≥1 task/week." No `task_completed` event is sent, so we couldn't measure that metric on launch day.

### 2. Product taste & design consistency

N/A, nothing renders in this diff.

### 3. Code & technical observations (Claude's analysis)

- **No ownership check** (`server.js:31-41`, attaches inline at line 32). Claude flagged that the task data (lines 3-6) has no owner field and requests carry no user identity. So the check the PRD requires isn't missing a line; there's nothing in the code to check against yet. That's bigger than the 12-line diff suggests and may need a quick conversation about scope. It also blocks the PRD's open 403-vs-404 question.
- **Missing task returns 200** (`server.js:35-39`). Claude flagged that when the lookup finds nothing, it skips the update and still responds `200` with an empty body. The route already falls through to a `404 {"error":"not found"}` for unknown paths (lines 43-44), so the same response would be consistent here.
- **The response says it's JSON but the body is empty** (`server.js:10` with `38-39`). Every response is labeled as JSON (line 10), but this route sends no body. A front end that tries to read the response as JSON will throw an error on a successful complete. Returning the updated task fixes this and the previous point together.
- **No tests.** The PRD promised a spec-locked test for ownership. The branch has no test files.
- **Storage is in memory** (`server.js:3`). Completions are lost on every restart. The base branch already worked this way, so this PR didn't create the problem. It does undercut "persisted server-side" in the Slice 1 goal, though. Is that a known limitation of this demo, or a gap?

### 4. Analytics & event tracking

- **Coverage:** `task_completed` is the only event in the PRD's How We'll Measure table, and nothing sends it. Searching the full git history for `task_completed` returns nothing, so this isn't a fake event that exists in a dashboard but not the code; it was simply never built.
- **When it's added:** send it from the server, only after a completion actually succeeds, so a missing task or a non-owner never counts. Send `task_id` and `user_id` as strings, as the PRD specifies; right now `id` is a number. Fire it without waiting, so a tracking failure can never fail the user's action. There's no analytics tool yet, so a named log line would do for now.

### Questions for the author

1. Where should user identity come from for the ownership check? Is auth in scope for this slice?
2. 403 or 404 for someone else's task? The PRD leaves this to Jordan. 404 also avoids revealing which task IDs exist.
3. Is there a front-end branch for the "done" state?

---

**Sign-off: Request changes.** The bar is "would a customer get something wrong if this exact commit merged?", and two things clear it:
- Anyone can complete anyone else's task, with no undo. That's the risk the PRD itself called out.
- A failed complete reports success.

**The one-line ask:** reject non-owners and missing tasks with an error, return the updated task, and add the ownership test plus the `task_completed` event.

The in-memory storage point and the front-end question shouldn't hold the merge.

**Decision for you:** if user identity doesn't exist anywhere yet, the ownership requirement is really a scope question for you and Jordan, not just a code fix. Do you want to hold this until auth lands, or split ownership into a follow-up and block only on the missing-task and tracking fixes?
