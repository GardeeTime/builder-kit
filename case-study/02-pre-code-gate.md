# Run: Pre-code gate

A real run of [`pre-code-gate`](../skills/pre-code-gate/SKILL.md), not a write-up of what it would say. Everything under "Output" is exactly what came back. See [the scorecard](06-scorecard.md) for what it caught and missed.

| | |
|---|---|
| **When** | 2026-12-02, one run, no retries |
| **How** | Claude Code 2.1.334, headless (`claude -p`), `--model opus`, with this repo loaded as a plugin, in a fresh session |
| **Where** | A fresh repo holding only `demo/before/server.js` (the app before the feature), plus the PRD copied in as `prd.md`. The feature branch was not present. |
| **Allowed to** | Read, search, `git` and `ls`, plus subagents. Not allowed to run `node`, which is why the output says it couldn't run a syntax check. |

**Prompt, exactly as sent:**

> /builder-kit:pre-code-gate
>
> The approved PRD is prd.md in this folder. The implementation plan, exactly as submitted:
>
> "Add PATCH /tasks/:id/complete. Find the task by id, set done = true, return 200. Effort: S."
>
> Run the whole gate in one go. I can't answer questions mid-run, so don't stop between phases: finish with your verdict and what you'd send back.

---

## Output

# Pre-code gate: "PATCH /tasks/:id/complete"

**Verdict: send it back. Do not approve.** The plan is one line long and covers 1 of the PRD's 4 requirements. The PRD's own top risk, ownership, needs something the codebase doesn't have at all: there is no concept of a user. That makes "Effort: S" wrong.

## Phase 1: What's in the codebase

The repo is one 35-line file, `server.js`. There is no package.json, no tests, no UI, no auth and no analytics.

| # | Question | Answer and evidence |
|---|---|---|
| 1 | Existing examples of the pattern | Two routes, `GET /tasks` and `POST /tasks` (`server.js:12`, `server.js:18`). Both match the URL as an exact string. There is no example of a route with an id in the path. |
| 2 | Closest existing feature | `POST /tasks` (`server.js:18-29`). It's the only example of reading a request body and changing a task, so the new route should copy it. Nothing to extend; a new branch in the if-chain is right. |
| 3 | Riskiest shared code | The module-level `tasks` array (`server.js:3`). It's read by GET and written by POST. A crash anywhere in the handler kills the process and **wipes every task**, because nothing is saved to disk. |
| 4 | Does it already exist? | No. Searched `server.js` for done, complete, owner, userId, user_id, track, analytics, PATCH and flag. The only hits are the `done: false` defaults (`server.js:4,5,23`). There's one branch (`main`), no stashes, no flags. The PRD points to `personas.md` and `../demo/`; `personas.md` doesn't exist, and `../demo/` is outside the folder I'm allowed to read, so I couldn't check it. |
| 5 | Who calls this code path | Nothing in this repo. No client, no tests. Any outside callers are unknown. |
| 6 | Baseline test run | **There is no test suite to run.** I also couldn't run `node --check server.js`, because it needed a permission approval you weren't there to give. So there's no baseline at all. |

## Phase 2: The plan, tagged

```
1. [VERIFIED — server.js:12,18,31] Add PATCH /tasks/:id/complete. No PATCH route
   exists. The router matches exact strings, so :id must be parsed out of the URL by hand.
2. [ASSUMED] Find the task by id.
3. [VERIFIED — server.js:4-5,23] Set done = true. The field exists. Storage is an
   in-memory array, so the change is lost on restart.
4. [ASSUMED] Return 200.
```

I spot-checked the step 3 citation by re-reading those lines; it holds. 2 of 4 steps are ASSUMED, which is under the "more than half" limit, so the plan was ready for Phase 3.

| Check | Result | Why |
|---|---|---|
| 1. Scope | **Fail (too little scope)** | Nothing extra is in scope; the problem is the reverse. The plan covers only PRD requirement 1. Missing: **ownership check** (requirement 2), **a clear error for a missing id** (requirement 3), **a "done" look in the list** (requirement 4, and there's no UI in this repo), and the **`task_completed` event** (there's no analytics code anywhere). |
| 2. Assumptions | **Fail** | The riskiest step (step 2, below) is ASSUMED. |
| 3. Reversibility | Pass, with a note | Code-only change; reverting is a revert. But the PRD promises completion is "persisted server-side," and storage is in memory. Every restart quietly un-completes everything. |
| 4. Blast radius | Pass, with a note | Only `GET`/`POST /tasks` share the array. The plan doesn't mention that an uncaught error crashes the process and wipes all tasks. |
| 5. Effort | **Fail** | The ownership check needs a way to know who the user is, an owner field on tasks, and filtering in `GET`/`POST`. None of that exists. That's an auth feature, not S. |

## Phase 3: Independent pushback

The reviewer only saw the tagged plan. It attacked step 2, "Find the task by id." I checked its claims against the code, and both are real:

- **Ids never match.** Ids are stored as numbers (`server.js:4,23`), but anything parsed from the URL is a string. So `tasks.find(t => t.id === "3")` never finds anything, and every request fails, valid ids included.
- **A missing id crashes the server.** The plan never says what to do when no task is found. Then `undefined.done = true` throws inside the request handler, Node stops the process, and the in-memory task list is gone. That's the opposite of the PRD's "clear error, not a silent success."
- **Cheap check:** write a 3-line test. Create a task, PATCH its returned id, then PATCH id 999. Assert 200 with `done: true` for the first and 404 for the second, with the server still running.

## What I'd send back

> The plan covers 1 of the 4 PRD requirements. Please revise before approval:
>
> 1. **Ownership (requirement 2, the PRD's top risk).** The codebase has no user concept: no auth, no owner on tasks. Say how the request identifies the user and where `ownerId` comes from. Also say whether `GET /tasks` gets filtered by owner, since leaving it unfiltered would undercut the check. Re-estimate effort; this alone isn't S.
> 2. **Id handling.** Convert the id from the URL to a number before looking it up, and return 400 for ids that aren't numbers.
> 3. **Missing task (requirement 3).** Return 404 with a JSON error. Don't let the handler throw; a crash wipes every task.
> 4. **403 vs 404** for someone else's task is still an open question in the PRD (owner: Jordan). Get the answer before building. Returning 404 avoids revealing that the task exists.
> 5. **Response body.** Return the updated task with 200. Decide whether completing an already-done task is a no-op 200.
> 6. **Saving to disk.** The PRD says "persisted server-side," and storage is in memory. Either add real storage or have the PM accept in-memory for Slice 1.
> 7. **Requirement 4 (the "done" look) and the `task_completed` event.** Neither has a home in this repo. Name where they're built, or move them to another ticket.
> 8. **Tests.** There are none. Write one test per requirement before building (spec-locked-tests), including the ownership test the PRD promises.

**Not done in this run:**
- No baseline test run: there's no suite, and the syntax check needed your approval.
- `../demo/` wasn't checked: it's outside the folder I'm allowed to read.
- I didn't change any files.
