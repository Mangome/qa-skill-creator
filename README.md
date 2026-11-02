# qa-skill-creator

> 一个可复用的 QA 测试 skill 生成器。读一遍你的项目现状，自动生成一套定制化的 QA 测试工作流（qa-plan / qa-run / qa-archive / qa-verify），适配任意支持 skill 体系的 AI Agent。覆盖 HTTP / UI / CLI / 项目自带测试等多条执行通道，用例按依赖关系 DAG 并行调度。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

`qa-skill-creator` 是一个 **skill 生成器**（meta-skill）：它本身不测你的项目，而是**从代码、配置、脚本、已有测试和文档里推导出这个项目该怎么测**，再为你生成四个配套 skill——`qa-plan`（写用例）、`qa-run`（跑用例）、`qa-archive`（归档会话）、`qa-verify`（日常调试快速验证）。

它不预设测试范围：**不会问你「要测哪些模块」**，而是把「怎么测、怎么判断、怎么记录」这套机制建好，「这一轮测什么」留给运行期的 qa-plan 由你当次提出。

它也不与任何具体 Agent 绑定：只用读文件与执行 shell 两类通用能力，不写死任何 Agent 的 skill 目录、frontmatter 私有字段或子任务机制。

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

- **现状驱动，不靠访谈**：扫描构建文件、服务入口、路由定义、认证逻辑、已有测试、seed 脚本，产出带证据（`路径:行号`）的「项目现状 + 测试能力矩阵」。只有代码里读不到的东西（凭证、外部依赖）才会问你。
- **能力优先于工具**：生成的 skill 写的是「用这个项目现有的手段怎么测」，不锁死某个工具。每条通道都带首选工具和降级链，运行时先探测再选路。
- **自动生成定制化 QA 工作流**：针对项目特征生成四个 skill，用例编写要求、命令参考、验证入口速查全部按真实接口/命令/页面填入。
- **DAG 并行调度**：用例通过「依赖」与「互斥」标注构建依赖图，拓扑排序后分层并行——有依赖的串行，无依赖的并行，默认并发上限 5。
- **跨 Agent 通用**：生成的 skill 只依赖被测项目自身的 `testcase/` 目录，不含任何 Agent 专有路径或机制；不支持并行子任务的环境自动退化为串行。
- **多条执行通道**：HTTP 接口、浏览器 UI、CLI 命令、项目自带测试框架、库/自定义脚本。
- **跨会话记忆**：`memory.json` 持久化服务地址、测试账号、工具覆盖项等跨会话不变的配置。
- **会话状态机**：`planning → confirmed → testing → done`，支持多个并行活跃会话，归档后留存完整记录。

---

## 工作原理

```
                       ┌──────────────────────┐
   一次安装（用户级） → │  qa-skill-creator     │  生成器（本仓库）
                       │  （meta-skill）       │
                       └──────────┬───────────┘
                                  │ ① 盘点现状：构建/入口/路由/认证/测试/数据
                                  │ ② 推导测试能力矩阵（通道 + 工具 + 降级链）
                                  │ ③ 只问代码里读不出的缺口
                                  ▼
                  ┌───────────────────────────────────┐
                  │  被测项目 skill 目录（项目级）      │
                  │  ├── qa-plan/SKILL.md   写用例     │
                  │  ├── qa-run/SKILL.md    跑用例     │
                  │  ├── qa-archive/SKILL.md 归档会话  │
                  │  └── qa-verify/SKILL.md 日常调试   │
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

1. **`qa-skill-creator`（生成器）装在用户级/全局 skill 目录** —— 跨项目反复用的元工具，装一次到处用。
2. **它生成的 `qa-plan` / `qa-run` / `qa-archive` / `qa-verify` 装在被测项目的 skill 目录** —— 这四个 skill 强绑定被测项目（用例要求、接口路径、账号均为项目特定），离开该项目即无意义。

**「项目 skill 目录」怎么定？** 生成器按现状判断，不预设框架名：

1. 项目里已经有 skill 目录在用（其他 skill 放在那里）→ 沿用；
2. 当前 Agent 有约定的项目级 skill 目录 → 用它；
3. 都判断不出 → 问你一次，二选一：按 Agent 约定新建，或用普通文档目录（如 `<project>/skills/`）由 Agent 读文件加载。

---

## 安装

### git clone 到 Agent 的用户级 skill 目录

如果你想手动控制安装位置，clone 到你所使用 Agent 的用户级 skill 目录即可（各 Agent 目录约定不同，用你环境里实际的那个）：

```bash
git clone https://github.com/Mangome/qa-skill-creator.git <your-agent-skill-dir>/qa-skill-creator
```

> 仓库根目录就是 skill 本身（`SKILL.md` 在根目录），因此 clone 到 `<skill 目录>/qa-skill-creator/` 即天然对齐。

安装后，在被测项目中触发它：

> 给这个项目创建一套 QA skill

或用你 Agent 提供的显式调用方式（如斜杠命令）触发。如果你的 Agent 支持「禁止模型主动调用某 skill」的 frontmatter 字段，自行加上即可——本 skill 不依赖任何此类字段。

---

## 快速上手

下面以一个**虚构的小型 HTTP 接口项目**为例，展示完整循环。假设被测项目有一组用户管理接口：

- `POST /api/users` 创建用户
- `GET /api/users/:id` 查询用户
- `DELETE /api/users/:id` 删除用户

### 第 1 步：创建 QA skill（一次性）

> 给这个项目创建一套 QA skill

生成器会先读代码，然后给你一份带证据的推导结果，**而不是反过来问你**：

```
项目现状（节选，带证据）：
- 技术栈：Node 20 + Fastify，启动 npm run dev（3000）        [package.json:12]
- 接口：POST /api/users、GET /api/users/:id、DELETE /api/users/:id  [src/routes/user.ts:8-31]
- 认证：Bearer token，来自 POST /api/login                 [src/auth/jwt.ts:15]
- 已有测试：vitest，tests/ 下 12 个用例，npm test           [package.json:18]
- 测试数据：seed 脚本自动建 admin/123456                    [scripts/seed.js:22]

测试能力矩阵：
- http 通道 → curl（已探测可用）｜验证：状态码 + JSON 字段
- test 通道 → npm test（复用现有用例做回归）
- ui 通道 → 无前端页面，不适用
- 待确认：无
```

你确认后，四个 skill 写进被测项目的 skill 目录。

### 第 2 步：qa-plan —— 写用例

> 帮我测试一下用户管理接口

`qa-plan` 读取 memory 与项目上下文、阅读相关代码、检查测试依赖、创建会话，生成 `testcases.md`。用例显式标注依赖与互斥，这是后续 DAG 调度的依据：

```markdown
# 测试用例 - 用户管理接口

## 用例概览

| 编号 | 用例 | 通道 | 依赖 | 互斥 |
|------|------|------|------|------|
| TC-001 | 创建用户 | http | - | - |
| TC-002 | 查询用户 | http | TC-001 | - |
| TC-003 | 删除用户 | http | TC-001 | - |

---
## TC-001 创建用户
- **测试通道：** http
- **前置条件：** 服务已启动，memory.json 中有 apiBaseUrl 与 credentials
- **依赖用例：** -
- **互斥用例：** -
- **步骤：**
  1. POST /api/users，body: {"username":"testuser","email":"t@e.com"}
- **预期结果：** 返回 201，响应体包含新建用户的 id

## TC-002 查询用户
- **测试通道：** http
- **依赖用例：** TC-001
- **互斥用例：** -
- **步骤：**
  1. GET /api/users/{TC-001 返回的 id}
- **预期结果：** 返回 200，username 为 testuser
```

确认用例后，会话状态从 `planning` 进入 `confirmed`。

### 第 3 步：qa-run —— 跑用例

> 执行测试

`qa-run` 先探测各通道工具可用性（缺失则降级），再按依赖关系构建 DAG 分层执行：

```
第 0 层（并行执行）：
  TC-001（创建用户，无依赖）
第 1 层（等待第 0 层完成后）：
  TC-002（查询，依赖 TC-001）、TC-003（删除，依赖 TC-001）  ← 操作不同资源，可并行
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
    "TC-003": { "status": "失败", "actualResult": "返回 500", "errorDescription": "删除接口返回 500，记录未删除" }
  }
}
```

> 失败记录只描述现象，不推测原因或涉及的代码文件。全通过才进 `done`，有失败保持 `testing` 以便复测。

### 第 4 步：qa-archive —— 归档会话

> 归档测试

`qa-archive` 统计各状态数量、生成摘要，把会话目录从 `sessions/active/` 移到 `sessions/archive/`，留存完整记录。

---

## 产出物结构

生成的四个 skill 会在被测项目下维护一个 `testcase/` 目录，结构如下：

```
testcase/
  memory.json              # 跨会话持久化的配置（地址、账号、工具覆盖项、tips 等），不存在视为空对象
  debug-notes.md           # qa-verify 可选留档（仅用户要求时写入）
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

- `testcases.md` 只记录用例定义（步骤、预期结果、依赖、互斥、通道），不记录执行状态。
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
  "custom": { "maxParallel": 5, "httpClient": "curl" }
}
```

`memory.json` 只记录跨会话不变的信息，合并写入，不删除已有字段。`custom.maxParallel` 控制并发上限（默认 5）；`custom.httpClient`、`custom.browserAutomation`、`custom.testCommand` 这类工具覆盖项可以覆盖生成时探测到的默认工具，环境变了不用改 SKILL.md。

> 完整的模板规则（固定骨架、项目上下文规范、能力探测与降级、各通道命令参考、生成质量要求）见 [`references/templates.md`](./references/templates.md)。

---

## 更新已有 skill

当模板规则升级后，用 **update** 子命令把最新规则同步到已生成的 skill。update 分三类处理：

- **规则内容** → 同步更新，并清除旧版残留的 Agent 专有写法（写死的 skill 目录、Agent 私有 frontmatter 字段、子任务工具名、轮次概念、假设工具已装的命令）
- **项目上下文（可核实事实）** → 重新核对代码现状：未变则保留，已变则更新并列为「已核实变更」供你确认
- **场景定制内容** → 原样保留（用例编写要求、环境准备/清理、通道命令参考、验证点参考）

差异会逐项列给你确认：

> 更新一下 QA skill

详见 [`update/SKILL.md`](./update/SKILL.md)。

---

## 前置条件与限制

- **被测项目需可读、可执行。** 生成器靠读代码与跑命令推导方案；纯二进制、无源码、无法启动的项目只能生成骨架+「待确认」，价值有限。
- **Agent 需能执行 shell 命令。** 所有通道靠命令驱动。若环境完全不能执行命令，生成的 skill 只剩流程部分。
- **并行执行是可选加速，不是硬依赖。** 环境支持并行子任务（子 agent / 后台进程 / 并行任务）时并行槽内用例会同时跑；不支持时自动串行并在汇总里注明「已降级为串行」，结果不受影响。
- **浏览器 UI 通道需要环境里有浏览器自动化能力。** 优先复用项目自身依赖（playwright / puppeteer / cypress 等）；也可用外部 CLI，例如 [`playwright-cli`](https://github.com/microsoft/playwright-cli)（`npm install -g @playwright/cli@latest`，比 MCP 省 token）。都没有时会降级为直接抓 HTML 断言，并注明渲染态未验证。
- **HTTP 通道默认用 `curl`**（几乎所有 Linux/macOS 与 Windows 10+ 自带）；缺失时降级为项目自带 client 或最小脚本。
- **被测服务、测试数据、测试账号需自备。** 本 skill 不提供被测项目本身；能从代码里找到的 seed/默认账号会直接使用，找不到的会作为「待确认」问你一次。

---

## 贡献

欢迎提 Issue 和 PR。仓库结构：

```
qa-skill-creator/
  SKILL.md                 # 入口：调度器 + 环境无关约定 + 项目 skill 目录解析
  init/SKILL.md            # 初始化子命令：现状盘点 → 能力矩阵 → 生成 4 个 skill
  update/SKILL.md          # 更新子命令：同步最新模板规则，清除 Agent 专有残留
  references/templates.md  # 模板规则（init 与 update 共用）
```

修改模板规则请编辑 `references/templates.md`；修改生成/更新流程请编辑对应的 `init/SKILL.md` 或 `update/SKILL.md`。提交前请确保：

- 不引入任何 Agent 专有的目录常量、frontmatter 私有字段、子任务工具名或轮次概念
- 不把测试绑死在某个具体工具上，新增能力要带探测与降级
- 与原中文语境和纯文本状态约定保持一致

如果这个项目对你有帮助，欢迎在 [GitHub](https://github.com/Mangome/qa-skill-creator) 给个 ⭐ Star。

---

## 许可证

[MIT](./LICENSE) · Copyright (c) 2026 Mango
