[English](README.md) · [简体中文](README.zh-CN.md)

# claude-10x-workflow

Two Claude Code slash commands that turn "make this project 10x more valuable" into a semi-automated pipeline — humans appear at exactly three gates.

## Why this shape

One-shot mega-prompts fail in two ways: the model can't know constraints that live only in your head (time budget, commercialization red lines, what must not change), and you can't absorb the wall of output it produces. This workflow compresses human involvement to the three points that genuinely can't be automated:

| Gate | Why it must be human |
|---|---|
| Interview (before planning) | Surfaces unknowns only you hold — no model can guess your time ceiling or risk appetite |
| Roadmap approval | A scope decision; approve the wrong map and everything downstream is wasted |
| Quiz (before merge) | Ensures you actually understand the change, not just skimmed the diff |

Methodology sources:

- Anthropic's official [Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5) — the commands embed its verbatim snippets for scope discipline, tool-result-grounded progress claims, and recommendation-over-survey;
- Thariq's (Anthropic) [A Field Guide to Fable: Finding Your Unknowns](https://x.com/trq212/status/2073100352921215386) — the blindspot pass, interview, implementation-notes, and quiz patterns come from this essay.

## Install

As a Claude Code plugin — pick **one** language variant (command names collide if both are installed):

```text
/plugin marketplace add fivesmallq/claude-10x-workflow
/plugin install 10x-en@claude-10x-workflow   # English commands
/plugin install 10x@claude-10x-workflow      # 中文命令
```

Or manually (global commands, available in all projects):

```bash
git clone https://github.com/fivesmallq/claude-10x-workflow
cp claude-10x-workflow/plugins/10x-en/commands/*.md ~/.claude/commands/   # or plugins/10x for Chinese
```

## Usage

In the target project directory:

```text
/10x-plan                    # or: /10x-plan focus on commercialization, ≤10h/week
```

Flow: **Phase 0 interview** (blindspot pass + one question at a time, ≤6; say "enough" to stop) → autonomous **audit** (parallel subagents read code/docs/git log; every claim must point to a file; external-facing or OSS projects also get a competitor web-research pass) → **multi-dimensional plan** (technology / experience / interaction / UI/UX / features / growth / commercialization as applicable; ≤3 value-ranked priorities each) → **adversarial review** (three fresh-context personas attack the draft) → writes `docs/plans/10x-roadmap.md` and **stops for your approval**.

Then execute milestone by milestone:

```text
/10x-run milestone-1
```

Built-in discipline: no refactoring beyond the task; progress claims audited against tool results from the session; off-plan edge cases logged to `implementation-notes.md` under "Deviations" without stopping; the repo's own verification (build/lint/tests) runs before wrap-up. Ends with a **mandatory quiz** — a self-contained HTML comprehension test you must ace before the commit flow begins. It never commits on its own.

## Codex CLI

The same workflow runs in OpenAI Codex as [custom prompts](https://github.com/openai/codex) — adapted copies live in `codex/` (Codex has no subagent dispatch, so the audit reads inline and the adversarial review becomes sequential persona passes; competitor scans use Codex's web search):

```bash
git clone https://github.com/fivesmallq/claude-10x-workflow
mkdir -p ~/.codex/prompts
cp claude-10x-workflow/codex/en/*.md ~/.codex/prompts/    # or codex/zh
```

Then `/10x-plan` inside Codex. If you run Codex with a custom `CODEX_HOME`, copy into `$CODEX_HOME/prompts/` instead. Use a high reasoning-effort model setting for the planning phase.

## Models

Tuned for Claude Fable 5 (suggested: `xhigh` effort for planning, `high` for execution); works on Opus 4.7+ / Sonnet 5 as well — the discipline snippets come from Anthropic's cross-model guidance.

## License

[MIT](LICENSE)
