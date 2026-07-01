# qa-skill-creator

> 一个可复用的 QA 测试 skill 生成器。根据你的项目自动生成一套定制化的 QA 测试工作流（qa-plan / qa-run / qa-archive），适配任意支持 skill 体系的 AI Agent。支持 UI / API / CLI 三类被测目标，用例自动按依赖关系 DAG 并行调度执行。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

`qa-skill-creator` 是一个 **skill 生成器**（meta-skill）：它本身不直接测试你的项目，而是根据被测项目的特征，为你**生成**三个配套的 QA 测试 skill——`qa-plan`（写用例）、`qa-run`（跑用例）、`qa-archive`（归档会话）。生成的 skill 强绑定被测项目，安装到被测项目的 skill 目录中使用。

它设计上**不与任何具体 Agent 绑定**：内部一律使用相对路径（`testcase/` 目录），不写死 `.claude/skills/` 等 Agent 专有路径，因此可被任意支持 skill 体系的 Agent 加载执行。

---

## 目录

- [特性](#特性)
- [工作原理](#工作原理)
- [安装](#安装)
- [快速上手](#快速上手)
- [产出物结构](#产出物结构)
- [更新已有 skill](#更新已有-skill)
- [前置条件与限制](#前置条件与限制)
- [贡献](#贡献)
- [许可证](#许可证)

---

## 特性

- **自动生成定制化 QA 工作流**：分析项目代码后，针对项目特征（UI / API / CLI / 全栈）推荐测试方式，生成贴合场景的三个 skill。
- **DAG 并行调度**：用例通过「依赖」与「互斥」标注构建依赖图，拓扑排序后分层并行执行——有依赖的串行，无依赖的并行，默认并发上限 5。
- **依赖与互斥标注**：每条用例显式标注依赖（需输出传递）和互斥（共享有状态环境）关系，执行时据此调度，避免并发冲突。
- **跨 Agent 通用**：生成的 skill 只依赖被测项目自身的 `testcase/` 目录，不写死任何 Agent 专有路径，可被任意支持 skill 体系的 Agent 加载。
- **三种测试方式**：UI（[playwright-cli](https://github.com/microsoft/playwright-cli)）、API（curl）、CLI（bash），并支持自定义方式。
- **跨会话记忆**：`memory.json` 持久化服务地址、测试账号等跨会话不变的配置，避免每次重复提供。
- **会话状态机**：`planning → confirmed → testing → done`，支持多个并行活跃会话，归档后留存完整记录。

---

## 工作原理

```
                       ┌──────────────────────┐
   一次安装（用户级） → │  qa-skill-creator     │  生成器（本仓库）
                       │  （meta-skill）       │
                       └──────────┬───────────┘
                                  │ 分析项目代码，按场景生成
                                  ▼
                  ┌───────────────────────────────────┐
                  │  被测项目 skill 目录（项目级）      │
                  │  ├── qa-plan/SKILL.md   写用例     │
                  │  ├── qa-run/SKILL.md    跑用例     │
                  │  └── qa-archive/SKILL.md 归档会话  │
                  └───────────────────────────────────┘
                                  │
                                  ▼
                       ┌──────────────────────┐
   日常测试循环 ─────→ │  testcase/            │  被测项目内
                       │  ├── memory.json      │  跨会话配置
                       │  └── sessions/        │  测试会话
                       │      ├── active/      │
                       │      └── archive/     │
                       └──────────────────────┘
```

**两件重要的事，请分开理解：**

1. **`qa-skill-creator`（生成器）装在用户级 skill 目录** —— 它是个跨项目反复用的元工具，装一次到处用。
2. **它生成的 `qa-plan` / `qa-run` / `qa-archive` 装在被测项目的 skill 目录** —— 这三个 skill 强绑定被测项目的测试场景（用例要求、API 路径、账号等均为项目特定），离开该项目即无意义。

---

## 安装

### 方式一：`npx skills add`（推荐，跨 Agent 通用）

通过 [vercel-labs/skills](https://github.com/vercel-labs/skills) 这个开放 Agent skill 生态安装，它会自动把 skill 装到当前 Agent 对应的 skill 目录，无需手动记路径：

```bash
npx skills add github:Mangome/qa-skill-creator
```

### 方式二：git clone 到 skill 目录

如果你想手动控制安装位置，直接 clone 到 Agent 的用户级 skill 目录即可。不同 Agent 的目录约定不同，以下是已验证的三家：

```bash
# Claude Code
git clone https://github.com/Mangome/qa-skill-creator.git ~/.claude/skills/qa-skill-creator

```

> 仓库根目录就是 skill 本身（`SKILL.md` 在根目录），因此直接 clone 到 `<skill 目录>/qa-skill-creator/` 即可，路径天然对齐。

安装后，在你的被测项目中通过斜杠命令手动触发（本 skill 设置了 `disable-model-invocation: true`，不会被 Agent 自动识别）：

> /qa-skill-creator 给这个项目创建一套 QA skill

---

## 快速上手

下面以一个**虚构的小型 API 项目**为例，展示完整的三步循环。假设被测项目有一组用户管理接口：

- `POST /api/users` 创建用户
- `GET /api/users/:id` 查询用户
- `DELETE /api/users/:id` 删除用户

### 第 1 步：创建 QA skill（一次性）

在被测项目中通过斜杠命令手动触发（本 skill 设置了 `disable-model-invocation: true`，不会被 Agent 自动识别，必须手动调用）：

> /qa-skill-creator 给这个项目创建一套 QA skill

`qa-skill-creator` 会分析项目、识别出这是 HTTP API 项目、推荐 **api 方式（curl）**，与你确认后在被测项目的 skill 目录下生成 `qa-plan` / `qa-run` / `qa-archive` 三个 skill。

### 第 2 步：qa-plan —— 写用例

> 帮我测试一下用户管理接口

`qa-plan` 阅读相关代码、检查测试依赖、创建会话，生成 `testcases.md`。用例会显式标注依赖与互斥关系，这是后续 DAG 调度的依据：

```markdown
# 测试用例 - 用户管理接口

## 用例概览

| 编号 | 用例 | 方式 | 依赖 | 互斥 |
|------|------|------|------|------|
| TC-001 | 创建用户 | api | - | - |
| TC-002 | 查询用户 | api | TC-001 | - |
| TC-003 | 删除用户 | api | TC-001 | - |

---
## TC-001 创建用户
- **测试方式：** api
- **前置条件：** 服务已启动，memory.json 中有 baseUrl 与 credentials
- **依赖用例：** -
- **互斥用例：** -
- **步骤：**
  1. POST /api/users，body: {"username":"testuser","email":"t@e.com"}
- **预期结果：** 返回 201，响应体包含新建用户的 id

## TC-002 查询用户
- **测试方式：** api
- **依赖用例：** TC-001
- **互斥用例：** -
- **步骤：**
  1. GET /api/users/{TC-001 返回的 id}
- **预期结果：** 返回 200，username 为 testuser
```

确认用例后，会话状态从 `planning` 进入 `confirmed`。

### 第 3 步：qa-run —— 跑用例

> 执行测试

`qa-run` 根据依赖关系构建 DAG 并分层执行：

```
第 0 层（并行执行）：
  TC-001（创建用户，无依赖）
第 1 层（等待第 0 层完成后）：
  TC-002（查询，依赖 TC-001）、TC-003（删除，依赖 TC-001）  ← 二者操作不同资源，可并行
```

执行结果写入 `session.json`：

```json
{
  "id": "20260630-user-api",
  "scope": "用户管理接口",
  "status": "testing",
  "testcases": {
    "TC-001": { "status": "通过", "actualResult": "返回 201，id=42" },
    "TC-002": { "status": "通过", "actualResult": "返回 200，username=testuser" },
    "TC-003": { "status": "失败", "actualResult": "返回 500", "errorDescription": "删除接口返回 500，未删除记录" }
  }
}
```

> 注意：失败记录只描述现象，不推测原因或涉及的代码文件。全通过才会进入 `done`，有失败则保持 `testing` 以便复测。

### 第 4 步：qa-archive —— 归档会话

> 归档测试

`qa-archive` 统计各状态数量、生成摘要，把会话目录从 `sessions/active/` 移到 `sessions/archive/`，留存完整记录。

---

## 产出物结构

`qa-skill-creator` 生成的三个 skill 会在被测项目下维护一个 `testcase/` 目录，结构如下：

```
testcase/
  memory.json              # 跨会话持久化的配置（服务地址、账号等），文件不存在视为空对象
  sessions/
    active/                # 活跃会话（可多个并行）
      {yyyymmdd}-{slug}/
        session.json       # 会话状态 + 各用例执行状态
        testcases.md       # 用例定义（步骤、预期结果，不含执行状态）
    archive/               # 已归档会话
      {yyyymmdd}-{slug}/
        session.json
        testcases.md
```

**关键设计：用例定义与执行状态分离。**

- `testcases.md` 只记录用例定义（步骤、预期结果、依赖、互斥），不记录执行状态。
- `session.json` 的 `testcases` 字段统一管理每条用例的状态：`待执行 | 通过 | 失败 | 待复测`。

**会话状态流转：**

```
planning → confirmed → testing → done
                     ↑        |
                     |________|  （仍有失败时，再次 run 回到 testing）
```

**memory.json 示例：**

```json
{
  "baseUrl": "http://localhost:3000",
  "apiBaseUrl": "http://localhost:8080/api",
  "credentials": { "username": "admin", "password": "123456" },
  "custom": { "maxParallel": 5 }
}
```

`memory.json` 只记录跨会话不变的信息，合并写入，不删除已有字段。`custom.maxParallel` 控制并行执行的最大并发数，默认 5。

> 完整的模板规则（固定骨架、可变区域、各测试方式的命令参考、生成质量要求）见 [`references/templates.md`](./references/templates.md)。

---

## 更新已有 skill

当 `qa-skill-creator` 的模板规则升级后，可以用 **update** 子命令把最新规则同步到已生成的 skill，**只更新规则层、保留场景定制内容**：

> 更新一下 QA skill

update 会逐项比对差异（frontmatter、固定流程、通用规则、格式规范等需要同步；用例编写要求、环境准备、命令参考等场景定制内容保持不变），列出变更项供你确认后应用。详见 [`update/SKILL.md`](./update/SKILL.md)。

---

## 前置条件与限制

为了让 README 如实反映这套 skill 的依赖，请留意：

- **`qa-skill-creator` 需手动触发。** 本 skill 设置了 `disable-model-invocation: true`，Agent 不会根据自然语言意图自动调用它，需通过斜杠命令显式触发（如 `/qa-skill-creator ...`）。它生成的 `qa-plan` / `qa-run` / `qa-archive` 不受此限制，仍可由 Agent 根据用户意图自动触发。
- **Agent 需支持 skill 体系与并行 subagent 调用。** `qa-run` 的 DAG 并行调度要求 Agent 能在同一个 turn 内同时启动多个 subagent。已在 Claude Code、opencode、codebuddy 上验证；不支持并行 subagent 的 Agent 上，并行用例会退化为串行。
- **ui 方式需额外安装 [playwright-cli](https://github.com/microsoft/playwright-cli)。** 这是一个面向 coding agent 的 Playwright CLI（`npm install -g @playwright/cli@latest`），比 MCP 更省 token。仅当你的被测项目含 UI 界面、且选用 ui 方式时才需要。
- **api 方式需 `curl`。**
- **被测服务、测试数据、测试账号需自备。** 本 skill 不提供被测项目本身，也不提供测试样本数据；`qa-plan` 会在执行前检查依赖是否齐备并询问你补全。

---

## 贡献

欢迎提 Issue 和 PR。本仓库结构：

```
qa-skill-creator/
  SKILL.md                 # 入口：调度器，按意图分发到 init / update
  init/SKILL.md            # 初始化子命令：分析项目并生成 3 个 skill
  update/SKILL.md          # 更新子命令：同步最新模板规则到已有 skill
  references/templates.md  # 模板规则（init 与 update 共用）
```

修改模板规则请编辑 `references/templates.md`；修改生成/更新流程请编辑对应的 `init/SKILL.md` 或 `update/SKILL.md`。提交前请确保改动与现有中文语境和纯文本状态约定保持一致。

如果这个项目对你有帮助，欢迎在 [GitHub](https://github.com/Mangome/qa-skill-creator) 给个 ⭐ Star。

---

## 许可证

[MIT](./LICENSE) · Copyright (c) 2026 Mango
