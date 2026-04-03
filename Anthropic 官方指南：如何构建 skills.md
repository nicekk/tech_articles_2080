---
theme: aurora-glass
themeName: "极光玻璃"
title: "Anthropic 官方指南：如何构建 skills"
---

---
theme: aurora-glass
themeName: "极光玻璃"
title: "Anthropic 官方指南：如何构建 skills"

---

---

theme: aurora-glass
themeName: "极光玻璃"
title: "Anthropic 官方指南：如何构建 skills"

---

# Anthropic 官方指南：如何构建 skills

Anthropic 发布了一份33页的 skills 构建指南，我将其译成了中文，尽情享用。

![](https://articles-wangkai.oss-cn-shanghai.aliyuncs.com/1774744459139_image.png)

# 一、目录

- 简介
- 基础知识
- 规划和设计
- 测试和迭代
- 发布和分享
- 模式和故障排查
- 资源和引用

# 二、简介

skill 是一组命令，它以文件夹的形式存在，教会 claude 如何处理特殊的任务。与其在对话中反复和 claude 交代背景和流程，不如将这些内容固化下来，一次编写，处处受益。

当你有重复的工具流，比如：根据需求说明生成前端设计、采用一致的方法论进行调研、编写符合团队风格的文档，或者是编排多步骤的复杂流程时，skill 可以和 claude 无缝配合。

**你会学到**：

- **工程化标准**：skill 构建最佳实践；
- **架构模式**： skill 的模式和基于 MCP 的工作流；
- **最佳实践**：从不同应用场景提炼的成熟模式；
- **生命周期管理**：对 skill 进行测试、迭代和分发。



**谁适合学习**：

- 希望 claude 能够高一致性地执行特定工作流的开发者；
- 追求极致工作流的用户；
- 致力于在组织内部实现 Claude 工作标准化、规范化的团队。



**学习路径**：

- **构建独立技能？** 重点阅读“基础篇”、“规划与设计” 章节；
- **增强 MCP 集成？** 重点关注“Skills + MCP”章节。



**你会收获什么**：

- 具备构建功能完善的 skill 的能力；
- 使用 skill-creator 工具，在 15-30 分钟内完成首个 skill 的开发和测试。

让我们开始吧！



# 三、基础知识

## 1. 什么是 skill

skill 是一个包含以下内容的文件夹，如下表所示：

| 文件 / 文件夹名称 | 是否必需 | 功能说明                                   |
| ----------------- | -------- | ------------------------------------------ |
| SKILL.md          | **必需** | 带有 YAML frontmatter 的 Markdown 格式指令 |
| scripts/          | 可选     | 可执行代码文件（如 Python、Bash 等）       |
| references/       | 可选     | 按需加载的参考文档                         |
| assets/           | 可选     | 用于输出内容的模板、字体、图标等资源文件   |

## 2. 核心设计原则

### 渐进式披露

skill 是三层结构：

- 第一层（YAML frontmatter）：始终加载到 claude 的系统提示词中，让 claude 判断什么时候该用什么 skill，而无需将全部内容加载到上下文中；
- 第二层（SKILL.md）：当 claude 判断这个 skill 和当前任务相关时加载，包含完整的 skill 说明；
- 第三层（Linked files）：当前目录关联的其他文件，claude 可按需自主浏览和查阅。

这种渐进式设计可最大限度的减少 token 消耗，也保留了skill 专业能力。

### 可组合性

claude 可同时加载多个 skills，你的技能应该和其他技能兼容，而不要假设自己是唯一可用的技能。

### 可移植性

skill 在 claude.ai、claude 和 API 表现一致，只要创建一次就可在所有平台运行。



## 3. 面向 MCP 开发者：Skills + Connectors

如果你已经拥有了可运行的 MCP server，那么你已经完成了最难的部分。skill 是构建在 MCP 之上的知识层，它掌握你已经知道的工作流和最佳实践，claude 可以稳定地运用这些经验。



## 4. 和厨房的类比

**MCP** 提供了专业的厨房：包括工具、原料和设备

**skill** 提供食谱：指导如何做出美味饭菜的指南

它们协同使用时，用户无需理清每一个步骤，即可完成复杂任务。

| MCP（连接层）                                          | SKILL （知识层）                 |
| ------------------------------------------------------ | -------------------------------- |
| 将 Claude 与你的服务相连接（Notion、Asana、Linear 等） | 教会 Claude 如何高效使用你的服务 |
| 提供实时数据访问与工具调用能力                         | 沉淀工作流程与最佳实践           |
| Claude 能够做什么                                      | Claude 应该如何去做              |

### 5. 为什么技能（Skills）对你的 MCP 用户至关重要

#### ❌如果没有 Skill：

- 用户连接了 MCP 却不知道下一步该调用哪个接口；
- 你会频繁收到类似“如何用你的集成实现 X 功能”的疑问；
- 每次对话都要从零开始重新解释背景和流程；
- 用户 Prompt 的随机性导致工具调用结果不一致。
- 流程引导缺失导致的问题常被误认为是 MCP 本身的 Bug。

#### ✅ 有了 Skill ：

- 预设的工作流在需要时会自动触发；
- 确保工具调用始终稳定、可靠；
- 最佳实践被直接固化在 Skill 中。
- 极大地降低了用户上手门槛。

# 四、（重要）规划和设计

## 1. 从定义使用场景（Use Cases）开始

在编写任何代码之前，先明确你的 Skill 需要实现的 2-3 个具体场景。

**优秀的使用场景定义示例**：

```
场景名称：项目 Sprint 规划（Project Sprint Planning）

触发条件（Trigger）：用户输入“帮我规划本次冲刺”或“创建冲刺任务”。

执行步骤：
1. 通过 MCP 从 Linear 获取当前项目状态。
2. 分析团队的效率（Velocity）与负载能力（Capacity）。
3. 建议任务优先级。
4.在 Linear 中创建带有正确标签和估时的任务。

最终交付（Result）：完成冲刺规划并自动创建任务。
```

**核心自省问题**：

- 用户想达成什么目标？
- 这需要哪些工作流？
- 需要调用哪些工具（内置工具或 MCP 接口）？
- 需要引入哪些领域知识或最佳实践？

## 2. Skill 场景分类

Anthropic 总结了三种常见的使用场景。

### （1）场景一：文档（Document & Asset）创建

适用场景：生成高一致、高质量的产物，包括：文档，PPT，原型，设计稿等

典型案例：`frontend-design` 技能（另见：docx，pptx，xlsx等格式化插件）

**核心技术点**：

- 内置的样式和品牌标准；
- 输出格式标准化；
- 最终输出前进行质量检查；
- 仅用 Claude 的内置能力即可完成。

### （2）场景二：工作流自动化（Workflow Automation）

**适用场景**：通过一致的方法论处理多步流程，尤其擅长跨多个 MCP 服务进行协同编排。

**典型案例**：`skill-creator` 技能。

“引导式创建新技能。带用户走完从定义使用场景、生成 Frontmatter（前置元数据）、编写指令到最终校验的全流程。”

**核心技术点**：

- 流程拆分为多个步骤，每个步骤前都有验证；
- 标准化结构模板；
- 内置评审与优化建议；
- 迭代反馈闭环；

### （3）场景三：MCP增强（MCP enhancement）

**适用场景**：通过工作流引导，强化 MCP 服务提供的原始工具访问能力。

**典型案例**：`sentry-code-review` 技能（由 Sentry 官方提供）。

“利用 Sentry MCP 服务提供的错误监控数据，自动分析并修复 GitHub Pull Request 中检测到的 Bug。”

**核心技术点**：

- 按顺序调用多个 MCP 接口；
- 内置领域专家经验；
- 自动提供本需要用户输入的信息；
- 内置 MCP 异常的处理机制。

## 3. 定义成功标准

### 1. 如何判断 Skill 好用？

**量化指标（Quantitative metrics）**：

- 触发率达 90%：
  - 测试方法：运行 10-20 个相关测试查询，统计有多少次是自动加载 Skill，有多少次需要手动点选或显式提示。
- 在 X 次工具使用后完成任务：
  - 测试方法：对比开启和禁用 Skill 时完成同一任务的表现，统计 Tool Call 频次以及消耗的 Total Tokens。
- API 零报错率：
  - 测试方法：监控测试期间的 MCP 服务日志，追踪重试率（Retry rates）和错误代码。

**定性指标（Qualitative Metrics）**：

- 无需输入 promt 让 claude 做后续步骤：
  - 评估方式：在测试中记录你需要手动介入、重定向或进一步澄清的频率。
- 无需干预即可闭环：
  - 评估方式：针对同一请求运行 3-5 次，检查输出结果在结构一致性和质量上是否稳定，是否存在由于 User Correction 导致的反复修改。
- 跨会话结果一致性：
  - 评估方式：观察一个新用户在仅有最少引导的情况下，能否在第一次尝试时就顺利完成任务。

## 4. 技术细节

### （1）文件结构

```txt
your-skill-name/
├── SKILL.md                       # Required  - main skill file
├── scripts/                       # Optional  - executable code
│ ├── process_data.py              # Example
│ └── validate.sh                  # Example
├── references/                    # Optional - documentation
│ ├── api-guide.md                 # Example
│ └── examples/                    # Example
└── assets/                        # Optional - templates, etc.
 └── report-template.md            # Example
```

### (2) 核心开发规范（强制执行）

**（2.1）SKILL.md 命名规范**：

- **必须命名为：** `SKILL.md`（严格区分大小写），不接受 `SKILL.MD`、`skill.md` 或其他格式。

**（2.2）Skill 文件夹命名**：

- **推荐做法：** `notion-project-setup` ✅

- **禁用空格：** `Notion Project Setup` ❌

- **禁用下划线：** `notion_project_setup` ❌

- **禁用大驼峰/小驼峰：** `NotionProjectSetup` ❌

 **（2.3）禁止在 Skill 文件夹内放置 README.md**：

- **禁止：** 不要在 Skill 文件夹内部包含 `README.md`。
- **规则：** 所有的文档说明必须写在 `SKILL.md` 中，或者放在 `references/` 目录下。
- **注意：** 如果你在 GitHub 上发布，你仍然可以在**仓库根目录**保留一个 `README.md` 供人类开发者阅读，但 Skill 插件文件夹内部严禁出现该文件。

**（2.4）YAML Frontmatter：最关键的元数据配置**

**YAML Frontmatter** 是 Claude 决定是否加载（Load）该技能的唯一判定依据。务必确保这部分的配置准确无误。

最简化配置：

```yaml
---
name: your-skill-name
description: What it does. Use when user asks to [specific
phrases].
---
```

只需这段 Frontmatter 声明，Skill 即可生效。

**（2.5）字段要求**：

**name** （必须）：

- 仅限 `kebab-case`（短横线命名）。

- 不要使用空格、大写字母。

- 必须与 Skill **文件夹名称**保持完全一致。



**description** （必须）：

- 必须包含：这个 skill 是什么 和 什么时候用这个 skill
- 在 1024 字符以内
- 不要有 xml 标签 ( `<` 或者 `>`)
- 包含用户可能用到的具体任务短语；
- 声明关联的文件



**license** （可选）：

- 如果你打算将该 Skill 开源。

- 建议使用 `MIT` 或 `Apache-2.0`



**compatibility**（可选）：

- 1-500 字符以内；
- 声明环境依赖：指定的 IDE、必须的系统软件、网络权限等



metadata（可选）：

- 自定义的元数据；
- 推荐字段：author、version、mcp-server
- 示例：

```yaml
metadata:
  author: ProjectHub
  version: 1.0.0
  mcp-server: projecthub
```



**（2.6）安全约束**

Frontmatter 中的禁用项：

- **禁止使用 XML 尖括号 (`< >`)**；
- Skill 的名称（`name`）中禁止包含 `claude` 或 `anthropic` 字符（这些属于系统保留字）。

原因：

- Frontmatter 会被直接注入到 claude 的系统提示词中。这种限制是为了防止恶意内容通过提示词注入来攻击系统。



### （3）编写有效的 Skills

（3.1）description 字段

根据 Anthropic 技术博客的定义：

“这些元数据……提供了恰到好处的信息，让 Claude 能够判断在何时调用该技能，而**无需将其全部指令预加载到上下文（Context）中**。”

（3.2）结构

```
[What it does] + [When to use it] + [Key capabilities]
```

（3.3）写的不错的 description 例子：

```txt
# Good - specific and actionable
description: Analyzes Figma design files and generates
developer handoff documentation. Use when user uploads .fig
files, asks for "design specs", "component documentation", or
"design-to-code handoff".

# Good - includes trigger phrases
description: Manages Linear project workflows including sprint
planning, task creation, and status tracking. Use when user
mentions "sprint", "Linear tasks", "project planning", or asks
to "create tickets".

# Good - clear value proposition
description: End-to-end customer onboarding workflow for
PayFlow. Handles account creation, payment setup, and
subscription management. Use when user says "onboard new
customer", "set up subscription", or "create PayFlow account".
```

（3.4）写的不好的 description 例子：

```
# Too vague
description: Helps with projects.

# Missing triggers
description: Creates sophisticated multi-page documentation

systems.
# Too technical, no user triggers
description: Implements the Project entity model with hierarchical relationships.
```

### (4) 编写主要指令

写好 frontmatter 之后，要用 markdown 格式写实际要执行的指令

推荐的结构：

让你的 skill 使用下面的这个模板，把方括号的地方替换你实际的内容：

````yaml
-
name: your-skill
description: [...]
---

# Your Skill Name

# Instructions

### Step 1: [First Major Step]
Clear explanation of what happens.

Example:
```bash
python scripts/fetch_data.py --project-id PROJECT_ID
```
Expected output: [describe what success looks like]
````



**（5）写指令的最佳实践**

**指令需要是具体的、可执行的**

好的指令：

```
Run `python scripts/validate.py --input {filename}` to check
data format.
If validation fails, common issues include:
- Missing required fields (add them to the CSV)
- Invalid date formats (use YYYY-MM-DD)
```

不好的指令：

```
Validate the data before proceeding.
```

**包含错误处理**

```
# Common Issues
### MCP Connection Failed
If you see "Connection refused":
1. Verify MCP server is running: Check Settings > Extensions
2. Confirm API key is valid
3. Try reconnecting: Settings > Extensions > [Your Service] >
Reconnect
```

**清晰的说明引用文件**

```
Before writing queries, consult `references/api-patterns.md`
for:
- Rate limiting guidance
- Pagination patterns
- Error codes and handling
```

**渐进式披露**

让 SKILL.md 聚焦在核心行动指令上，把更多具体的细节放在 `references/` 下，并关联它。

# 五、测试和迭代

你可以根据需求，选择不同程度的测试方案：

- 在 claude.ai 进行手动测试：直接运行并观察行为，迭代快，无需配置；
- 在 claude code 进行脚本测试：编写自动化测试用例，在变更时进行重复的测试；
- Skills API 程序化测试：构建评估套件，针对定义的测试集进行系统化测试。

根据你的质量要求和 skill 可见范围选择匹配的方案。小团队内部使用的 skill 显然不同于部署给数千名企业员工使用的 skill。

> 专家建议：在扩展 skill 前先针对单一任务进行测试。

我们发现，最稳健的开发路径是：先盯着一个**高难度任务**反复调优，直到 Claude 能稳定跑通，然后将这套“通关方案”沉淀为 Skill。这种做法能充分利用 Claude 的**上下文学习（In-context Learning）**能力，且比大面积盲测的反馈效率更高。一旦单点逻辑打磨扎实，再通过增加测试用例来实现全场景覆盖。

## 1. 推荐的测试方法

根据早期实践经验，有效的 Skill 测试通常涵盖以下三个核心领域：

**（1）触发测试（Triggering tests）**

确保你的 Skill 在正确的时机被加载（Load）

**测试用例设计：**

- **显式意图测试**：当用户提交非常直观的任务指令时，Skill 能够正常触发。
- **模糊意图测试**：当用户换一种表述方式（同义词或口语化表达）请求时，Skill 依然能被调起。
- **负向干扰测试**：确保在用户讨论无关话题时，Skill **不会**被错误地误触发。

下面是一些例子：

```
Should trigger:
- "Help me set up a new ProjectHub workspace"
- "I need to create a project in ProjectHub"
- "Initialize a ProjectHub project for Q4 planning"
Should NOT trigger:
- "What's the weather in San Francisco?"
- "Help me write Python code"
- "Create a spreadsheet" (unless ProjectHub skill handles
sheets)
```



**（2）功能测试**

目标：验证 skill 的输出正确

测试用例：

- 验证生成的输出；
- 成功调用了 api；
- 进行了错误处理；
- 覆盖了边界条件。

例子：

```
Test: Create project with 5 tasks
Given: Project name "Q4 Planning", 5 task descriptions
When: Skill executes workflow
Then:
 - Project created in ProjectHub
 - 5 tasks created with correct properties
 - All tasks linked to project
 - No API errors
```

**(3) 性能对比**

目标：封装为 skill 后，任务结果优于基准线

基准线对比：

```
Without skill:
- User provides instructions each time
- 15 back-and-forth messages
- 3 failed API calls requiring retry
- 12,000 tokens consumed

With skill:
- Automatic workflow execution
- 2 clarifying questions only
- 0 failed API calls
- 6,000 tokens consumed
```

### 2. 使用 `skill-creator` skill

`skill-creator` 是一款专门辅助开发 Skill 的技能（可通过 Claude.ai 的插件目录获取，或下载至 Claude Code 中）。如果你已经拥有 MCP 服务并明确了最核心的 2–3 个工作流，通常只需 **15–30 分钟**，在单次会话中即可完成一个功能完备的 Skill 的构建与测试。

**创建 Skill：**

- 使用自然语言描述生成 skill；
- 产出带有完整 frontmatter 且格式严谨的 SKILL.md 文件；
- 自动推荐触发语句和结构

**评审 Skill**：

- 识别常见的问题（描述模糊，缺少触发条件或结构混乱等问题）
- 评估潜在的过度触发或触发失效的风险；
- 生成配套的测试用例。

**迭代优化**

- 在实际使用中遇到边界情况时，将这些 Bad case 喂回给 skill-creator
- 示例："请根据本次对话中发现的问题和解决方案，优化该 Skill 处理 [特定边界情况] 的逻辑。“

**使用方式：**

```
"Use the skill-creator skill to help me build a skill for [your use case]"
```

### 3. 基于反馈的迭代

skill 是持续演进的文档，请计划根据以下信号去迭代它：

**触发不足信号**

- 该加载时，却没有加载
- 用户手动让它生效
- 用户反复询问：“这玩意什么时候能用”

**解决**：加入特定技术术语的关键词

**过度触发信息**

- 在无关查询下被唤醒
- 用户频繁手动禁用
- 用户对 Skill 的核心用途感到困惑

**解决**：增加负向说明，提高描述的排他性和精确度

**执行层面的问题**

- 输出结果不一致

- API 频繁调用失败
- 用户总是要手动纠正

**解决**：优化 SKILL.md，加入错误处理逻辑

# 六、发布和分享

Skill 让你的 MCP 集成更加完整。当用户对比不同的连接器（Connector）时，带有 Skill 版本能提供更短的路径，让你在只有 MCP 方案中脱颖而出。

## 1. 当前分发模式（截止 2026 年1月）

**个人用户如何获取 Skill：**

1. 下载 Skill 文件夹；
2. 将文件夹打包为 Zip
3. 通过 Settings -> Capabilities -> Skills 上传至 Claude.ai
4. 或者，直接放在 Claude Code 的 skills 目录下

**企业级 Skill：**

管理员可全工作区部署（截止 2025年12月），且支持自动更新，统一管理

### 2. 分发标准

我们已将 **Agent Skills** 发布为一项开放标准。与 MCP 一样，我们认为 Skill 应该是可移植的——无论你使用 Claude 还是其他 AI 平台，同一个 Skill 都应当能够运行。当然，部分 Skill 会针对特定平台的特性进行深度优化，作者可以在 **`compatibility`（兼容性）** 字段中注明。我们正与生态合作伙伴共同推进该标准，目前的早期采用率令人振奋。

### 3. 通过 API 使用 Skill

针对程序化场景（如构建应用、智能体或自动化流），API 提供了对 Skill 管理与执行的直接控制。

**核心能力：**

- **`/v1/skills` 端点**：用于枚举和管理 Skill 资源。
- **`container.skills` 参数**：在调用 **Messages API** 时直接注入 Skill。
- **版本控制**：通过 Claude Console 进行统一的版本管理。
- **SDK 集成**：配合 **Claude Agent SDK** 快速构建自定义 Agent。

**使用 API 还是 Claude.ai 的时机**

| 使用场景                 | 最佳实践                |
| ------------------------ | ----------------------- |
| 用户直接使用了 Skills    | Claude.ai / Claude Code |
| 在开发阶段手动测试和迭代 | Claude.ai / Claude Code |
| 独立的工作流             | Claude.ai / Claude Code |
| 在应用程序中使用 Skill   | API                     |
| 大规模生产环境           | API                     |
| 自动化流水线和Agent 系统 | API                     |

参考：

[Skills API Quickstart]: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/quickstart
[Create Custom skills]: https://platform.claude.com/docs/en/api/beta/skills/create
[Skills in the Agent SDK]: https://platform.claude.com/docs/en/agent-sdk/skills

### 2. 现阶段推荐的分发方案

建议将你的 Skill 托管到 Github 仓库中，仓库应包含一份清晰的 README.md （供人类开发者阅读，注意这份 README.md 应位于仓库根目录，严禁放入 Skill 插件文件夹内），并附带有截图的使用示例。随后，在你的 MCP 文档中增加一个章节，链接至这个 Skill，解释两者协同使用的价值，并提供快速上手指南。 

**托管至 GitHub**

- 适用于开源的 Skill；
- 清晰的 README 文档，详尽的步骤
- 场景示例和截图

**在 MCP 仓库中进行关联文档说明**

- 从 MCP 文档链接至 skills
- 解释协同使用的价值
- 提供快速上手指南

编写安装指引

```
# Installing the [Your Service] skill
1. Download the skill:
 - Clone repo: `git clone https: /github.com/yourcompany/
 skills`
 - Or download ZIP from Releases
2. Install in Claude:
 - Open Claude.ai > Settings > skills
 - Click "Upload skill"
 - Select the skill folder (zipped)
3. Enable the skill:
 - Toggle on the [Your Service] skill
 - Ensure your MCP server is connected
4. Test:
 - Ask Claude: "Set up a new project in [Your Service]"
```

**定位你的 SKILL**

你对 Skill 的描述方式决定了用户能否理解其价值，并最终产生试用的动力。在编写 **README**、**技术文档**或**推广内容**时，请务必遵循以下原则：

聚焦产出（Outcomes），而非功能（Features）
好的描述

```
"The ProjectHub skill enables teams to set up complete project
workspaces in seconds — including pages, databases, and
templates — instead of spending 30 minutes on manual setup."
```

错误的描述：

```
"The ProjectHub skill is a folder containing YAML frontmatter
and Markdown instructions that calls our MCP server tools."
```

**重点突出 MCP + Skill 协同的故事：**

```
"Our MCP server gives Claude access to your Linear projects.
Our skills teach Claude your team's sprint planning workflow.
Together, they enable AI-powered project management."
```

# 七、设计模式和故障排查

这些模式源自早期开发者和内部团队的实践沉淀。它们代表了行之有效的**通用方法论**，而非死板的套路模板。

## 1. 选择你的设计路径：问题导向 vs 工具导向

你可以把这想象成逛“家得宝（Home Depot，大型家装超市）”。你可能会带着**问题**走进去——“我得修个橱柜”，然后店员指引你找到正确的工具；或者你先看中了一把**新电钻**，然后询问如何用它完成特定的活计。

Skill 的运作逻辑完全一致：

- **问题导向（Problem-First）**：“我需要搭建一个项目空间” -> 你的 Skill 负责编排一系列正确的 MCP 调用顺序。用户只需要描述产出，Skill 负责操纵底层工具。
- **工具导向（Tool-First）**：“我已经连接了 Notion 的 MCP 插件” -> 你的 Skill 会教会 Claude 针对该工具最佳实践和工作流。用户已经有访问权限，而 Skill 提供专家级操作经验。

### 2. 模式一：顺序工作流编排

**适用场景**：用户需要按照特定顺序执行多步骤流程

**示例结构**：

```
# Workflow: Onboard New Customer
### Step 1: Create Account
Call MCP tool: `create_customer`
Parameters: name, email, company
### Step 2: Setup Payment
Call MCP tool: `setup_payment_method`
Wait for: payment method verification
### Step 3: Create Subscription
Call MCP tool: `create_subscription`
Parameters: plan_id, customer_id (from Step 1)
### Step 4: Send Welcome Email
Call MCP tool: `send_email`
Template: welcome_email_template
```

**核心技术点**：

- 明确的步骤排序

- 步骤间的依赖关系处理

- 每一阶段的校验逻辑

- 失败时的回滚指令建议



### 3. 模式二：多 MCP 协同工作

**使用场景**：工作流跨越多个不同的服务和平台

**典型案例**：从设计稿到开发实现的交付流程

```
# Phase 1: Design Export (Figma MCP)
1. Export design assets from Figma
2. Generate design specifications
3. Create asset manifest
### Phase 2: Asset Storage (Drive MCP)
1. Create project folder in Drive
2. Upload all assets
3. Generate shareable links
### Phase 3: Task Creation (Linear MCP)
1. Create development tasks
2. Attach asset links to tasks
3. Assign to engineering team
### Phase 4: Notification (Slack MCP)
1. Post handoff summary to #engineering
2. Include asset links and task references
```

**核心技术点**：

- 明确的阶段拆分
- 不同 MCP 之间的数据传递
- 进入下一阶段前的状态校验
- 集中式的错误处理逻辑

### 4. 模式三：迭代优化

**使用场景**：输出质量随迭代次数增加而提升的场景。

**典型案例**：报告生成。

```
# Iterative Report Creation
### Initial Draft
1. Fetch data via MCP
2. Generate first draft report
3. Save to temporary file
### Quality Check
1. Run validation script: `scripts/check_report.py`
2. Identify issues:
 - Missing sections
 - Inconsistent formatting
 - Data validation errors
### Refinement Loop
1. Address each identified issue
2. Regenerate affected sections
3. Re-validate
4. Repeat until quality threshold met
### Finalization
1. Apply final formatting
2. Generate summary
3. Save final version
```

**核心技术点**：

- 明确的质量衡量标准
- 循环式的改进逻辑
- 验证脚本的介入
- 设定明确的停止迭代条件

### 5. 模式四：上下文感知的工具选择

**适用场景**：实现相同的目标，但需根据具体上下文调用不同的工具。 

**典型案例**：文件存储逻辑（如：根据文件大小或类型自动选择本地存储、云端或数据库）。

```
# Smart File Storage
### Decision Tree
1. Check file type and size
2. Determine best storage location:
 - Large files (>10MB): Use cloud storage MCP
 - Collaborative docs: Use Notion/Docs MCP
 - Code files: Use GitHub MCP
 - Temporary files: Use local storage
### Execute Storage
Based on decision:
- Call appropriate MCP tool
- Apply service-specific metadata
- Generate access link
### Provide Context to User
Explain why that storage was chosen
```



**核心技术点**：

- 明确的决策判断标准
- 备选（Fallback）方案配置
- 决策过程的透明化说明

### 6. 模式五：领域智能

**适用场景**：你的 Skill 在工具访问之外，还需提供专业的领域知识。 

**典型案例**：金融合规审计。

```
# Payment Processing with Compliance
### Before Processing (Compliance Check)
1. Fetch transaction details via MCP
2. Apply compliance rules:
 - Check sanctions lists
 - Verify jurisdiction allowances
 - Assess risk level
3. Document compliance decision
### Processing
IF compliance passed:
 - Call payment processing MCP tool
 - Apply appropriate fraud checks
 - Process transaction
ELSE:
 - Flag for review
 - Create compliance case
### Audit Trail
- Log all compliance checks
- Record processing decisions
- Generate audit report
```



**核心技术点**：

- 在逻辑中嵌入领域专业知识
- 执行操作前先进行合规性检查
- 详尽的文档说明
- 明确的治理与监管逻辑

### 7. 故障排查

**（7.1）Skill 无法上传**

错误： "Could not find SKILL.md in uploaded folder"

原因： SKILL.md 文件不存在

解决：确保 SKILL.md 存在（注意大小写）



Error: "Invalid frontmatter"

原因：YAML 格式错误

常见错误：

```
# Wrong - missing delimiters
name: my-skill
description: Does things
# Wrong - unclosed quotes
name: my-skill
description: "Does things
# Correct
---
name: my-skill
description: Does things
---
```



Error: "Invalid skill name"

原因：name 中含有空格和下划线

例如：

```
# Wrong
name: My Cool Skill
# Correct
name: my-cool-skill
```



**（7.2）SKILL 无法被触发**

现象：Skill 无法被自动触发

解决：

修改你的 `description` 字段。参考“描述字段”章节中的优劣案例。

快速自检清单：

- 是否过于笼统？

- 是否包含了用户真实的触发短语？
- 是否提及了相关的技术细节？

调试方法：

直接询问 Claude：“你会在什么情况下使用 [Skill 名称] 技能？”Claude 会引用该 Skill 的描述。根据其反馈中缺失的信息进行针对性调整。



**（7.3）Skill 触发过于频繁**

现象：在处理无关查询时，Skill 也会被错误地触发

解决：

1 添加负向触发说明

```
description: Advanced data analysis for CSV files. Use for
statistical modeling, regression, clustering. Do NOT use for
simple data exploration (use data-viz skill instead).
```

2 修改为更加具体的描述

```
# Too broad
description: Processes documents
# More specific
description: Processes PDF legal documents for contract review

```

3 澄清范围

```
description: PayFlow payment processing for e-commerce. Use
specifically for online payment workflows, not for general
financial queries.
```



**（7.4）MCP 连接问题**

**现象**：Skill 成功加载，但 MCP 调用失败。

**排查清单：**

1. 验证 MCP 服务已连接

- **Claude.ai**：进入 **Settings > Extensions > [你的服务]**。
- **确认状态**：应显示为 **"Connected"（已连接）**。

2. 检查身份验证（Auth）

- **API 密钥**：确保 Key 有效且未过期。
- **权限范围**：确认已授予必要的 Permissions/Scopes。
- **OAuth 令牌**：检查 Token 是否需要刷新。

3. 独立测试 MCP 能力

- **直接调用**：在不启动 Skill 的情况下，让 Claude 直接调用 MCP（例如：“使用 [服务名称] MCP 获取我的项目清单”）。
- **排除法**：如果直接调用也失败，说明问题出在 **MCP 服务**本身，而非 Skill 逻辑。

4. 核对工具名称（Tool Names）

- **引用一致性**：确保 Skill 脚本中引用的 MCP 工具名称完全正确。
- **查阅文档**：对照 MCP 服务器的官方文档或定义文件。
- **区分大小写**：工具名称通常是**大小写敏感**的。



**（7.5）指令未按预期执行**

现象：Skill 成功加载，但 Claude 未按预设逻辑执行任务

常见原因：

1 指令过于冗长

- 保持指令简洁
- 使用项目符号和数字列表，结构化表达
- 将复杂的参考资料和详细说明移到独立的文件中

2 关键指令被淹没

- 将最重要的指令放在 SKILL.md 的前面
- 使用 ## 重要 或者 ## 关键等二级标题进行强调
- 适度重复关键地方

3 语言描述存在歧义

```
# Bad
Make sure to validate things properly
# Good
CRITICAL: Before calling create_project, verify:
- Project name is non-empty
- At least one team member assig
```

进阶技术：

对于**关键校验（Critical Validations）**，建议捆绑一个专门的脚本来执行程序化检查，而不是单纯依赖语言指令。**代码是确定性的，而语言理解则不是。** 这种模式的典型案例可以参考 **Office** 相关的 Skill。



**（7.6）模型偷懒**

加入显示的激励逻辑

```
# Performance Notes
- Take your time to do this thoroughly
- Quality is more important than speed
- Do not skip validation steps
```



**（7.7）大上下文的问题**

现象：Skill 响应变慢或者输出质量明显下降

原因：

- Skill 内容太多了
- 同时启用的 SKill 太多了
- 全量加载而非渐进式加载

解决：

- 优化 SKILL.md 的体积
  - 将复杂的参考资料放到 `reference/` 下
  - 在主文件中使用链接指向参考文件，而非直接嵌入全文
  - 将 SKILL.md 的篇幅控制在 5000 字符以内
- 减少同时启用的 Skill 数量
  - 检查是否同时启用超过了20-50个 skill
  - 按需启用skill
  - 将关联的能力整合成 skill 包

# 八、资源和引用

如果这是你第一次创建 Skill，建议你先阅读 `Best Practices Guide`，然后选择性阅读相关文章。

### 1. 官方文档

**Anthropic Resources:**

[Best Practices Guide](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)

[Skills Documentation](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)

[API Reference](https://platform.claude.com/docs/en/api/overview)

[MCP Documentation](https://modelcontextprotocol.io/docs/getting-started/intro)

**博客文章：**

[Introducing Agent Skills](https://claude.com/blog/skills) 

[Engineering Blog: Equipping Agents for the Real World](https://claude.com/blog/equipping-agents-for-the-real-world-with-agent-skills) 

[Skills Explained](https://claude.com/blog/skills-explained) 

[How to Create Skills for Claude](https://claude.com/blog/how-to-create-skills-key-steps-limitations-and-examples) 

[Building Skills for Claude Code](https://claude.com/blog/building-skills-for-claude-code) 

[Improving Frontend Design through Skills](https://claude.com/blog/improving-frontend-design-through-skills)

### 2. Skill 例子：

公共仓库：[anthropics/skills](https://github.com/anthropics/skills)

### 3. 工具和能力

**skill-creator skill:**

- 内置于 Claude.ai 并支持 Claude Code

- 能够根据描述自动生成 Skill

- 提供审查并给出改进建议

- 使用指令：“Help me build a skill using skill-creator”

**验证：**

- **skill-creator** 可以评估你的技能

- 使用指令：“Review this skill and suggest improvements”

### 4. 获得支持

技术问题，请访问 [Claude Developers Discord](https://discord.com/invite/6PPFFzqPDZ) 的社区论坛。

bug 报告，Github issues，提交至：https://github.com/anthropics/skills/issues，请务必包含 **Skill 名称**、**具体错误信息**以及**复现步骤**。



