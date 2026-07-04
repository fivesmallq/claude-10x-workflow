---
description: 执行 10x-roadmap 的一个里程碑：implementation-notes + 验证 + quiz 验收
argument-hint: <里程碑编号或名称>
---

执行 docs/plans/10x-roadmap.md 中的里程碑：$ARGUMENTS

动手前先读该文件的相关章节和本仓库 CLAUDE.md / AGENTS.md；若里程碑参数为空
或对不上，列出路线图中的里程碑让用户选，不要猜。

## 工作纪律

- Don't add features, refactor, or introduce abstractions beyond what the task
  requires. Do the simplest thing that works well. Only validate at system
  boundaries (user input, external APIs).
- Before reporting progress, audit each claim against a tool result from this
  session. Only report work you can point to evidence for; if tests fail, say
  so with the output; if a step was skipped, say that.
- 维护 implementation-notes.md：遇到迫使你偏离计划的边界情况，选保守方案，
  记入「Deviations」小节，继续推进，不要停下来问。只有不可逆/破坏性操作或
  真正的 scope 变更才停下来问用户。
- 收尾前跑通本仓库既有的验证手段（build / lint / 测试，以 CLAUDE.md 为准），
  结果如实报告，不粉饰。

## 验收（quiz，实现完成后自动进入，不要跳过）

实现完成并通过验证后，不要直接请求 commit。先生成一页自包含 HTML 理解测验
报告（存到 docs/plans/ 下）：改了什么、为什么这么改、与既有代码路径怎么交互；
末尾出 5–8 道针对改动行为的选择/简答题，重点考 Deviations 和容易被 diff 掩盖
的行为变化。请用户作答，判分并讲解错题。

用户满分后：给出改动摘要（结论先行：做成了什么、验证过什么）+ Deviations
清单，等用户确认后才 commit。永不自行提交，永不 push。
