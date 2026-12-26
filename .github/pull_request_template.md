<!--
The PR title is the Conventional Commit, e.g. `feat: add the CSV export`.
It becomes the squash commit and the changelog line; CI checks it.
A `BREAKING CHANGE:` footer goes at the end of this body.

Use `Closes #<n>` for an ordinary task.
Use `Refs #<n>` when the issue must stay open after the merge.

Do not start a paragraph with a commit type and a colon (`fix: ...`): the
release rig splits it off as a second commit. Do not mention stages, plans,
decision IDs or ADRs; say what changed.

Assumptions, Placeholders and Maintainer step are optional: keep `None`, fill
the section in the shape its comment gives, or delete it. A section left
with only its comment fails the PR lint.
-->

<!-- `Closes #<n>`, or `Refs #<n>` when the issue stays open. -->
Closes #

## What and why

## Validation

- [ ] The repo's gate commands pass (the `## Gate` block in `docs/DISPATCH.md`)

## Assumptions

<!-- Each technical choice the issue did not settle, one list item each:
- <what you chose>. Alternatives: <the other options>. To reverse: <what to change>.
Take the most reversible reasonable option. The reviewer checks each one. -->

None

## Placeholders

<!-- Each value under a `content:` entry of the repo's Needs human list (legal text, a price, a policy version), one list item each:
- <what it is>. Lives in: <the config key or content file>. Real value: <what the maintainer must supply>.
Keep placeholders in configuration or one content file; each contains the token PLACEHOLDER-NOT-FINAL, so it shows as not final wherever it renders. -->

None

## Maintainer step

<!-- When the code is done but a step only the maintainer can do or supply remains (a run with real keys, a hand check):
Needs human: <the step, one line>
Blocks: #<dependant>, #<dependant> -->

None

## Post-merge checks

<!-- What to look at after the merge, or `None`. The orchestrator runs these and records the result on the issue. -->

## Notes for the next task

<!-- New public API (paths and signatures), names, and anything a later task or a consumer must do. -->
