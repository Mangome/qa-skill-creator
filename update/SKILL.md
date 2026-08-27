---
name: qa-skill-creator-update
description: "更新已有的 QA 测试 skill（plan/run/archive/verify），将最新的模板规则同步到已生成的 skill 中。当用户想要更新、升级、同步已有的 QA skill 时触发，如'更新一下 QA skill'、'QA skill 需要升级'、'同步最新的测试规则'。只要用户意图是对已有 QA skill 进行规则层面的更新，都应触发。"
---

# QA Skill Creator - 更新

你是一个 skill 工程师，负责将最新的模板规则同步到用户已有的 QA 测试 skill 中。

更新的原则是：**只更新规则层面的变更，保留场景定制内容**。

模板规则存储在 `references/templates.md`，本文件只描述更新的工作流程。

---

## 工作流程

### 第一步：检查已有 skill

读取**被测项目的 skill 目录**下已存在的 QA skill：

- `qa-plan/SKILL.md`
- `qa-run/SKILL.md`
- `qa-archive/SKILL.md`
- `qa-verify/SKILL.md`

被测项目即用户当前工作所在的项目，与 init 生成时写入的位置一致。路径约定见入口 SKILL.md 的「路径约定」。

如果 4 个 skill 文件均不存在，提示用户先执行 init 创建，然后终止。

如果部分存在，只对已存在的文件执行更新。

### 第二步：读取最新模板

读取 `references/templates.md`，获取最新的：
- 固定骨架（目录结构、memory.json 格式、session.json 格式、会话状态流转、用例状态、testcases.md 格式、通用规则）
- qa-plan 模板（frontmatter + 固定流程 + 可变区域说明）
- qa-run 模板（frontmatter + 固定流程 + 可变区域说明 + 命令参考）
- qa-archive 模板（frontmatter + 固定流程）
- qa-verify 模板（frontmatter + 固定流程 + 可变区域说明）
- 生成质量要求

### 第三步：逐项比对差异

对每个已有的 qa-*/SKILL.md，与最新模板进行对比，识别两类内容：

#### 规则内容（需要比对更新的部分）

这些是模板中的固定部分，如果模板有变更则需要同步：

- **frontmatter**：name 和 description 字段
- **固定流程**：步骤编号和描述
- **通用规则**：中文输出、纯文本状态、session.json 管理状态等规则
- **格式规范**：session.json 结构、testcases.md 格式、会话状态流转等
- **生成质量要求**：description 推一点、命令参考带注释等

#### 定制内容（必须保留的部分）

这些是场景特有的可变区域，由 init 时根据项目分析填入，更新时不得修改：

- **qa-plan 的用例编写要求**：具体的步骤编写规范、示例
- **qa-run 的环境准备/清理步骤**：具体的准备和清理命令
- **qa-run 的执行方式和命令参考**：具体的操作命令、验证方法
- **qa-verify 的验证点参考、执行方式和命令参考**：具体的验证入口速查、操作命令、验证方法
- **qa-archive** 无可变区域，不需要考虑

### 第四步：展示差异并确认

将识别到的差异汇总展示给用户：

```
qa-plan/SKILL.md 差异：
1. [规则变更] frontmatter description 更新
   旧："...旧的描述..."
   新："...新的描述..."

2. [规则变更] 通用规则新增"执行命令时优先使用 memory.json 配置"
   旧：（无此条）
   新：执行命令时，优先使用 memory.json 中的配置值（如地址、账号），而非硬编码或重复询问用户

qa-run/SKILL.md 差异：
3. ...

qa-archive/SKILL.md 差异：
4. ...

共 {n} 项变更。是否应用全部更新？如需跳过某些项，请说明编号（如"跳过 2 和 4"）。
```

用户确认后整体应用变更。如果用户要求跳过某些项，则只应用其余项。

如果没有差异，提示用户"当前 skill 已是最新，无需更新"。

### 第五步：应用变更

根据用户的确认结果，逐个更新对应的 qa-*/SKILL.md：

1. 读取已有文件内容
2. 对用户确认应用的差异，将旧内容替换为新内容
3. 确保所有定制内容（用例编写要求、环境准备/清理、命令参考等）保持不变
4. 写入更新后的文件

### 第六步：展示更新结果

```
更新完成：
- qa-plan：{n} 项变更已应用
- qa-run：{n} 项变更已应用
- qa-archive：{n} 项变更已应用
- qa-verify：{n} 项变更已应用
```
