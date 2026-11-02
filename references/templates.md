# QA Skill 生成模板

本文件是 qa-skill-creator 的模板规则，供 init 和 update 子命令共用。包含 4 个 QA skill（qa-plan、qa-run、qa-archive、qa-verify）的固定骨架、可变区域定义、执行通道与命令参考，以及生成质量要求。

模板遵循三条约束：

- **Agent 无关**：不出现任何 Agent 专有的目录常量、frontmatter 私有字段、子任务工具名或轮次概念。需要并行/子任务时按「当前环境有就用、没有就串行」表述。
- **实现无关**：不把测试绑在某个工具上。每个通道都带候选工具链和降级方案，以被测项目现状为第一优先。
- **现状驱动**：所有具体命令、地址、路径、账号都要来自 init 的代码盘点和探测结果，不写臆测值。

---

## 固定骨架（所有场景通用）

### 目录结构

```
testcase/
  memory.json
  debug-notes.md        # qa-verify 可选留档（仅用户要求时写入）
  sessions/
    active/
      {yyyymmdd}-{slug}/
        session.json
        testcases.md
    archive/
      {yyyymmdd}-{slug}/
        session.json
        testcases.md
```

> active/ 和 archive/ 使用相同的 `{yyyymmdd}-{slug}/` 子目录结构，active/ 下可以有多个并行的活跃会话。debug-notes.md 由 qa-verify 使用，plan/run/archive 不涉及。

### memory.json 格式（全局记忆）

跨会话持久化的配置信息，避免用户每次重复提供。文件不存在时视为空对象。

```json
{
  "baseUrl": "http://localhost:3000",
  "apiBaseUrl": "http://localhost:8080/api",
  "credentials": {
    "username": "admin",
    "password": "123456"
  },
  "custom": {
    "defaultTimeout": 5000,
    "maxParallel": 5
  },
  "tips": [
    { "tag": "凭证", "tip": "删除被引用的资源返回 409，需先解绑" }
  ]
}
```

字段说明：

- 所有字段均为可选，按需写入
- `baseUrl`：前端地址或主要测试目标地址
- `apiBaseUrl`：后端 API 基础地址
- `credentials`：常用的测试账号信息
- `custom`：场景相关的其他固定配置（由具体 skill 场景决定 key），其中：
  - `maxParallel`：并行执行的最大并发数，默认 5
  - 工具覆盖项：允许写 `httpClient`、`browserAutomation`、`testCommand` 等 key，覆盖生成时探测到的默认工具，避免环境变化后要改 SKILL.md
- `tips`：qa-verify 使用的经验条目数组，`tag` 为功能关键词（用于匹配），`tip` 为一句经验描述（如坑、有效手法）。**仅 qa-verify 写入**（执行后草拟、用户确认后才追加），plan/run/archive 不读取也不写入

写入规则：

- **只记录跨会话不变的信息**（如服务地址、固定账号），不记录会话特有的临时数据
- 新值覆盖旧值，不删除已有的其他字段（合并写入）
- 用户明确要求清除时才删除对应字段
- tips 条目只能在用户确认后追加，不得自动写入

### session.json 格式

```json
{
  "id": "{yyyymmdd}-{slug}",
  "scope": "用户提供的测试范围描述",
  "status": "planning | confirmed | testing | done",
  "createdAt": "ISO 8601 时间",
  "baseUrl": "用户提供的基础URL或目标地址（优先从 memory.json 读取）",
  "testcases": {
    "TC-001": { "status": "待执行" },
    "TC-002": { "status": "通过", "actualResult": "实际结果描述" },
    "TC-003": { "status": "失败", "actualResult": "实际结果描述", "errorDescription": "错误描述" },
    "TC-004": { "status": "待复测", "actualResult": "实际结果描述", "errorDescription": "错误描述" }
  }
}
```

字段说明：

- `testcases`：用例执行状态字典，key 为用例编号，value 包含以下字段：
  - `status`：用例状态，值为 `待执行 | 通过 | 失败 | 待复测`
  - `actualResult`：实际结果（通过/失败/待复测时填写，待执行时不存在）
  - `errorDescription`：错误描述（失败/待复测时填写，通过/待执行时不存在）
- 创建会话时，所有用例初始化为 `{ "status": "待执行" }`
- 执行过程中只更新 `testcases` 中的状态和结果，不修改 testcases.md

> **日期格式约定**：`yyyymmdd` 为 8 位纯数字日期，如 `20260514`，不使用分隔符。会话 ID 和归档目录中的日期均采用此格式。

### 会话状态流转

```
planning → confirmed → testing → done
                         ↑        |
                         |________|  (仍有失败时，再次 run 回到 testing)
```

### 用例状态

纯文本，不使用 emoji：待执行、通过、失败、待复测

### testcases.md 格式

> testcases.md 只记录用例定义（步骤、预期结果等），不记录执行状态。用例状态由 session.json 的 `testcases` 字段管理。

```markdown
# 测试用例 - {范围名称}

## 用例概览

| 编号 | 用例 | 通道 | 依赖 | 互斥 |
|------|------|------|------|------|
| TC-001 | 用例标题 | {{通道标签}} | - | - |

---

## TC-001 用例标题
- **测试通道：** {{通道标签}}
- **前置条件：** xxx
- **依赖用例：** -（无依赖填"-"，有依赖填用例编号如"TC-002"，多个依赖用逗号分隔）
- **互斥用例：** -（无互斥填"-"，有互斥填用例编号如"TC-003"，多个用逗号分隔）
- **步骤：**
  1. 具体步骤
- **预期结果：** xxx
```

**通道标签**取值为 init 推导出的执行通道：`http`、`ui`、`cli`、`test`、`library`（项目自定义的可另起短名，只要在文件开头说明）。标签表达「用什么手段测」，不是某个工具名——工具选择在 qa-run 执行时按可用性决定。

**依赖 vs 互斥的区别**：

- **依赖**：需要另一个用例的执行结果作为输入（如 TC-002 创建了记录，TC-005 要用这个记录 ID）→ TC-005 必须等 TC-002 完成后才能执行
- **互斥**：不能同时执行，但不需要输出传递（如两个用例操作同一浏览器的同一页面、修改同一条数据库记录的不同字段）→ 必须串行，但执行顺序不限

如果场景只有一种通道，概览表格中的"通道"列和用例详情中的"测试通道"字段仍然保留，填入固定值即可。

---

## 项目上下文（生成时填入，4 个 skill 共享）

每个生成的 skill 在正文开头包含一个「项目上下文」小节，内容全部来自 init 的现状盘点，**只写可核实的事实**：

```markdown
## 项目上下文（生成于 {日期}，来自代码现状，勿臆测）

- 技术栈：{runtime + 版本} + {framework}，包管理器 {pm}
- 启动：{启动命令}（{端口/地址}）
- 地址：baseUrl `{...}`（来源 {配置文件}）、apiBaseUrl `{...}`
- 认证：{机制}（如 Bearer token，POST /api/login 获取首次 token）
- 执行通道：{http / ui / cli / test ...}，各通道首选工具 {tool}
- 已有测试：{runner}，命令 `{cmd}`，目录 `{path}`
- 测试数据：{seed/fixture 位置与命令}，或「无」
- 观测：{健康检查端点 / 日志路径 / 断言方式}
- Testcase 根目录：`testcase/`（相对被测项目根）
```

- 不确定的事实标 `待确认`，并同步写进生成报告的「待确认」清单，**不要填猜测值**
- 项目上下文是**可核实事实**，qa-run/qa-verify 执行时若发现与现状不符，应向用户指出而不是自行改写

qa-archive 只需精简版：Testcase 根目录 + 会话命名约定 + 归档目标路径。

---

## 执行能力与降级（写入 qa-run、qa-verify）

生成的 skill 不假设任何工具存在，执行前先探测，再按降级链选择：

```markdown
### 能力探测与降级

执行前按通道逐项探测（`command -v`、项目依赖、lockfile、`--version`），结果记录在执行计划里。

| 通道 | 首选 | 降级 1 | 降级 2 |
|------|------|--------|--------|
| {{通道}} | {{项目现成工具}} | {{系统通用 CLI}} | {{现写最小脚本 / 只报阻塞}} |

- 首选不可用 → 自动降级，并在汇总里注明「通道 X 已降级为 Y」
- 全部不可用 → **报一句阻塞原因就停**，不要臆造替代手段，也不要吞掉该用例（标为「失败」并在 errorDescription 写「环境阻塞：{缺失项}」）
- `memory.json` 的 `custom` 中若有工具覆盖项（如 `httpClient`），以覆盖项为准
```

**并行执行的表述（不得依赖 Agent 专有机制）**：

```markdown
同槽用例并行执行：在同一批动作中同时启动该槽内所有用例的执行单元（子 agent、后台进程、并行任务，视当前环境提供的能力而定）。
当前环境不支持并行时，按用例编号顺序串行执行，并在汇总里注明「已降级为串行」。
```

---

## 通用规则（写入每个 skill）

- 所有面向用户的输出使用中文
- 用例状态使用纯文本，不使用 emoji
- 失败记录只描述现象，不推测原因或涉及的代码文件
- 用例状态由 session.json 的 `testcases` 字段统一管理，testcases.md 只记录用例定义，不记录执行状态
- 串行槽内的用例：每条执行后立即更新 session.json 中对应用例的 status、actualResult、errorDescription
- 并行槽内的用例：组内全部完成后统一更新 session.json，防止并发写入冲突
- 执行命令时，优先使用 memory.json 中的配置值（如地址、账号），而非硬编码或重复询问用户
- 所有路径相对被测项目根目录（`testcase/` 等），不写死 skill 安装位置或任何 Agent 专有路径
- 不假设工具已安装：执行前探测，缺失按「能力探测与降级」处理
- 并行执行的表述使用「按当前环境可用的方式并行；不支持则串行并注明」

---

## qa-plan 模板

### Frontmatter

```yaml
---
name: qa-plan
description: "确定测试范围并编写测试用例，创建QA测试会话。当用户要求编写测试用例、制定测试计划、开始测试、需要测试某个功能时触发此 skill。包括但不限于：'帮我测试一下XX功能'、'写一下这个模块的用例'、'开始测试'、'制定测试计划'。即使用户没有明确说'测试计划'，只要意图是要开始一轮功能测试，都应触发。"
---
```

### 固定流程

1. 扫描 `testcase/sessions/active/` 下的已有会话，列出所有活跃会话供用户参考（支持多个并行活跃会话，不再强制先归档）
2. **读取 `testcase/memory.json`**，如果存在则加载已有配置（如 baseUrl、apiBaseUrl、credentials、custom 工具覆盖项）
3. 收集测试范围 —— **已在 memory 或项目上下文中的信息直接使用，不再询问用户**；只询问确实缺失且无法从代码判断的信息（如本轮想覆盖的业务优先级）
4. **阅读项目中与测试范围相关的代码**，理解被测功能的实际行为（路由、参数、副作用、错误码），把预期结果建立在代码事实上
5. **检查测试依赖是否齐备** —— 根据对被测功能的理解，识别执行所必需的依赖项（测试样本数据、测试账号、特定环境配置、外部服务可用性），并对照项目上下文核实。存在明确缺失时向用户说明缺失项并询问如何补全；没有缺失直接进入下一步
6. 生成会话 ID（格式 `{yyyymmdd}-{slug}`），创建目录 `testcase/sessions/active/{会话ID}/`
7. 创建 session.json（status: planning），`testcases` 字段在编写用例后填入
8. 编写 testcases.md（只包含用例定义，不包含状态）
9. 将所有用例的初始状态写入 session.json 的 `testcases` 字段（均为 `{ "status": "待执行" }`）
10. 展示用例，等待用户确认（**确认前不做任何其他操作**）
11. 确认后更新 session.json 的 status 为 confirmed
12. **将本次会话中用户提供的、可跨会话复用的配置写入 memory.json**（合并写入，不覆盖已有的其他字段）—— 写入前告知用户将保存哪些信息

### 可变区域 — 用例编写要求

按 init 推导出的实际通道生成，形如：

```markdown
#### 用例编写要求

{{按实际通道写步骤粒度规范，规则是「步骤必须精确到能直接执行」}}

**通道选择**：{每种功能分别走哪个通道，如「管理接口走 http，页面渲染走 ui，导出脚本走 cli」}

**依赖与互斥标注**：每条用例必须标注"依赖用例"和"互斥用例"，作为执行调度的依据：
- **依赖用例**（需要输出传递）：
  - 无依赖填 `-`
  - 有依赖填用例编号，如 `TC-002`；多个依赖用逗号分隔，如 `TC-002, TC-003`
  - 判断标准：需要另一个用例的执行结果作为输入（如依赖 TC-002 创建的记录 ID）→ 必须标注依赖
- **互斥用例**（不能并行但无需输出传递）：
  - 无互斥填 `-`
  - 有互斥填用例编号，如 `TC-003`；多个用逗号分隔
  - 判断标准：
    - 共享同一有状态的执行环境（如同一浏览器页面、同一 shell 会话、同一临时数据库）→ 标注互斥
    - 操作同一资源的写操作且可能互相覆盖（如多个用例都修改同一条记录的同一字段）→ 标注互斥
- **不需要标注的情况**（可以并行）：
  - 纯读操作、操作不同资源、操作不同模块
  - 操作同一资源的不同部分（如 TC-001 创建用户 A、TC-002 创建用户 B，虽然都操作用户表但互不影响）
- 概览表格需包含"依赖"和"互斥"两列
```

各通道的步骤粒度示例（按项目实际情况替换成真实命令/路径，下面只是形态说明）：

- **http**：写清方法、完整路径、请求头、请求体、需要的 token 来源
  - 不能写"调用登录接口"，要写"`POST {apiBaseUrl}/login`，body `{"username":"admin","password":"123456"}`，取响应 `data.token`"
  - 两个用例分别创建不同用户 → 无依赖、无互斥，可并行
  - 一个用例创建用户，另一个用例修改该用户 → 修改者依赖创建者
- **cli**：写清完整命令、参数、输入文件、期望的 exit code
  - 不能写"运行工具"，要写"`{bin} --input testcase/data/a.csv --format json`，期望 exit 0"
  - 两个用例分别处理不同输入文件 → 可并行；同一个输出文件 → 互斥
- **ui**：写清页面路径、元素定位方式（可读的标签/占位符/文本，而非绝对 CSS 链）、操作与断言点
  - 不能写"填写表单"，要写"在用户名输入框输入 admin，点击提交，断言出现文本「保存成功」"
  - 同一浏览器页面上的多个操作用例 → 互斥（共享浏览器状态），必须串行
  - 不同标签页/不同会话且不共享登录态 → 可并行
- **test**：写清要跑的测试文件/用例名与期望结果
  - "运行 `{cmd} -k user_create`，期望全部 pass"
- **library**：写清最小调用脚本的路径、入参、断言
  - "执行 `testcase/scripts/call_x.py --id 42`，期望 stdout 输出 `ok`"

**预期结果必须可判定**：能写成具体值就不写"正常"；无法精确时写明判定条件（如"HTTP 200 且响应体 `code=0`"）。

---

## qa-run 模板

### Frontmatter

```yaml
---
name: qa-run
description: "执行测试用例，支持首次执行和复测。根据用例的测试通道自动选择可用的执行工具，记录通过/失败结果。当用户要求执行测试、跑测试、运行用例、复测、重新测试失败用例时触发。包括但不限于：'执行测试'、'跑一下用例'、'开始跑测试'、'复测一下'、'重新测试失败的'、'retest'。只要用户意图是执行或复测测试用例，都应触发此 skill。"
---
```

### 固定流程

1. **定位目标会话**：
   - 扫描 `testcase/sessions/active/` 下的所有会话目录
   - 只有一个活跃会话 → 直接使用
   - 多个活跃会话 → 列出所有会话（ID、scope、status），让用户确认要执行哪个
   - 没有活跃会话 → 提示用户先通过 qa-plan 创建会话
2. 读取目标会话的 session.json，检查 status 为 confirmed 或 testing
3. **读取 `testcase/memory.json`**，加载全局配置（baseUrl、credentials、custom 工具覆盖项等），用于命令中的变量替换
4. 更新目标会话的 session.json 的 status 为 testing
5. 从 session.json 的 `testcases` 字段筛选用例：
   - 跳过状态为"通过"的用例
   - 执行所有"待执行"、"失败"、"待复测"的用例
   - 如果所有用例均为"通过"，告知用户无需执行
6. **能力探测与降级**（见「执行能力与降级」）：逐通道探测工具可用性，确定本轮实际使用的工具，缺失项按降级链处理，全部不可用的通道标记为环境阻塞
7. {{环境准备步骤}}
8. 依赖分析与调度规划：
   - 根据 testcases.md 中每条用例的"依赖用例"和"互斥用例"字段，构建依赖图（DAG）与互斥关系
   - 调度算法（拓扑排序 + 层级并行）：
     1. 构建依赖图：以用例为节点，"依赖"关系为有向边，"互斥"关系为无向边
     2. 拓扑排序确定层级：无依赖的用例归入第 0 层，仅依赖第 0 层的归入第 1 层，以此类推
     3. 同一层级内，将有互斥关系的用例拆分到不同串行槽（同一串行槽内按序执行，不同串行槽之间可并行）
     4. 无互斥关系的同层用例归入同一个并行槽
   - 并行上限：读取 `testcase/memory.json` 中的 `custom.maxParallel`，默认 5。同层并行用例数超过上限时，按用例编号顺序分批
   - 输出调度计划供执行参考，示例：
     ```
     第 0 层（并行执行）：
       并行槽 A：TC-001, TC-003, TC-005
       串行槽 B（TC-001 与 TC-002 互斥）：TC-002 → TC-004
     第 1 层（等待第 0 层完成后）：
       并行槽 C：TC-006（依赖 TC-001）, TC-007（依赖 TC-003）
     第 2 层（等待第 1 层完成后）：
       并行槽 D：TC-008（依赖 TC-006, TC-007）
     ```
9. 按调度计划逐层执行用例：
   - **每一层的执行规则**：
     - 同一并行槽内的用例，在同一批动作中同时启动该槽内所有用例的执行单元（子 agent / 后台进程 / 并行任务，视当前环境而定），不得逐个启动；当前环境不支持并行时按编号串行并注明
     - 同一串行槽内的用例，按编号顺序逐个执行，前一个完成后再启动下一个
     - 不同并行槽/串行槽之间可以并行
   - **层间衔接**：当前层的所有用例全部完成后，再开始下一层
   - **状态更新**：
     - 并行槽内全部用例完成后，统一更新目标会话的 session.json 中对应用例的 status、actualResult、errorDescription
     - 串行槽内每条用例执行后立即更新目标会话的 session.json 中对应用例的 status、actualResult、errorDescription
10. {{环境清理步骤}}
11. 输出汇总（从 session.json 的 `testcases` 字段统计各状态数量），并注明本轮使用的工具与降级情况
12. 更新目标会话的 session.json 的 status（全通过 → done，有失败 → 保持 testing）

### 可变区域

按 init 的测试能力矩阵填入：

**环境准备**：真实启动/连接/置备命令，如 `npm run dev &` 或「无需额外准备」

**执行通道与命令参考**：本轮实际使用的工具 + 命令清单（带注释）+ 验证方法

**环境清理**：真实停止/回滚命令，或「无需清理」

### 执行通道与命令参考

以下是各通道的参考形态。写入生成的 skill 时，**首选工具和参数要换成项目现状探测到的真实值**，下面只是可选项池。

#### http 通道

```bash
# 探测（先确认工具可用）
command -v curl

# GET：-w 追加状态码，便于判定
curl -s -w "\n%{http_code}" {apiBaseUrl}/users

# POST：带 JSON 体
curl -s -w "\n%{http_code}" -X POST {apiBaseUrl}/login \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "123456"}'

# PUT：带认证头
curl -s -w "\n%{http_code}" -X PUT {apiBaseUrl}/users/1 \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer {token}" \
  -d '{"name": "new-name"}'

# DELETE
curl -s -w "\n%{http_code}" -X DELETE {apiBaseUrl}/users/1 \
  -H "Authorization: Bearer {token}"

# 只看响应头（排查重定向、内容协商）
curl -s -D - -o /dev/null {apiBaseUrl}/users
```

认证流程（两步，token 从上一步响应里取真实值）：

```bash
# 1. 登录，取 token
curl -s -w "\n%{http_code}" -X POST {apiBaseUrl}/login \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "123456"}'

# 2. 用真实 token 值替换 {token}
curl -s -w "\n%{http_code}" {apiBaseUrl}/protected -H "Authorization: Bearer {token}"
```

验证方法：状态码（`-w` 输出末行）+ 响应体字段值，两者都要对照预期结果。

#### ui 通道

首选项目自带的浏览器自动化（lockfile 中有 playwright / puppeteer / cypress 等时优先用它）。

若使用外部浏览器自动化 CLI（示例工具为 `playwright-cli`，**写入时按实际可用工具替换命令名**）：

```bash
# 探测
command -v playwright-cli

# 导航
playwright-cli goto {baseUrl}

# 获取页面元素（输出元素树，元素以 e1, e2, e3 编号）
playwright-cli snapshot

# 表单操作
playwright-cli fill e1 "输入内容"
playwright-cli type "文本"
playwright-cli select e9 "option-value"
playwright-cli check e12
playwright-cli uncheck e12

# 点击与交互
playwright-cli click e3
playwright-cli dblclick e7
playwright-cli hover e4

# 键盘操作
playwright-cli press Enter

# 对话框
playwright-cli dialog-accept
playwright-cli dialog-dismiss

# 标签页
playwright-cli tab-list
playwright-cli tab-new {url}
playwright-cli tab-select 0
playwright-cli tab-close 2

# 复杂等待/脚本模式
playwright-cli run-code "async page => { await page.waitForLoadState('networkidle'); }"
```

验证方法：

```bash
playwright-cli snapshot                          # 页面当前状态
playwright-cli eval "document.title"             # 页面标题
playwright-cli eval "el => el.textContent" e5    # 元素文本
```

对照用例的"预期结果"判断。若通道降级为「直接抓 HTML」，用 `curl -s {baseUrl}{path}` 取源码后断言关键片段，并在汇总中注明渲染态未验证。

并行限制：同一浏览器会话的页面状态是共享的。

- **同一页面上的用例必须串行**，用例编写时标互斥
- 不同标签页且不共享登录态时可并行
- 未标互斥但实际命中同一页面时，执行时降级为串行并注明

#### cli 通道

```bash
# 探测入口
command -v {bin}          # 或 {bin} --help

# 执行命令
{bin} --input testcase/data/a.csv --format json

# 管道输入
echo "input" | {bin} process

# 带环境变量
ENV_VAR=value {bin} run

# 立即取退出码
{bin} run; echo "exit=$?"
```

验证方法：exit code（0 为成功）+ stdout 内容 + stderr 是否为空；命令生成文件时直接读取文件断言。

#### test 通道（项目自带测试）

```bash
# 跑全量
{testCommand}

# 跑指定文件/用例
{testCommand} {path}
{testCommand} -k {pattern}

# 只在改动范围内快速回归
{testCommand} --changed
```

验证方法：解析测试报告的通过/失败计数与失败用例名；报告里出现的失败即为该用例失败，并在 errorDescription 中引用失败断言的关键行。

#### library / 自定义通道

项目没有对外入口，或用户场景不属于以上任一通道时：

- 写最小调用脚本，放在 `testcase/scripts/` 下，不污染源码树
- 脚本入参、输出、退出码约定写进用例步骤
- 验证方法：脚本 exit code + stdout 关键字段

---

## qa-archive 模板

### Frontmatter

```yaml
---
name: qa-archive
description: "归档当前的QA测试会话，将活跃会话移动到归档目录并生成测试结果摘要。当用户要求归档测试、结束测试、测试结束时触发。包括但不限于：'归档测试'、'测试结束了'、'归档一下'。只要用户意图是结束当前测试会话并保存记录，都应触发此 skill。"
---
```

### 固定流程（不需要定制，所有场景通用）

1. **定位目标会话**：
   - 扫描 `testcase/sessions/active/` 下的所有会话目录
   - 只有一个活跃会话 → 直接使用
   - 多个活跃会话 → 列出所有会话（ID、scope、status），让用户确认要归档哪个
   - 没有活跃会话 → 提示用户没有可归档的会话
2. 读取目标会话的 session.json 和 testcases.md
3. 从 session.json 的 `testcases` 字段统计各状态数量，展示测试结果摘要（用户已明确要求归档，无需再确认，直接执行）
4. 将目标会话目录从 `testcase/sessions/active/{yyyymmdd}-{slug}/` 移动到 `testcase/sessions/archive/{yyyymmdd}-{slug}/`
5. 输出归档路径和结果摘要

---

## qa-verify 模板

qa-verify 是**日常调试验证** skill，与 plan/run/archive 不同：**不建会话、不写 testcases.md、不归档**，目标是快速给出结论。与 qa-plan 等共享 `testcase/memory.json`（含 tips 经验）。

### Frontmatter

```yaml
---
name: qa-verify
description: "快速验证被测系统的某个具体行为，用于日常调试测试（不需要正式编写用例）。当用户想快速确认某个功能是否正常、某个接口返回什么、排查某个现象，且没有要求编写用例或执行正式测试时触发。触发词包括：'验证一下'、'试试'、'调试'、'确认XX是否正常/可用'、'帮我看看XX'、'排查XX现象'。当用户意图是编写用例/制定测试计划/开始一轮正式测试时，转 qa-plan；意图是执行/复测已有用例时，转 qa-run；意图是归档测试时，转 qa-archive。关键分界：用户只是口头点名一个具体行为想立即知道结果，而不是要一轮完整的测试流程。"
---
```

### 固定流程

1. 读取 `testcase/memory.json`（存在则加载 apiBaseUrl、baseUrl、credentials、custom、tips；不存在则按项目上下文中的默认值继续）
2. 展示相关 tips（见「tips 经验复用」）
3. 解析验证目标（见「目标解析」）
4. 推导验证点：阅读与被测目标相关的代码，或参考 {{验证点参考}}，推导最小验证路径（一条命令能验证的不要拆两条）
5. **能力探测**：确认该验证点所需工具可用（缺失时按降级链处理）；同时探测目标服务是否可达（如 `curl -sf {apiBaseUrl}/health`）。缺失时**报一句缺失项即可，不等用户补全**，能降级就降级继续
6. 串行执行验证点（**主 agent 直接执行，不启动子任务**）：{{执行通道与命令参考}}
7. 输出结论（见「结论输出」）
8. 收尾：草拟 tip 请求确认后写入 memory.json；用户要求留档时追加 `testcase/debug-notes.md`

### 目标解析

- **目标明确**（用户点名了具体行为，如"验证删除 XX 返回 409"）→ 直接推导验证点并执行，**不等待确认**
- **目标模糊**（如"帮我看看这个功能正不正常"）→ 先展示推导出的验证点清单（1-3 行），**等用户确认后再执行**

### 验证点推导

- **核心验证点**：用户点名的断言必跑
- **关联验证点**：只列在结论末尾的"可继续验证"清单（如"解绑后删除应成功"），**不主动执行**，等用户点头
- 优先复用 memory 中的现成测试资产（测试账号、已创建的资源 ID 等），避免重复造数据
- 一条验证 = 一次命令执行，能合并的合并

### 结论输出

- 每个验证点给一行结论：**预期 vs 实际**
- **失败时只报现象**：实际返回/输出关键字段 + 必要日志摘录，**不推测原因、不点名代码文件、不自动深挖**。下一步方向由用户指示
- 不自动重试、不自动改数据、不自动重启服务
- 结论末尾列出"可继续验证"的关联点（如有）
- 若发生了通道降级，注明降级到哪一级及未覆盖的部分

### tips 经验复用

- memory.json 中 `tips` 字段存经验条目：`{"tag": "凭证", "tip": "删除被引用的资源返回 409，需先解绑"}`（tag 为功能关键词）
- **执行前**：用目标中的功能词匹配 `tips[].tag`，命中的全部展示；无命中则展示最近 3 条
- **执行后**：若本次调试发现了可复用的坑或手法，草拟成 tip 条目（tag + tip 一句话），展示给用户确认；用户说"记"才写入 memory.json 的 `tips` 数组（保留已有条目，追加新条目），说"不记"则丢弃。用户未确认不写入

### 留档

- 默认**不留痕**，结论只输出到对话
- 用户明确说"记录/留档/记一下"时，追加到 `testcase/debug-notes.md`：时间 + 验证目标 + 结论 + 本次新增 tips

### 可变区域

- **验证点参考**：被测系统的验证入口速查（接口路由表 / 页面路由 / CLI 命令清单），供推导验证点时引用。与 qa-plan 用例编写要求中的信息保持一致，来自同一次项目盘点
- **执行通道与命令参考**：与 qa-run 使用同一套通道命令参考，并加一条「串行执行、不启动子任务」的说明

### 通用规则（qa-verify 专用，其余与 qa-plan 共用）

- 主 agent 串行执行，不启动子任务（调试是交互迭代过程，保持上下文连续）
- 验证点不超过 5 个（超过说明目标太宽，回到「目标解析」先收窄范围）
- 不涉及 session.json / testcases.md，会话状态、用例状态规则不适用
- 其余同通用规则（中文输出、优先使用 memory.json 配置、失败只描述现象、路径相对项目根）

---

## 生成质量要求

- skill 的 description 要"推一点"，让触发更积极，避免用户明确需要时却没触发
- 命令参考要带注释，且命令里的地址、端口、路径、参数必须是项目里能核实的真实值
- 每个通道都要带「探测 + 降级」信息，不能假设工具已装
- 用户提供了典型用例示例时，将其作为 qa-plan 中用例编写要求的示例
- 所有生成的 skill 写入通用规则（中文输出、纯文本状态、状态由 session.json 管理、失败只描述现象、串行槽立即更新/并行槽统一更新、路径相对项目根、工具探测与降级、并行表述不绑定具体机制）
- 所有生成的 skill 写入「项目上下文」，只写可核实事实；不确定的标「待确认」并进入生成报告
- qa-plan 的用例编写要求必须包含「依赖用例」「互斥用例」标注规范，概览表格包含「依赖」「互斥」两列，并给出**本项目实际通道**的步骤粒度示例
- qa-run 必须包含 DAG 调度（拓扑排序 + 层级并行）与能力探测/降级步骤，并行上限默认 5；并行槽的表述为「同一批动作内同时启动，环境不支持则串行并注明」
- 用例有多种通道时，qa-run 中要说明按用例的「测试通道」字段选择对应工具
- ui 通道的 skill 中必须包含「同一浏览器页面的用例必须串行」的并行限制说明
- qa-verify 必须包含 tips 复用机制（执行前按 tag 匹配展示、执行后草拟确认才写入），且写入 memory.json 的 tips 必须在用户确认之后
- qa-verify 必须包含「目标明确直接跑、目标模糊先确认」与「失败只报现象不深挖」规则
- 生成的 skill 内部一律使用相对路径（如 `testcase/`、`testcase/memory.json`、`testcase/sessions/active/`），**不得写死 skill 安装目录或任何 Agent 专有路径与机制**（如特定 Agent 的 skill 目录常量、frontmatter 私有字段、子任务工具名、轮次概念）。这保证生成的 skill 只依赖被测项目自身的 `testcase/` 目录，可被任意 Agent 加载执行
