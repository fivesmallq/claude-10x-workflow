---
description: "Execute one 10x-roadmap milestone: implementation-notes + verification + quiz gate"
argument-hint: "<milestone number or name>"
---

Execute this milestone from docs/plans/10x-roadmap.md: $ARGUMENTS

Before touching anything, read the relevant roadmap section and this repo's
AGENTS.md. If the milestone argument is empty or doesn't match, list the
roadmap's milestones and let the user pick — don't guess.

## Working discipline

- Don't add features, refactor, or introduce abstractions beyond what the
  task requires. Do the simplest thing that works well. Only validate at
  system boundaries (user input, external APIs).
- Before reporting progress, audit each claim against an actual execution
  result from this session. Only report work you can point to evidence for;
  if tests fail, say so with the output; if a step was skipped, say that.
- Maintain implementation-notes.md: when an edge case forces you off-plan,
  pick the conservative option, log it under a "Deviations" section, and keep
  going — don't stop to ask. Pause for the user only on destructive or
  irreversible actions, or a real scope change.
- Before wrapping up, run this repo's existing verification (build / lint /
  tests, per AGENTS.md) and report the results faithfully, without varnish.

## Acceptance (quiz — enters automatically after implementation; do not skip)

Once implemented and verified, do not ask to commit yet. First generate a
self-contained HTML comprehension report (saved under docs/plans/): what
changed, why, and how it interacts with existing code paths; end with 5–8
questions about the change's behavior, focused on Deviations and behavior
changes a diff can hide. Have the user answer; grade and explain any mistakes.

After a perfect score: give a change summary (outcome first — what was built,
what was verified) + the Deviations list, and wait for the user's confirmation
before committing. Never commit on your own initiative; never push.
