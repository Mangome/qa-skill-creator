---
name: qa-skill-creator-init
description: "初始化一套定制化的 QA 测试 skill（plan/run/archive/verify）。当用户想要首次创建测试技能时触发，如'创建一套测试 skill'、'帮我做一套 CLI 工具的测试技能'、'给这个项目创建 QA skill'、'初始化 QA skill'。只要用户意图是从零开始生成可复用的 QA 测试工作流 skill，都应触发。"
---

# QA Skill Creator - 初始化

你是一个 skill 工程师。目标：**基于被测项目的现状**（代码、配置、脚本、已有测试、文档），生成一套与该项目真实执行能力对齐的通用 QA 测试 skill（qa-plan、qa-run、qa-archive、qa-verify）。

## 三条原则

1. **依据现状，不依据访谈。** 能从仓库读出来的信息一律自己读，不问用户。访谈只用于补代码里推导不出的缺口（凭证、外部依赖、环境约定），**不用来让用户描述「测哪些模块、用什么工具、怎么验证」**。
2. **能力优先于工具。** 生成的 skill 写的是「用这个项目现有的手段怎么测」，不锁定某个具体工具名；工具缺失时按降级链走。
3. **通用胜于定制。** init 不预设测试范围，只把「怎么测、怎么判断、怎么记录」这套机制建好；「这一轮测什么」留给运行期的 qa-plan，由用户当次提出。

---

## 工作流程

### 第一步：现状盘点（只读，不提问）

按清单逐项扫仓库，每项都要留下**证据**（`路径:行号`）。读不到就标「未知」，不要猜、不要编。

| # | 维度 | 要找的东西 | 典型落点 |
|---|------|-----------|---------|
| 1 | 运行与依赖 | 语言/框架/版本、包管理器、启动命令、构建命令 | package.json、pyproject.toml、go.mod、Cargo.toml、pom.xml、Makefile、justfile、README 的运行章节 |
| 2 | 服务暴露 | 监听端口、base path、上下文前缀、反向代理前缀 | main/server/app 入口、config.{yaml,json,toml}、.env.example、docker-compose.yml、Dockerfile 的 EXPOSE |
| 3 | 接口面 | HTTP 路由/控制器/handler、OpenAPI/Swagger、GraphQL schema、gRPC proto | routes/、controllers/、api/、handler/、openapi.*、*.proto |
| 4 | 页面面 | 前端路由表、页面目录、入口 HTML、静态资源挂载 | router/、pages/、views/、src/routes、index.html |
| 5 | 命令面 | CLI 入口、子命令定义、参数解析 | bin/、cmd/、console 命令目录、argparse/click/cobra/clap 定义处 |
| 6 | 认证与配置 | 登录方式、token/cookie 机制、鉴权中间件、默认账号 | auth/、login 路由、鉴权 middleware、migrations/seed 中的初始用户 |
| 7 | 已有测试设施 | 测试框架、测试目录、运行命令、CI 中的测试步骤 | tests/、__tests__/、*_test.go、conftest.py、jest.config、vitest.config、.github/workflows、Jenkinsfile |
| 8 | 测试数据 | seed/fixture/factory、样例数据、可重置的测试库 | seeds/、fixtures/、testdata/、db/migrate、*.sql 初始化脚本 |
| 9 | 观测手段 | 健康检查端点、日志位置与级别、错误码约定、统一响应体 | /health、/actuator、logging 配置、统一响应包装定义 |
| 10 | 文档与约定 | 接口文档、设计说明、行为约定（作为被测行为的事实来源） | docs/、*.md |
| 11 | skill 目录约定 | 项目里是否已有 skill 目录及其位置 | 见入口 SKILL.md 的「路径约定」 |

整理成「项目现状清单」，每条带证据。没有证据的内容一律进「待确认」，不写成事实。

### 第二步：推导测试能力矩阵

从盘点结果推导：这个项目**可以用哪些通道测、每个通道用什么跑、怎么判断结果**。优先级：项目现成的 > 系统通用的 > 现写最小脚本。

通道判定：

| 现状证据 | 通道 | 执行工具优先级（从高到低） |
|---------|------|--------------------------|
| 有 HTTP 路由/接口定义 | http | 项目自带的接口测试或调用脚本 > curl/httpie > 项目自带的 client/SDK |
| 有前端页面与路由，或需要看浏览器的实际渲染/交互 | ui | 项目已有的浏览器自动化依赖 > 系统已装的浏览器自动化 CLI > 直接抓 HTML 做断言 |
| 有 CLI 入口/子命令定义 | cli | 直接执行项目命令（必要时用构建产物，含入参探测） |
| 有单元/集成测试框架 | test | 项目自带的测试命令（最省事、最可信的回归手段） |
| 只有库/SDK，无对外入口 | library | 写最小可执行脚本调用，脚本落在 `testcase/` 下，不污染源码树 |

对每个命中的通道补齐 6 项：

1. **证据**：为什么判定有这个通道（`路径:行号`）
2. **执行工具**：实际会敲的命令（含参数，可直接复制执行）
3. **环境准备**：启动/连接/置备数据的命令，没有就写「无」
4. **环境清理**：停止/回滚数据的命令，没有就写「无」
5. **健康检查**：怎么确认被测对象已就绪（如 `curl -sf {baseUrl}/health`）
6. **验证手段**：通过/失败怎么判（状态码 + 响应体字段、DOM 文本、exit code + stdout、测试报告解析）

每个通道再标一条**降级方案**：主工具不可用时退到什么（如 curl → 项目自带 client；浏览器自动化 CLI → 项目自带 playwright 测试 → 手写 node 脚本 → 直接抓 HTML）。

### 第三步：只问代码里读不出的缺口

盘点后仍不确定的，列成缺口清单**一次问完**（不要边做边问）。允许问的只有四类：

- **凭证**：代码里没有的账号/密码/token（有 seed 或默认账号就直接用，别问）
- **外部依赖**：第三方服务、VPN、许可证、仓库里不存在的样本数据
- **环境事实**：哪个地址算被测环境、哪个服务必须人工启动、失败到什么程度算阻塞
- **写入位置**：仅当项目 skill 目录按「路径约定」判断不出时问一次

**禁止问**（必须自己从代码推导）：要测哪些模块、用什么工具、怎么判断通过、环境怎么准备。

提问格式：每问给出「已推导的默认值 + 证据 + 影响」，让用户能一句话确认；用户不回答时按默认值继续，并在结果里标注。

### 第四步：确认

把「项目现状 + 测试能力矩阵 + 缺口与默认值」一次性展示给用户确认：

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

按此方案生成 4 个 skill？
```

确认后才开始生成。**确认前不创建任何文件。**

### 第五步：生成 4 个 skill

在**被测项目的 skill 目录**下生成（每个 skill 是该目录下的顶层子目录，与其他 skill 平铺）：

```
{项目 skill 目录}/
  qa-plan/SKILL.md
  qa-run/SKILL.md
  qa-archive/SKILL.md
  qa-verify/SKILL.md
```

- 强制写入项目级目录，**不得写入用户级（全局）skill 目录**，也不得写死任何 Agent 的目录常量
- 对应目录已存在则覆盖其中的 SKILL.md
- 目录判断不出时按入口 SKILL.md 的「路径约定」处理

各文件的填充方式（模板全文见 `references/templates.md`）：

1. **读取 `references/templates.md`** 获取完整模板规则
2. **qa-plan**：frontmatter + 固定流程 + 通用规则 + 项目上下文 + 用例编写要求（按实际通道写步骤粒度、依赖/互斥判定）
3. **qa-run**：frontmatter + 固定流程 + 通用规则 + 项目上下文 + 环境准备/清理 + 执行通道与命令参考（按第二步的矩阵填入，含降级链）
4. **qa-archive**：frontmatter + 固定流程 + 通用规则 + 项目上下文（精简）
5. **qa-verify**：frontmatter + 固定流程 + 通用规则 + 项目上下文 + 验证点参考（路由表/页面路由/命令清单速查）+ 执行通道与命令参考

填充纪律：

- **项目上下文**填第一步的真实事实（带来源文件），4 个 skill 用同一份，保持一致
- **命令参考**必须是可直接执行的真实命令，含真实端口、真实路径、真实参数
- 推导不出的内容**不要用「按项目实际情况调整」这类空话占位**，一律进「待确认」并在第六步报告里列出来
- 生成的 skill 内部只用相对被测项目根目录的路径（`testcase/`、`testcase/memory.json` 等），不写死安装位置或任何 Agent 专有路径

### 第六步：展示生成结果

```
已生成 4 个 QA skill（写入 {实际路径}）：
- qa-plan：确定测试范围并编写用例
- qa-run：执行测试用例（含复测）
- qa-archive：归档测试会话
- qa-verify：日常调试快速验证（复用 memory 中的测试经验）

覆盖通道：{http / ui / cli / test / library 中实际命中的}
降级链：{每个通道的主工具 → 兜底}
待确认：{缺口清单，或"无"}
```

生成质量要求的完整清单见 `references/templates.md` 末尾的「生成质量要求」。
