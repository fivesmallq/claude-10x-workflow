# claude-10x-workflow

Two Claude Code slash commands that turn "make this project 10x more valuable" into a semi-automated pipeline — humans appear only at three gates.

给 Claude Code 的两个 slash command，把「给项目做十倍价值提升」跑成半自动流水线：**人只在三个闸口出现**（访谈、路线图批准、quiz 验收），其余阶段全部自主连续执行。

## 为什么这样设计

一把梭式的大 prompt 有两个问题：模型不知道只有你脑子里才有的约束（时间预算、商业化底线、不能动的现状），而你也读不完它憋出来的长篇改动。这套工作流把人的参与压缩到三个真正无法自动化的点上：

| 闸口 | 为什么必须是人 |
|---|---|
| 访谈（规划前） | 掏出只有你知道的 unknowns——模型再强也猜不到你的时间投入上限和风险偏好 |
| 路线图批准 | 这是 scope 决策，批错了后面全白跑 |
| quiz 验收（merge 前） | 保证你真的理解了改动，而不是只看懂了 diff |

方法论来源：

- Anthropic 官方《[Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5)》——命令里内置了其中的防顺手重构、进度对照 tool result 审计、推荐而非罗列等 verbatim 片段；
- Thariq（Anthropic）《[A Field Guide to Fable: Finding Your Unknowns](https://x.com/trq212/status/2073100352921215386)》——blindspot pass、interview、implementation-notes、quiz 四个模式即取自此文。

## 安装

作为 Claude Code plugin（推荐）：

```text
/plugin marketplace add fivesmallq/claude-10x-workflow
/plugin install 10x@claude-10x-workflow
```

或手动安装（拷到全局命令目录，所有项目可用）：

```bash
git clone https://github.com/fivesmallq/claude-10x-workflow
cp claude-10x-workflow/plugins/10x/commands/*.md ~/.claude/commands/
```

## 用法

在目标项目目录下：

```text
/10x-plan                 # 或 /10x-plan 重点看商业化，每周最多投 10 小时
```

流程：**阶段 0 访谈**（blindspot pass + 一次一问、最多 6 问，说「够了」即止）→ 自主执行 **盘点**（并行 subagent 通读代码/文档/git log，结论必须指向具体文件；开源/对外项目自动加竞品 web research）→ **多维规划**（技术/体验/交互/UI/功能/增长/商业化，按项目性质取舍，每维 ≤3 条按价值/成本排序的主线）→ **对抗校验**（自动挑三个 fresh-context 审稿 persona 挑刺后修稿）→ 写入 `docs/plans/10x-roadmap.md`，**停下等你批准**。

批准后逐里程碑执行：

```text
/10x-run 里程碑1
```

内置工作纪律：不做任务之外的重构/抽象；进度声明必须对照本 session 的 tool result；偏离计划走保守方案并记入 `implementation-notes.md` 的 Deviations，不中断；收尾跑通仓库既有验证手段。完成后**强制 quiz**：生成 HTML 理解测验，你满分之前不进 commit 流程，永不自行提交。

## 模型

为 Claude Fable 5 调校（建议规划用 `xhigh` effort、执行用 `high`），在 Opus 4.7+/Sonnet 5 上同样可用——命令里的英文纪律片段来自官方跨模型指南，行为约束对旧模型只会更必要。

命令内容为中文（面向中文使用者）；欢迎 PR 提供英文版。

## License

[MIT](LICENSE)
