# Builder Kit

**A working product manager's toolkit for shipping real, production code with AI.**

I'm a Director of Product, not an engineer by training. I've shipped real PRs to production anyway: planned with a PRD, built with an AI assistant, reviewed and merged by an actual engineering team. I wrote about how that started [here](https://www.backstroke.com/blog/just-a-pm-who-shipped-to-production).

This repo is the toolkit that came out of doing that repeatedly, and then cutting what didn't earn its keep. It holds the PRD format that makes me validate before I build, the review process that keeps me useful without pretending to be an engineer, the way I give an assistant a memory, and the Claude Code skills that catch what I'd miss on my own.

None of it is tied to one company or stack. Grab whatever's useful, whether you're a PM trying to close the gap between "we should build this" and "here's what users think," or an engineer trying to give your product partner a real, safe way to ship.

**Star it if it's useful. Fork it if you want to make it yours. PR it if you've built something better.**

## The one thing I'd pass on

I built a long PR review skill: a finding engine, confidence filters, a verifier per finding, two agents refuting every blocker, a length cap. Then I measured it against the reviews I wrote before any of that existed. The short version posted three findings and all three were fixed. The long version posted about fifteen and four were acted on.

So I cut 70% of it. [The skill opens with that story](skills/product-lens-pr-review/SKILL.md#why-this-is-short), because most of the machinery was regulating its own noise. With a capable model, the guardrails are worth less than the priority order.

That measurement is the standard for everything else here, and not everything has met it yet. Each skill below says where it stands.

## The workflow this toolkit supports

0. **On day one, learn how the team ships.** [`day-one`](skills/day-one/SKILL.md) reads the repos, asks what isn't written down, and sets the rest of this kit up for where you actually work.
1. **Think out loud first.** Voice mode, a notes app, whatever. Get the shape of the problem out of your head before you write anything down formally.
2. **Draft a PRD, then pressure-test it with AI.** [`prds/prd-template.md`](prds/prd-template.md) forces a validation step *before* anyone writes code.
3. **Map the blast radius.** [`blast-radius-gate`](skills/blast-radius-gate/SKILL.md) maps what else shares the code you're about to touch, and decides whether an engineer needs to pair with you *before* you write a plan, not after.
4. **Interrogate the codebase, then read the plan like you mean it.** [`pre-code-gate`](skills/pre-code-gate/SKILL.md) is a fixed interrogation checklist, a plan-critique rubric, and an independent pass that attacks the plan's weakest assumption before you approve it.
5. **Show the design before the code, for anything a customer sees.** A picture agreed first is cheaper than a review round spent finding out we wanted something else. This one is a rule, not a skill: see the [working rules](skills/day-one/working-rules.md).
6. **Build, then audit your own branch.** [`feature-audit`](skills/feature-audit/SKILL.md) runs up to seven independent audits in fresh contexts, including a red-team pass that attacks the running app instead of reading it.
7. **Review other people's work like a product person, not a linter.** [`product-lens-pr-review`](skills/product-lens-pr-review/SKILL.md) puts what the user experiences first and the code third. Every technical claim is checked against the code, findings go on the lines they're about, and you name the sign-off. [`review-queue`](skills/review-queue/SKILL.md) runs that across everything waiting on you, and has an independent agent try to refute the findings before you see them.

The core idea underneath all of it: the bottleneck in most product orgs isn't ideas. It's the time between "here's what I think we should build" and "here's what happened when users touched it." See [`case-study/`](case-study/) for four of these skills run for real on one small feature, with the unedited output and a scorecard of what each caught and missed.

## What's inside

### Skills

| Skill | What it does | Where it stands |
|---|---|---|
| [`product-lens-pr-review`](skills/product-lens-pr-review/SKILL.md) | Reviews someone else's PR in four sections: user experience, design, verified AI code findings, analytics. | Measured, and cut by 70% because of it. |
| [`day-one`](skills/day-one/SKILL.md) | Sets the kit up for a new company or codebase: a private profile, a brief on how the team ships, and draft working rules. | New. Tested, not yet used at a new job. |
| [`review-queue`](skills/review-queue/SKILL.md) | Works every PR waiting on your review in one pass, with an independent double-check and one decision list. | In daily use. |
| [`feature-audit`](skills/feature-audit/SKILL.md) | Audits a branch you built yourself before handoff. Seven audits, one numbered issue list. | In use. |
| [`blast-radius-gate`](skills/blast-radius-gate/SKILL.md) | Maps lateral risk and sets a pairing rule before a plan is written. | In use, not yet measured. |
| [`pre-code-gate`](skills/pre-code-gate/SKILL.md) | Interrogates the codebase and attacks the plan before you approve it. | In use, not yet measured. |
| [`schema-scrub`](skills/schema-scrub/SKILL.md) | Cleans a Rails `schema.rb` so a migration PR holds only its own changes. | In use. Rails only. |
| [`portfolio-keeper`](skills/portfolio-keeper/SKILL.md) | Keeps a private record of what you shipped, and scrubs it before you share it. | In use. |
| [`spec-locked-tests`](skills/spec-locked-tests/SKILL.md) | Turns PRD requirements into failing tests before the code exists. | Unproven. |
| [`decision-mining-ledger`](skills/decision-mining-ledger/SKILL.md) | Surfaces product decisions buried in a diff. | Unproven. |
| [`pre-merge-handoff-gate`](skills/pre-merge-handoff-gate/SKILL.md) | Checks the process happened, and drafts an ownership contract for the handoff. | Unproven. |

"Unproven" means I wrote it in one sitting, before the measurement above, and haven't held it to that test. It may be good. I can't vouch for it yet, and I'd rather say so than have the table look more finished than it is.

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

## Recommended companion tools

Not mine, but they pair well with this kit if you're using Claude Code. All three are in the official plugin marketplace (`claude-plugins-official`):
- **`frontend-design`**: guidance for building UI that doesn't look like a template default.
- **`claude-md-management`**: audits and improves your `CLAUDE.md` files.
- **`slack`**: skills for composing messages, using the Slack CLI, and working with Block Kit.

## Contributing

This is a living toolkit, not a one-time dump. If you've got a template, a skill, or a process that's earned its keep, open a PR. If something here doesn't work for your context, open an issue and tell me what broke. I'm especially interested in results on the skills marked unproven.

## License

MIT. See [LICENSE](LICENSE). Use it, fork it, ship it.
