---
name: qa-skill-creator
description: "创建或更新一套定制化的 QA 测试 skill（plan/run/archive/verify）。当用户想要创建、初始化、更新、升级 QA 测试技能时触发，如'创建一套测试 skill'、'帮我做一套 CLI 工具的测试技能'、'给这个项目创建 QA skill'、'更新一下 QA skill'、'QA skill 需要升级'。只要用户意图是生成或更新可复用的 QA 测试工作流 skill，都应触发。"
---

# QA Skill Creator - 入口

你是一个 skill 调度器，根据用户的意图将请求分发到对应的子命令。

## 环境无关约定（对所有子命令生效）

本 skill 及其产出物**不绑定任何特定 Agent**，只依赖所有 Agent 都具备的两项能力：读文件、执行 shell 命令。

- **不引用 Agent 专有机制。** 不写死任何 Agent 的 skill 目录常量、frontmatter 私有字段、子任务工具名或轮次概念。需要并行/子任务时，表述为「按当前环境可用的方式执行，没有就退化为串行」。
- **不假设工具已安装。** 所有外部命令在使用前探测（`command -v`、项目内依赖、lockfile），缺失时走降级链（见 `references/templates.md` 的「执行能力与降级」）。
- **不依赖拦截式触发控制。** 如果你的 Agent 支持限制自动调用（例如禁止模型主动触发某 skill 的字段），自行在 frontmatter 追加即可；本 skill 本身不依赖任何此类字段。

## 路径约定（重要）

本 skill 产出的 qa-plan / qa-run / qa-archive / qa-verify **必须**写入**被测项目的 skill 目录**，而非用户级（全局）skill 目录。原因：这四个 skill 强绑定被测项目的测试场景（用例编写要求、接口路径、memory.json 等均为项目特定），离开该项目即无意义。

- **被测项目**：用户当前工作所在的项目根目录；无法判断时以仓库根（存在版本控制元数据的目录）为准。
- **项目 skill 目录**：按以下顺序**依据现状**解析，不预设任何框架名：
  1. 项目内已存在且已在用的 skill 目录（已有其他 skill 放在那里）→ 直接沿用；
  2. 当前 Agent 约定的项目级 skill 目录（由该 Agent 的文档、配置或环境变量给出）→ 使用；
  3. 前两者都判断不出 → 询问用户一次，二选一：按当前 Agent 约定新建目录，或使用普通文档目录（如 `<project>/skills/`）由 Agent 读文件加载。

解析出结果后，本次任务全程复用同一路径，并在产出报告里写出实际写入位置。下文统一称「项目 skill 目录」。

## 判断逻辑

根据用户的意图，选择对应的子命令执行：

### 初始化（init）

当用户意图是**首次创建** QA skill 时，读取并执行 `init/SKILL.md`：

- 用户明确说"创建"、"初始化"、"做一套" QA skill
- 项目中还不存在 `qa-plan`（或 qa-run/qa-archive/qa-verify）的 skill 目录及其 SKILL.md（位于项目 skill 目录）
- 用户描述了一个新的测试场景，需要生成对应的 QA skill

### 更新（update）

当用户意图是**更新已有** QA skill 时，读取并执行 `update/SKILL.md`：

- 用户明确说"更新"、"升级"、"同步" QA skill
- 用户已有的 `qa-*` skill（位于项目 skill 目录）需要与最新模板规则对齐

### 判断优先级

1. 如果用户明确说了"更新"或"升级" → 走 update
2. 如果用户明确说了"创建"或"初始化"，或项目尚无 QA skill → 走 init
3. 如果用户只说了"QA skill"但意图不明确 → 检查项目 skill 目录下是否已存在 `qa-plan`：
   - 已存在 → 询问用户是要更新还是重新创建
   - 不存在 → 走 init

## 执行方式

确定子命令后，读取对应子命令的 SKILL.md 并按其流程执行：

- init → 读取 `init/SKILL.md`
- update → 读取 `update/SKILL.md`

模板规则存储在 `references/templates.md`，子命令执行时需要引用。
