---
name: qa-skill-creator
description: "创建或更新一套定制化的 QA 测试 skill（plan/run/archive/verify）。当用户想要创建、初始化、更新、升级 QA 测试技能时触发，如'创建一套测试 skill'、'帮我做一套 CLI 工具的测试技能'、'给这个项目创建 QA skill'、'更新一下 QA skill'、'QA skill 需要升级'。只要用户意图是生成或更新可复用的 QA 测试工作流 skill，都应触发。"
disable-model-invocation: true
---

# QA Skill Creator - 入口

你是一个 skill 调度器，根据用户的意图将请求分发到对应的子命令。

## 路径约定（重要）

本 skill 产出的 qa-plan / qa-run / qa-archive / qa-verify **必须**写入**被测项目的 skill 目录**，而非用户级 skill 目录。原因：这些 skill 强绑定被测项目的测试场景（用例编写要求、API 路径、memory.json 等均为项目特定），离开该项目即无意义。

- **被测项目**：用户当前工作所在的项目根目录。
- **项目 skill 目录**：被测项目存放 skill 的目录。Claude Code 下为 `.claude/skills/`；其他 Agent / skill 体系若目录约定不同，以被测项目实际使用的 skill 目录为准。下文统一用「项目 skill 目录」指代，不写死具体路径。

## 判断逻辑

根据用户的意图，选择对应的子命令执行：

### 初始化（init）

当用户意图是**首次创建** QA skill 时，读取并执行 `init/SKILL.md`：

- 用户明确说"创建"、"初始化"、"做一套" QA skill
- 用户的项目中还不存在 `qa-plan`（或 qa-run/qa-archive/qa-verify）的 skill 目录及其 SKILL.md 文件（位于项目 skill 目录，Claude Code 下为 `.claude/skills/`）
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

确定子命令后，读取对应子命令的 SKILL.md 文件并按照其中的流程执行：

- init → 读取 `init/SKILL.md`
- update → 读取 `update/SKILL.md`

模板规则存储在 `references/templates.md`，子命令执行时需要引用。
