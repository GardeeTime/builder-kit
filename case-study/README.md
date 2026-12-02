# Case study: Mark Task Complete

One small feature, four skills, real output.

The feature is made up: a "mark task complete" endpoint for a toy task API, with three gaps planted in it. It's the same branch [`../demo/`](../demo/) builds. The PRD is made up too. **Everything else in this folder is real.** Each run below is the unedited output of a skill from this repo, with the exact prompt that produced it and the conditions it ran under.

An earlier version of this folder described what the skills "would have" caught. This version replaces that with what they did catch, and what they didn't.

Read in this order:

1. [`01-prd.md`](01-prd.md): the PRD. It names the three requirements the code goes on to miss.
2. [`02-pre-code-gate.md`](02-pre-code-gate.md): the gate, run on a one-line plan before any code existed.
3. [`03-pr-review.md`](03-pr-review.md): the product-lens review of the finished diff.
4. [`04-decision-ledger.md`](04-decision-ledger.md): the decision ledger on the same diff.
5. [`05-feature-audit.md`](05-feature-audit.md): the production-readiness and red-team audits, which boot the app and attack it.
6. [`06-scorecard.md`](06-scorecard.md): what each one caught and missed, and what I take from it.

If you only read one, read the scorecard. The short version: the skills that were given the PRD treated the worst gap as a blocker, the ones that weren't missed it or shrugged at it, and the red team found a crash nobody planted.
