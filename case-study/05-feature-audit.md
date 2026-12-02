# Run: Feature audit: production readiness + red team

A real run of [`feature-audit`](../skills/feature-audit/SKILL.md), not a write-up of what it would say. Everything under "Output" is exactly what came back. See [the scorecard](06-scorecard.md) for what it caught and missed.

| | |
|---|---|
| **When** | 2026-12-02, one run, no retries |
| **How** | Claude Code 2.1.334, headless (`claude -p`), `--model opus`, with this repo loaded as a plugin, in a fresh session |
| **Where** | A clone of the demo repo on `feature/complete-task`. No PRD: the skill deliberately gives its auditors only the diff and the code. |
| **Allowed to** | Read, search, any shell command (the red-team audit has to boot the server and send requests), plus subagents. |

**Prompt, exactly as sent:**

> /builder-kit:feature-audit
>
> Run two audits on this branch: production and red-team. Phase 1 only. Don't fix anything, and don't wait for me before consolidating: give me the consolidated report.

---

## Output

Both audits (production readiness and red team) are running in the background. I'll write the consolidated report once both finish.

The production readiness audit is done. The red-team audit is still running, and I'll consolidate both into one report when it finishes.

# Feature audit: `feature/complete-task` (production readiness + red team)

**Scope:** one file (`server.js`), 12 lines added. The branch adds `PATCH /tasks/:id/complete`. Nothing was modified or committed. The red-team server was stopped, port 3000 is free, and `git status` is clean.

## 1. Executive summary
The branch adds a small endpoint that marks a task as complete. The code is clean and handles replays, double-clicks and tampered request bodies correctly. However, it tells callers "success" even when the task doesn't exist. Its success response also says it contains data but is empty, which breaks any app that tries to read it. Separately, an older part of the app can be crashed by one malformed request, which takes the new feature down with it. All of these are small fixes.

## 2. Readiness: 🔴 RED
It becomes YELLOW once #1 to #3 are fixed. Tests, auth and persistence remain gaps after that.

## 3. Effort: **S**
That covers the code fixes. It becomes **M** if adding a test harness is included.

## 4. Consolidated issues

| # | Severity | Audit | Area | File:Line | Issue | Fix Approach | Effort |
|---|---|---|---|---|---|---|---|
| 1 | MUST FIX | [Prod][RedTeam] ✅proven | Error handling | server.js:34-39 | Completing a task that doesn't exist returns `200 OK` and changes nothing. Proven with ids 999, 0 and a 20-digit id. This breaks the repo's own `404 {error}` convention. | Return `404 {"error":"not found"}` when no task is found | S |
| 2 | MUST FIX | [Prod][RedTeam] ✅proven | API contract | server.js:10, 38-39 | The success response is labelled JSON but has an empty body. Reading it as JSON (what `fetch().json()` does) throws `Unexpected end of JSON input`. | Return the updated task as JSON, matching what POST returns, or use 204 (see decision A) | S |
| 3 | MUST FIX *(pre-existing)* | [RedTeam] ✅proven, [Prod] | Stability | server.js:22 | One `POST /tasks` with malformed JSON throws an uncaught exception and **kills the server process**. That takes the new endpoint down and wipes all in-memory data. | Wrap the parse in try/catch and return 400. Consider a top-level error guard too. | S |
| 4 | SHOULD FIX | [Prod] | Tests | n/a | There is no test runner and no tests, so the new endpoint ships unverified. | Add `node:test` (no dependencies). `server.js` needs to export the server or accept a port. | M |
| 5 | SHOULD FIX *(pre-existing)* | [RedTeam] ✅proven, [Prod] | Validation | server.js:22-24 | `POST /tasks` with `{}` stores a task that has no title. | Require `title` to be a non-empty string, otherwise return 400 | S |
| 6 | NICE TO HAVE | [Prod][RedTeam] ✅proven | Routing | server.js:31 | `/tasks/1/complete?x=1` and a trailing `/` return 404. This matches how the existing routes behave. | Match routes on the parsed pathname (see decision C) | S |
| 7 | NICE TO HAVE | [Prod] | Conventions | server.js:31-32 | Using the wrong HTTP method on this path returns 404 instead of 405. This also matches the existing routes. | Leave as is, or add 405 handling across the app later | S |
| 8 | NICE TO HAVE *(pre-existing)* | [Prod] | Deployment | server.js:47 | The port is hardcoded to 3000. | `process.env.PORT \|\| 3000` | S |
| 9 | NICE TO HAVE *(pre-existing)* | [Prod][RedTeam] | Security | server.js:9-45 | There is no auth, so anyone who can reach the server can complete any task. Red team could not test swapping in another user's id because the app has no users. | Needs an architecture decision (see D) | M-L |
| 10 | NICE TO HAVE *(pre-existing)* | [Prod] | Data | server.js:3-7 | Tasks are held in memory, so completions are lost on restart. | Needs a persistence decision (see D) | L |

**Proven safe by red team:** replay, double-submit, concurrent requests, ids that aren't numbers (`abc`, `-1` return 404), and tampered request bodies (ignored).

## 5. Conflicting recommendations
- **Malformed-JSON crash (#3):** Production marked it NICE TO HAVE because it's pre-existing and outside the diff. Red team marked it MUST FIX because it proved one request kills the process. **I sided with red team.** The new endpoint can't be more reliable than the process it runs in. If you want to keep this PR strictly to its diff, a separate PR would also work.
- **Missing title (#5):** Production said NICE TO HAVE and red team said MUST FIX. I split the difference at SHOULD FIX, since it corrupts data but doesn't take anything down.
- **Query strings (#6):** Production said SHOULD FIX and red team said NICE TO HAVE. I used NICE TO HAVE because the behaviour matches the existing routes.

## 6. Decisions needing team input
- **A. Success response:** return `200` with the updated task (both auditors lean this way, and it matches POST) or `204 No Content`? If 204, the JSON Content-Type header should be dropped.
- **B. Completing a task that's already complete:** keep the current idempotent `200`, which both auditors recommend, or return `409`?
- **C. Un-completing:** is completion permanent? If not, the options are `/uncomplete`, a toggle, or a general `PATCH /tasks/:id {done}`. The general PATCH may be a better long-term shape than the current verb-style URL. Related: should routing match on the parsed pathname everywhere?
- **D. Auth and persistence:** these must be decided before any real deployment. They are outside this branch's scope.

## 7. Critical-path tests before merge
1. `PATCH /tasks/1/complete` returns 200 with a JSON body showing `done: true` (or 204, per A), and `GET /tasks` then shows task 1 as done.
2. `PATCH /tasks/999/complete` returns 404 `{error}`, and no task changes.
3. Completing a task twice returns the outcome chosen in B, with state unchanged.
4. `PATCH /tasks/abc/complete` returns 404.
5. Completing task 1 leaves task 2 untouched.
6. `POST /tasks` with `{bad` returns 400, and the server still answers the next request.
7. `POST /tasks` with `{}` returns 400.
8. Regression: `GET /tasks` and `POST /tasks` still behave as before.

---

I haven't fixed anything. To start fixing, approve or skip items by number, for example: "fix all MUST FIX, do #4 and #5, skip the rest." Please also answer decisions A and B, because they decide how #2 gets fixed.
