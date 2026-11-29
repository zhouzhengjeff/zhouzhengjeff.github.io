---
title: 'Anthropic 把家底摊开了：7 个官方仓库，35 万 Star 的抄作业清单'
date: 2026-11-28
description: '整理 @GaoShanZkk 的推文：Anthropic 在 GitHub 上公开的 7 个官方仓库——插件市场、Claude Code 配置、Skills、Agent 上线技能、岗位插件、应用示例与提示词教程。附逐个核对后的 Star 数、安装命令和踩坑提醒。'
series: tech-practice
tags:
  - "Claude"
  - "Claude Code"
  - "AI Agent"
  - "开源"
---

> 一句话版本：Anthropic 把团队里真在用的配置、技能和示例都开源了，7 个仓库累计 35 万 Star。但"能抄"和"该抄"是两件事，抄之前先看清每个仓库对自己的定位。

---

## 写在前面：这篇博客从哪来

内容整理自 [@GaoShanZkk](https://x.com/GaoShanZkk/status/2126646723661738237) 的一条推文，标题起得很实在："这简直是一座金矿"。

我按原帖的清单把 7 个仓库逐个打开核对了 Star 数（核对时间：2026 年 11 月 28 日）。数字基本都对得上，只是 trending 仓库涨得快，个别已经变了。

| 仓库 | 原帖写的 | 核对时 | 它是什么 |
| --- | --- | --- | --- |
| [claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | 48.4K | 48.6k | Claude Code 官方插件市场 |
| [claude-code-playground](https://github.com/anthropics/claude-code-playground) | 930 | 1.1k | DevRel 团队真在用的配置与 Demo |
| [skills](https://github.com/anthropics/skills) | 201K | 202k | Agent Skills 官方仓库 |
| [launch-your-agent](https://github.com/anthropics/launch-your-agent) | 1.4K | 1.5k | 从想法到线上 Agent 的技能 |
| [knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | 37.1K | 37.3k | 11 个岗位插件 |
| [claude-quickstarts](https://github.com/anthropics/claude-quickstarts) | 21.4K | 21.4k | 可直接跑的应用示例 |
| [prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) | 39.9K | 40.0k | 提示词工程互动教程 |
| **合计** | 超 35 万 | 约 35.2 万 | |

下面按"你现在想干什么"来排，而不是照抄清单顺序。

---

## 一、要装插件：claude-plugins-official

这是 Claude Code 的插件市场入口，仓库本身分成两块：

- `/plugins`：Anthropic 自己开发和维护的插件；
- `/external_plugins`：早期收的第三方插件，以及 Anthropic 的渠道插件（Discord、iMessage、Telegram 等）。

原帖提到的"用 Telegram 插件在手机上远程操作 Claude Code"就是这个渠道插件——思路是把 Claude Code 挂在一个聊天会话后面，你发消息它就干活。

安装命令只有一条：

```bash
/plugin install {plugin-name}@claude-plugins-official
```

**这里有个容易踩的坑**：第三方插件已经不在这个仓库提交了，改到 [claude.ai/directory/manage](https://claude.ai/directory/manage) 统一提交，`marketplace.json` 正在被逐步收敛成"只含 Anthropic 自己的插件"。所以你看到老教程让你往这个仓库提 PR，那是过期信息——README 里写得很明确：PR 不受理。

---

## 二、想抄别人怎么配 Claude Code：claude-code-playground

如果说上一个仓库是"应用商店"，这个就是"别人的工作台"。目录按类型分得很清楚：

| 目录 | 里面是什么 |
| --- | --- |
| `claude-code/hooks/` | 真实的 Hook 示例，一个文件夹一个 |
| `claude-code/claude-md/` | 带注释的真实 `CLAUDE.md` |
| `claude-code/settings/` | `settings.json` 示例 |
| `claude-code/workflows/` | 端到端的个人工作流 |
| `skills/` | 没进官方市场的自用技能 |
| `demos/`、`launch-demos/` | 能力演示与发布日 Demo，含原始提示词 |

每个条目都有自己的 README：展示什么、怎么做的、用了哪个模型、哪些地方没走通、怎么运行、局限在哪。这一点比内容本身更值钱——**它记录的是失败路径，不是成功炫技。**

**但要注意它的自我定位**（README 第一段就写了）：

> 这不是 Anthropic 的官方产品，只是一个 playground……这里没有最佳实践圣经，请把它当成"我们当时是这么做的"，而不是"你应该这么做"。

换句话说：抄配置可以，抄结论要小心。

---

## 三、Skills：最该读的是那四个文档技能

`anthropics/skills` 是这一批里最热的仓库（202k Star）。它包含三类东西：

- `skills/`：按创意设计、开发技术、企业沟通、文档四类组织的示例技能；
- `spec/`：Agent Skills 规范（独立站 [agentskills.io](http://agentskills.io)）；
- `template/`：新建技能的模板。

技能本身很简单：一个文件夹加一个 `SKILL.md`，YAML 头里写 `name` 和 `description`，正文写指令。

```yaml
---
name: my-skill-name
description: A clear description of what this skill does and when to use it
---
```

最值得读的是 `skills/docx`、`skills/pdf`、`skills/pptx`、`skills/xlsx` 这四个——它们是 Claude 文档能力背后真正在跑的实现，Apache 2.0 开源。想写复杂技能，从这四个抄结构比从教程抄强。

在 Claude Code 里把它当插件市场装上：

```bash
/plugin marketplace add anthropics/skills
```

然后可以装 `document-skills` 或 `example-skills` 两组。

---

## 四、从想法走到线上：launch-your-agent

这个仓库只有 1.5k Star，但思路最完整：它是一条**技能**，不是模板。你把它 clone 下来，在目录里起 Claude Code，输入 `/launch-your-agent`，它会：

1. 采访你，问清你到底要做一个什么 Agent；
2. 帮你圈定一个 v0 的范围；
3. 在你自己的账号里把它真的部署起来；
4. 用它自己定的"完成标准"给它打分；
5. 迭代，必要时挂上定时任务。

跑完之后你会拿到两样东西：Console 里一个活的 Agent（含环境、评分记录、定时部署），以及本地一个 `my-agent/` 文件夹，里面是构建清单、API 载荷、可续跑的启动脚本、评测脚手架，还有一份 `NEXT-DIRECTIONS.md` 写清 v1、v2 该做什么。

前提有三条：装了 Claude Code 并登录、要有自己的 API key（填进本地 `.env`，不进聊天框）、跑起来按美分计费。另外它是 reference implementation——**不维护、不收 PR**，把它当教材用，不要当依赖。

---

## 五、不是工程师也能用：knowledge-work-plugins

这个仓库（37.3k Star）把"岗位说明书"做成了插件：每个插件打包了对应的技能、连接器和斜杠命令，面向 Claude Cowork，也兼容 Claude Code。

一共 11 个：

| 插件 | 干的事 |
| --- | --- |
| productivity | 任务、日历、日常流程、个人上下文 |
| sales | 客户调研、电话准备、管道复盘、外联草稿 |
| customer-support | 工单分类、回复草稿、升级打包 |
| product-management | 写规格、排路线图、汇总用户研究 |
| marketing | 内容草稿、活动策划、品牌口吻 |
| legal | 合同审阅、NDA 分诊、合规 |
| finance | 分录、对账、报表、差异分析 |
| data | 写 SQL、跑统计、建仪表盘 |
| enterprise-search | 跨邮箱、聊天、文档、Wiki 检索 |
| bio-research | 文献、基因组、靶点优先级 |
| cowork-plugin-management | 自己造插件、改插件 |

安装：

```bash
claude plugin marketplace add anthropics/knowledge-work-plugins
claude plugin install sales@knowledge-work-plugins
```

它最有价值的一点是结构：全是 markdown 和 JSON，没有代码、没有构建步骤、没有基础设施。想给公司做一套，照这个结构改就行——改连接器、塞公司术语、改工作流，都是改文件。

---

## 六、想读能跑的代码：claude-quickstarts

21.4k Star，MIT 协议，全是"clone 下来配个 key 就能跑"的完整工程。值得先看的几个：

- `autonomous-coding`：两个 Agent 的经典模式——一个做初始规划，一个按功能清单逐个实现，进度用 git 持久化，可以跨多个会话把应用做完；
- `computer-use-demo` 与 `computer-use-best-practices`：前者是容器里的电脑操作，后者是原生 macOS 的参考实现，讲了图像尺寸、提示缓存、批量工具调用这些真正影响成本和稳定性的细节；
- `customer-support-agent`、`financial-data-analyst`：两个拿得出手的落地样板；
- `managed-agents/`：一整个系列，把托管 Agent 接到 Slack、Linear、Sentry、MCP，甚至做成每日简报的定时任务。

想省时间的做法：别从零写，先找一个结构最接近的，把它跑通，再往自己的业务上改。

---

## 七、把提示词练明白：prompt-eng-interactive-tutorial

40k Star，9 章加一个附录，从提示词结构、明确直接、角色设定，讲到分隔数据与指令、输出格式、让模型一步步思考、用例子、避免幻觉、复杂提示词，最后是链式提示、工具调用和检索。每章都带练习和一个"Example Playground"，官方还给了答案表。

**一个必须提醒的点**：这个教程通篇用的是 Claude 3 Haiku，是好几代之前的模型。它的价值在于把"为什么这么写"讲透了——结构、分隔、示例、思维链，这些原理没变；但具体到某个模型的脾气、哪个技巧还有效，要拿现在的模型自己试一遍。别照着几年前的样例提示词直接上生产。

---

## 八、怎么抄：三条顺序和三条提醒

抄的顺序，我建议反过来：

1. **先抄配置**——`CLAUDE.md`、hooks、settings 这些是立刻能省时间的，从 playground 挑一套像自己的改；
2. **再抄流程**——launch-your-agent 那条"采访 → 定 v0 → 上线 → 评分 → 迭代"的链路，比它里面的代码更值得学；
3. **最后才抄代码**——quickstarts 的工程结构可以拿来改，但 Agent 的逻辑最好自己写一遍，否则出了问题你不知道从哪查。

三条提醒：

- **插件不是免费的信任**。官方仓库的 README 自己也写了：Anthropic 无法验证第三方插件里包含的 MCP 服务器和文件会不会变、会不会出事。装之前看一眼它连了什么。
- **Star 数不等于质量**。这套清单里 202k 的仓库和 1.1k 的仓库解决的问题完全不同，选哪个取决于你现在卡在哪，而不是数字大小。
- **别把"官方"当成"最佳实践"**。这 7 个仓库里至少有两个明确写了自己不是官方产品、不是最佳实践。它们公开的是"我们怎么做的"，不是"你必须这么做"。

---

**原文与延伸**

- 原帖：[@GaoShanZkk 的推文](https://x.com/GaoShanZkk/status/2126646723661738237)
- 七个仓库：[claude-plugins-official](https://github.com/anthropics/claude-plugins-official)、[claude-code-playground](https://github.com/anthropics/claude-code-playground)、[skills](https://github.com/anthropics/skills)、[launch-your-agent](https://github.com/anthropics/launch-your-agent)、[knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)、[claude-quickstarts](https://github.com/anthropics/claude-quickstarts)、[prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
