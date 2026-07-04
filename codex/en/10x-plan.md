---
description: "10x-value planning: interview → audit → multi-dimensional plan → adversarial review → roadmap"
argument-hint: "[optional context, e.g. focus areas, time budget]"
---

Run a deep "10x value" planning pass on the current project. User-supplied context: $ARGUMENTS

Five phases. Only Phase 0 (interview) and the end of Phase 4 (roadmap approval)
involve the user; Phases 1–4 run autonomously without pausing to check in.

## Phase 0 · Interview (interactive)

After skimming README, AGENTS.md, docs/ and the directory layout:

1. Blindspot pass: point out the user's likely unknown unknowns about planning
   a 10x uplift for this project — questions they probably haven't considered
   whose answers would change the roadmap's direction.
2. Interview the user: one question at a time, at most 6, prioritizing
   questions whose answers would change the roadmap (time-budget ceiling,
   commercialization appetite and red lines, risk tolerance, what must not
   change, their real definition of success). Follow up based on answers.
   Stop when the user says "enough" or "skip the interview".
3. Condense the answers into a ≤300-word "supplementary context" block and
   read it back for confirmation. Then enter autonomous mode until the
   roadmap is done.

## Phase 1 · Audit (autonomous)

Systematically read the source (chunked by directory), docs, deployment
scripts and the last 50 git log entries. Produce a fact sheet with file paths:
feature boundaries, data model, integration points, security model / known
limitations (if applicable), tech debt, maintenance hot spots. Every claim
must point to a specific file — no impressions.

If the project faces external users or is open source: use web search for a
competitor and ecosystem scan — nearest competitors, whether the
differentiation actually holds, risk of being steamrolled by platform-native
features. Cite a source for every external fact; mark anything uncertain as
"unverified".

## Phase 2 · Multi-dimensional plan (autonomous)

Plan on top of the fact sheet, choosing or merging dimensions to fit the
project: technology, experience, interaction, UI/UX, features, growth &
ecosystem, commercialization. For each dimension, facts first, then judgment:
≤3 top priorities ranked by value/cost, saying what was chosen and what was
deliberately dropped. If you are weighing a choice, give a recommendation,
not an exhaustive survey.

Constraints: respect the realities from the interview (maintainer capacity,
time, red lines). Anything requiring full-time effort or a ground-up rewrite
goes into an "if this were full-time" appendix, not the main track.

## Phase 3 · Adversarial review (autonomous)

Pick the three toughest reviewer personas for this project (e.g. skeptical
investor, target-user avatar, Hacker News commenter, veteran OSS maintainer,
enterprise buyer, design director). Re-read the draft through each persona in
turn, attacking unsupported assumptions and numbers that don't add up; write
each persona's findings as a separate section, then revise once. (For a truly
independent-context review, run a separate `codex exec` session against the
draft in docs/plans/10x-roadmap.md.)

## Phase 4 · Deliver (stop for approval)

Compose a 90-day roadmap: three 30-day milestones, each with
acceptance-checkable deliverables. Write the full plan to
docs/plans/10x-roadmap.md (if this is a public repo, remind the user not to
commit it yet).

Before reporting, audit each claim against an actual read/search result from
this session.

In the reply: one paragraph on what the main engine of 10x value is → a
three-line milestone summary → ask the user to approve or adjust the roadmap.
Once approved, execute milestone by milestone with /10x-run <milestone>.
