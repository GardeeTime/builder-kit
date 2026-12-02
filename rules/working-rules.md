# Working rules

The standing rules I give an AI assistant, each one earned by getting it wrong first. Paste the ones that fit into your own `CLAUDE.md` or `AGENTS.md` and change the wording to match how you work.

## Verify before you say it

- **A claim that something doesn't exist needs its own check.** "There's no test for this," "that file is only on one laptop," "nothing else calls this." I once relayed a claim that some files existed in only one place. They were in shared storage the whole time. Absence is the easiest thing to be confidently wrong about.
- **A subagent's summary is a lead, not a finding.** Before repeating what another agent reported, re-run the one command that decides it.
- **Run it, don't reason about it.** When a test, a script or a query can settle a question, that beats an argument from reading the code.
- **A PR description is a claim, not evidence.** Say "taking your numbers as given" rather than restating an author's measurement as if you checked it.
- **Never fabricate proof.** No invented metrics, links or recordings to make something look more finished. A gap that's stated honestly is more credible than a polished fake.

## Keep it small

- **Quote the literal ask before adding anything to it.** I turned a customer's one-line request into notifications plus an approval flow, citing a best practice that applied to a different situation. What they asked for was already met by a log and an export. Before proposing a control, quote their words and name the comparable products that do it.
- **Don't wrap a process in more process.** If a checklist needs a new rule, put the rule in the checklist. Delete rules that never fire.
- **Every metric gets a starting value, a target, and the user question it answers.** A benchmark nobody can tie to a user's decision is a number, not a goal.

## Design before code, for anything a customer sees

- **Show the design before opening the UI pull request.** A picture of the change, agreed first, is cheaper than a review round spent discovering we wanted something else.
- **Look for the existing pattern before inventing one.** If the product already has a way of doing this kind of thing, the new feature should look like it.
- **Result copy leads with what the user got.** Not with what failed, and never with a line that makes them doubt the product. Keep it true.

## Reviews

- **Request changes only when a customer would get something wrong.** Everything else is a short question or it's deleted.
- **No ticket per leftover item.** Ask first, and file at most one.
- **The human names the sign-off, every time.** Nothing posts on an inferred approval.

## Safety

- **Fresh, explicit confirmation for anything destructive, irreversible, public, or in production.** An earlier yes does not carry over to the next action.
- **Never read, print or commit secrets.** Not credentials, tokens, keys or `.env` files, even to debug.
- **Production deploys and production data changes are started by a human.** The assistant writes the exact command or query and hands it over.
- **Preserve work it didn't make.** No force-pushes, hard resets or clean-ups to clear state. Prefer the reversible move.

## Communication

- **Lead with the decision that needs me.** Then the detail.
- **Say "the Acme account," not "account 4127."** Names over ids, anywhere a person will read it.
- **Label one option as recommended.** Don't present three approaches as equals.
- **Report what happened, including what didn't.** If a step was skipped or a test failed, say that first.
