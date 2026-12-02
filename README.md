# Builder Kit

**A working product manager's toolkit for shipping real, production code with AI.**

I'm a Director of Product, not an engineer by training. I've shipped real PRs to production anyway: planned with a PRD, built with an AI assistant, reviewed and merged by an actual engineering team. I wrote about how that started [here](https://www.backstroke.com/blog/just-a-pm-who-shipped-to-production).

This repo is the toolkit that came out of doing that repeatedly, and then cutting what didn't earn its keep. It holds the PRD format that makes me validate before I build, the review process that keeps me useful without pretending to be an engineer, the way I give an assistant a memory, and the Claude Code skills that catch what I'd miss on my own.

None of it is tied to one company or stack. Grab whatever's useful, whether you're a PM trying to close the gap between "we should build this" and "here's what users think," or an engineer trying to give your product partner a real, safe way to ship.

**Star it if it's useful. Fork it if you want to make it yours. PR it if you've built something better.**

## The one thing I'd pass on

I built a long PR review skill: a finding engine, confidence filters, a verifier per finding, two agents refuting every blocker, a length cap. Then I measured it against the reviews I wrote before any of that existed. The short version posted three findings and all three were fixed. The long version posted about fifteen and four were acted on.

So I cut 70% of it. [The skill opens with that story](skills/product-lens-pr-review/SKILL.md#why-this-is-short), because most of the machinery was regulating its own noise. With a capable model, the guardrails are worth less than the priority order.

That measurement is the standard for everything else here, and not everything has met it. Four of the skills in this repo are ones I've stopped using, and they're labeled that way below.

## The workflow this toolkit supports

0. **On day one, learn how the team ships.** [`day-one`](skills/day-one/SKILL.md) reads the repos, asks what isn't written down, and sets the rest of this kit up for where you actually work.
1. **Think out loud first.** Voice mode, a notes app, or superpowers' `brainstorming`. Get the shape of the problem out of your head before you write anything down formally.
2. **Draft a PRD, then pressure-test it with AI.** [`prds/prd-template.md`](prds/prd-template.md) forces a validation step *before* anyone writes code.
3. **Write the plan, then try to break it.** I draft the implementation plan with [superpowers](https://github.com/obra/superpowers)' `writing-plans`. Then [`blast-radius-gate`](skills/blast-radius-gate/SKILL.md) maps what else shares the code the plan touches and decides whether an engineer needs to pair with me before anything is built, and [`pre-code-gate`](skills/pre-code-gate/SKILL.md) interrogates the codebase and has an independent pass attack the plan's weakest assumption.
4. **Read the plan like you mean it.** The gates produce evidence. Approving the plan is still my call.
5. **Show the design before the code, for anything a customer sees.** A picture agreed first is cheaper than a review round spent finding out we wanted something else. This one is a rule, not a skill: see the [working rules](skills/day-one/working-rules.md).
6. **Review other people's work like a product person, not a linter.** [`product-lens-pr-review`](skills/product-lens-pr-review/SKILL.md) puts what the user experiences first and the code third. Every technical claim is checked against the code, findings go on the lines they're about, and you name the sign-off. [`review-queue`](skills/review-queue/SKILL.md) runs that across everything waiting on you, and has an independent agent try to refute the findings before you see them.

The core idea underneath all of it: the bottleneck in most product orgs isn't ideas. It's the time between "here's what I think we should build" and "here's what happened when users touched it." See [`case-study/`](case-study/) for four skills run for real on one small feature, with the unedited output and a scorecard of what each caught and missed.

## What's inside

### Skills I use

| Skill | What it does | Where it stands |
|---|---|---|
| [`product-lens-pr-review`](skills/product-lens-pr-review/SKILL.md) | Reviews someone else's PR in four sections: user experience, design, verified AI code findings, analytics. | Measured, and cut by 70% because of it. |
| [`review-queue`](skills/review-queue/SKILL.md) | Works every PR waiting on your review in one pass, with an independent double-check and one decision list. | In daily use. |
| [`blast-radius-gate`](skills/blast-radius-gate/SKILL.md) | Maps lateral risk and sets a pairing rule before anything is built. | In use, not yet measured. |
| [`pre-code-gate`](skills/pre-code-gate/SKILL.md) | Interrogates the codebase and attacks the plan before you approve it. | In use, not yet measured. |
| [`schema-scrub`](skills/schema-scrub/SKILL.md) | Cleans a Rails `schema.rb` so a migration PR holds only its own changes. | In use. Rails only. |
| [`portfolio-keeper`](skills/portfolio-keeper/SKILL.md) | Keeps a private record of what you shipped, and scrubs it before you share it. | In use. |
| [`day-one`](skills/day-one/SKILL.md) | Sets the kit up for a new company or codebase: a private profile, a brief on how the team ships, and draft working rules. | New. Tested, not yet used at a new job. |

### Skills I've retired

I built these, and I don't use them anymore. They still install and still run. I'm leaving them in, labeled, because a toolkit that only ever grows is lying about how the work goes.

| Skill | What it does | Why it's here |
|---|---|---|
| [`feature-audit`](skills/feature-audit/SKILL.md) | Seven audits of a branch you built yourself, including a red-team pass that attacks the running app. | I leaned on it early. The models improved enough that I stopped reaching for it. The red-team pass is the part I'd look at first if you want one piece. |
| [`decision-mining-ledger`](skills/decision-mining-ledger/SKILL.md) | Surfaces product decisions buried in a diff. | Not part of how I work. In the case study it missed the most serious gap. |
| [`spec-locked-tests`](skills/spec-locked-tests/SKILL.md) | Turns PRD requirements into failing tests before the code exists. | Not part of how I work. |
| [`pre-merge-handoff-gate`](skills/pre-merge-handoff-gate/SKILL.md) | Checks the process happened, and drafts an ownership contract for the handoff. | Not part of how I work. |

### Everything else

| Folder | What it is |
|---|---|
| [`prds/`](prds/) | A PRD template built around a "Validation Before Build" gate and a "Champagne Feedback" launch step, so you don't spend three weeks on a bet nobody asked for. |
| [`rules/`](rules/) | The standing rules I give an assistant, each one earned by getting it wrong first. `day-one` drafts the ones that fit into your own `CLAUDE.md` or `AGENTS.md`. |
| [`memory/`](memory/) | How I give an assistant a memory across sessions: one fact per file, one index, and the rules that keep it from rotting. |
| [`task-tracking/`](task-tracking/) | The `todo.md` and `lessons.md` templates I used before that. Retired in my own practice, still a fine place to start. |
| [`case-study/`](case-study/) | Four skills run for real against the diff in `demo/`: the exact prompts, the unedited output, and a scorecard of what each caught and missed. One of them missed the worst gap. |
| [`demo/`](demo/) | A tiny runnable feature branch (`./setup.sh`, no `npm install`) with a real seeded bug. Point a skill at it and get real output in a couple of minutes. |

## How to use it

**As a Claude Code plugin** (all the skills, one step, on Claude Code 2.1.275 or later):

```
/plugin install builder-kit --marketplace GardeeTime/builder-kit
```

On an older version, add the marketplace and then install from it:

```
/plugin marketplace add GardeeTime/builder-kit
/plugin install builder-kit@gardeetime
```

Skills then show up as `/builder-kit:product-lens-pr-review`, `/builder-kit:review-queue`, and so on.

**One skill at a time:** copy its folder (for example `skills/product-lens-pr-review/`) into `~/.claude/skills/` for yourself, or into a project's `.claude/skills/` to share it with your team.

**Start with `/builder-kit:day-one`.** It reads how your team actually ships, asks you the few things that aren't written down (who your users are, what they compare you to, what the strategic bets are), and writes a private profile the review skills use. It also drafts working rules for your own `CLAUDE.md`. It asks first whether your company allows AI assistants on its code, and it changes nothing in any company repo.

**Docs** (`prds/`, `rules/`, `memory/`, `task-tracking/`): copy the file into your own repo or notes tool and make it yours.

## How I actually work with AI (the short version)

- **Simplicity first.** Every change as small as it can be. Before adding anything, quote what was literally asked for.
- **Plan before acting.** For anything non-trivial, the plan gets read and attacked before a line of code is written.
- **Verify before saying it.** "It compiles" isn't "it works." A subagent's summary is a lead, not a finding. A claim that something *doesn't* exist needs its own check.
- **The human makes the calls.** The assistant recommends one option and says why. Sign-offs, deploys and anything irreversible wait for an explicit yes.
- **Measure the process too.** If a rule never fires, delete it. If a skill produces more output and less action, cut it.

The full list, with what went wrong to earn each one, is in the [working rules](skills/day-one/working-rules.md).

## What I use alongside it

This kit is not my whole setup. A lot of my day runs on [**superpowers**](https://github.com/obra/superpowers), which isn't mine. The four skills I lean on most:

- **`brainstorming`**: shaping an idea before anything gets built.
- **`writing-plans`**: turning a spec into a step-by-step plan. My two gates run on what it produces.
- **`systematic-debugging`**: finding the root cause instead of patching the symptom.
- **`receiving-code-review`**: working through feedback on my own PRs without just agreeing with all of it.

One caution from experience: a big skill library pulls you toward more process, because there is always a skill that could apply. That pull is part of how my review skill grew machinery it didn't need. Use the skills, and keep asking whether each one is earning its place.

Also useful, all from the official Claude Code plugin marketplace (`claude-plugins-official`), which carries superpowers too:
- **`frontend-design`**: guidance for building UI that doesn't look like a template default.
- **`claude-md-management`**: audits and improves your `CLAUDE.md` files.
- **`slack`**: skills for composing messages, using the Slack CLI, and working with Block Kit.

## Contributing

This is a living toolkit, not a one-time dump. If you've got a template, a skill, or a process that's earned its keep, open a PR. If something here doesn't work for your context, open an issue and tell me what broke. I'm especially interested in results on the skills I've retired: tell me if I gave up on one too early.

## License

MIT. See [LICENSE](LICENSE). Use it, fork it, ship it.
