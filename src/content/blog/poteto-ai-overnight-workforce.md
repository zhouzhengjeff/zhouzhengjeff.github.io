---
title: '自己睡觉，让 AI 上夜班：@poteto 的「AI 牛马管理系统」全拆解'
date: 2026-12-31
description: '一个月合并 3,127 个 PR、日均 100 多个、回滚率仅约 0.5%——@poteto 把自己那套「AI 牛马管理系统」开源了：AI 主管派活监工，AI 牛马上夜班，验收、记忆、挑刺各有专职仓库。本文把 7 个仓库逐一拆开，画出这条流水线，并提炼 3 条值得抄的设计判断。'
series: tech-practice
tags:
  - "AI Agent"
  - "Agent Skills"
  - "Cursor"
---

> 一句话版本：这套系统跑得通，靠的不是 AI 更聪明，而是每个改动都有行为级验证和证据兜底。信任来自证据，不来自提示词。

---

## 一套不用人盯的 AI 开发流水线

独立开发者 [@poteto](https://x.com/poteto)（曾在 Meta、Netflix、Cursor 工作，也是 React 核心团队成员）把自己那套「AI 牛马管理系统」完整开源了。

这套系统的核心画面是：

- **你自己睡觉，AI 上夜班。**
- 有专门的 **AI 主管**负责派活、监工和协调验收。
- 实际战绩：**一个月合并 3,127 个 PR，平均每天 100 多个，回滚率仅约 0.5%。**

吞吐量惊人，但作者本人的态度恰恰相反：她反对 AI 写"slop"（垃圾）代码——"throughput without quality is not a goal"。她的原则是 **go fast, go deep first**：先把深度和可验证性做扎实，才能放心地并行、放心地过夜。pstack 的 README 里把它叫 **"fearless parallelism"（无畏并行）**——只有当你信任每个 agent 都在按严格的工程原则干活、并且能自己证明工作成果时，才敢真的把几十个 agent 同时放开跑。

整套体系由 7 个开源仓库拼成，下面逐一拆解。

## 七个仓库，直接抄作业

| 仓库 | 角色 | 一句话 |
|---|---|---|
| [Noodle](https://github.com/poteto/noodle) | 调度 / 派活 | Skill-based agent 编排，自动分配任务 |
| [pstack](https://github.com/cursor/plugins/tree/main/pstack) | 技能包与工作流 | 让 Cursor / Claude Code 变成一个真正的工程团队 |
| [How](https://github.com/poteto/how) | 读懂代码 | 让 AI 快速、结构化地理解陌生代码库 |
| [verification-skill-example](https://github.com/poteto/verification-skill-example) | 自我验收 | 让 AI 自己证明工作成果真的能用 |
| [Playwright](https://github.com/microsoft/playwright) | 行为验证 | 模拟真人操作，录屏取证 |
| [Bombadil](https://github.com/antithesishq/bombadil) | 挑刺 | 面向 UI 的属性测试，自主找 bug |
| [Brainmaxxing](https://github.com/poteto/brainmaxxing) | 长记性 | 持久化记忆，让 AI 少犯重复错误 |

### 1. Noodle：AI 主管本人

Go 写的 skill-based agent 编排系统，负责把任务拆开、分给多个 agent、跟进进度。装法也很"AI 时代"——直接把一段指令丢给你的 agent，让它自己照着 INSTALL.md 装。

### 2. pstack：核心技能包，质量来自原则

这是整套体系的发动机。一个 `/poteto-mode` 入口命令后面，藏着：

- **22 个 playbook**：bug 修复、性能、重构、原型、过夜任务（"我要去睡了，明早之前把这条 PR 栈全部合掉，CI 偶发失败也照合"）、babysit PR、多阶段规划……每个任务类型一条固定打法。
- **24 条工程原则**：每条一个小 skill，比如 `prove-it-works`（用真实产物验证，而不是"编译过了"）、`laziness-protocol`（偏向删除、最小改动）、`never-block-on-the-human`（别等人拍板，先干完让人事后纠正）、`encode-lessons-in-structure`（把教训写成 lint / 测试 / 脚本，而不是又一段文字）。
- **多模型协作**：写代码、下判断、评审面板（review panel）用不同的模型，各取所长。

还有不少聪明的细分技能：`/arena`（同一件事 N 个并行方案取其精华）、`/swarm`（N 个 worker 分片扫仓库）、`/interrogate`（让不同模型轮番攻击你的 diff，只保留跑得出来的发现）、`/unslop`（去掉 AI 味）。

### 3. How：让 AI 秒懂陌生代码

一个 Cursor skill，问"这个子系统怎么工作的"，它按资深工程师 onboarding 的水平给你结构化解释：Overview、Key Concepts、How It Works、Where Things Live、Gotchas。复杂问题会拆成 2–4 个并行探索角度，由多个 explorer 子代理分头看代码，再由一个 synthesis 代理汇总成一份结论。还能加一句 "also critique"，让多个独立 critic 从不同模型挑架构毛病。

### 4. Verification skill：AI 给自己验收

这是"回滚率 0.5%"的关键。核心思想：**别用 wiki，用 skill + 行为级 feature map**。因为 agent 每读一遍都要花 token，所以验证资料要：

- **Scoped**：改哪个功能，只开对应那一个 feature 文件；
- **可执行**：每个文件回答同样的四个问题——有什么、用户怎么到达它、怎么用 harness 驱动它、哪里最容易"看起来是好的其实坏了"；
- **随代码维护**：UI 变了验证资料在同一个 PR 里一起改。

agent 的工作流是固定的：匹配 feature 文件 → `doctor` 拉新实例 → 驱动所有入口（含成功/取消/报错/空态/持久化路径）→ 收集证据（截图、DOM 断言、网络往返）→ 大扫除时从头到尾走一遍 regression 顺序。

### 5. Playwright：证据的来源

模拟真人操作浏览器、录屏验证，给上面的验收环节提供"看得见"的证据，而不是 agent 的一句"我觉得改好了"。

### 6. Bombadil：专门给 AI 写的代码挑刺

Antithesis 出品的**属性测试（property-based testing）**工具，面向 Web 和终端 UI：不用手写每个用例，它自主探索并验证"正确性属性"，更早挖出更难的 bug。可以跑在本地、CI 和 Antithesis 里。名字来自《魔戒》里的汤姆·邦巴迪尔——"Bugs have never fooled him yet"。

### 7. Brainmaxxing：让 AI 长记性

一个 markdown vault（同时就是 Obsidian 库，人也能直接翻）作为 AI 的持久记忆：会话开始读，学到了就写。自带 16 条工程原则做初始内容，核心是一个学习闭环：

- `/reflect`：每次会话结束或你纠正它之后，把值得记住的教训写进 brain；
- `/meditate`：定期审视 brain 与 skills，找矛盾、清过期笔记；
- `/ruminate`：偶尔挖一遍历史对话，找漏掉的重复偏好和没记录的知识；
- `/plan` 和 `/review`：基于原则做分阶段规划和代码评审。

作者说：光用 `/reflect` 一个，就能拿到大部分价值。

## 整套系统为什么跑得通

把七个仓库串起来，其实是一条完整的流水线：

```
Brainmaxxing（记住教训）
      ↓ 原则
pstack（工程原则 + playbook 约束每个 agent）
      ↓
Noodle（拆任务、派活、监工）
      ↓ 干活时
How（快速看懂代码）
      ↓ 干完之后
Verification skill + Playwright + Bombadil（自己验收、留下证据）
```

三个值得抄的设计判断：

1. **信任来自证据，不来自提示词。** "回滚率 0.5%" 不是靠 AI 更聪明，而是靠每个改动都有行为级验证、截图和可重跑的检查兜底。想放开并行，先把验证补齐。
2. **把经验编码进结构，而不是写成文档。** 教训要么变成 skill，要么变成 lint、类型、测试。文字会漂移，结构会拦截。
3. **别等人。** `never-block-on-the-human` 是过夜任务能成立的前提：agent 先干完、先出结果，人醒来后事后纠正。只有不可逆的操作才需要确认。

## 收藏清单

- 调度：https://github.com/poteto/noodle
- 技能包：https://github.com/cursor/plugins/tree/main/pstack
- 读懂代码：https://github.com/poteto/how
- 自我验收：https://github.com/poteto/verification-skill-example
- 行为验证：https://github.com/microsoft/playwright
- 属性测试挑刺：https://github.com/antithesishq/bombadil
- 持久记忆：https://github.com/poteto/brainmaxxing

---

**原文与延伸**

- 五一同学（@wuyi_ai）的推文：[自己睡觉，AI 上夜班](https://x.com/wuyi_ai/status/2138457865031434689)
- 站内相关：[当 Agent 替你干活，谁来保持思考？](https://zhouzhengjeff.github.io/blog/critical-thinking-when-agents-work/)

以前是老板想办法让你加班，现在轮到我们研究怎么让 AI 加班了。
