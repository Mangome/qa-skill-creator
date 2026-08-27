# QA Skill 生成模板

本文件是 qa-skill-creator 的模板规则，供 init 和 update 子命令共用。包含 4 个 QA skill（qa-plan、qa-run、qa-archive、qa-verify）的固定骨架、可变区域定义、各测试方式的命令参考，以及生成质量要求。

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
    "browserType": "chromium",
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
- `custom`：场景相关的其他固定配置（由具体 skill 场景决定 key），其中 `maxParallel` 控制并行执行的最大并发数，默认 5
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

| 编号 | 用例 | 方式 | 依赖 | 互斥 |
|------|------|------|------|------|
| TC-001 | 用例标题 | {{方式标签}} | - | - |

---

## TC-001 用例标题
- **测试方式：** {{方式标签}}
- **前置条件：** xxx
- **依赖用例：** -（无依赖填"-"，有依赖填用例编号如"TC-002"，多个依赖用逗号分隔）
- **互斥用例：** -（无互斥填"-"，有互斥填用例编号如"TC-003"，多个用逗号分隔）
- **步骤：**
  1. 具体步骤
- **预期结果：** xxx
```

**依赖 vs 互斥的区别**：
- **依赖**：需要另一个用例的执行结果作为输入（如 TC-002 创建了记录，TC-005 要用这个记录 ID）→ TC-005 必须等 TC-002 完成后才能执行
- **互斥**：不能同时执行，但不需要输出传递（如两个用例操作同一浏览器的同一页面、修改同一条数据库记录的不同字段）→ 必须串行，但执行顺序不限

如果场景只有一种测试方式，概览表格中的"方式"列和用例详情中的"测试方式"字段仍然保留，填入固定值即可。

### 通用规则（写入每个 skill）

- 所有面向用户的输出使用中文
- 用例状态使用纯文本，不使用 emoji
- 失败记录只描述现象，不推测原因或涉及的代码文件
- 用例状态由 session.json 的 `testcases` 字段统一管理，testcases.md 只记录用例定义，不记录执行状态
- 串行槽内的用例：每条执行后立即更新 session.json 中对应用例的 status、actualResult、errorDescription
- 并行槽内的用例：组内全部完成后统一更新 session.json，防止并发写入冲突
- 执行命令时，优先使用 memory.json 中的配置值（如地址、账号），而非硬编码或重复询问用户
- 并行槽内的用例必须在同一个 turn 内同时启动所有 subagent，不得逐个启动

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
2. **读取 `testcase/memory.json`**，如果存在则加载已有配置（如 baseUrl、apiBaseUrl、credentials 等）
3. 收集测试范围和基础URL —— **已在 memory 中的信息直接使用，不再询问用户**；仅询问 memory 中缺失的必要信息
4. **阅读项目中与测试范围相关的代码**，理解被测功能
5. **检查测试依赖是否齐备** —— 根据对被测功能的理解，识别执行测试所必需的依赖项（如测试样本数据、测试账号、特定的环境配置、外部服务可用性等）。如果存在明确缺失的依赖，向用户说明缺失项并询问如何补全，待用户补充后再继续；如果没有缺失，直接进入下一步
6. 生成会话 ID（格式 `{yyyymmdd}-{slug}`），创建目录 `testcase/sessions/active/{会话ID}/`
7. 创建 session.json（status: planning），`testcases` 字段在编写用例后填入
8. 编写 testcases.md（只包含用例定义，不包含状态）
9. 将所有用例的初始状态写入 session.json 的 `testcases` 字段（均为 `{ "status": "待执行" }`）
10. 展示用例，等待用户确认（**确认前不做任何其他操作**）
11. 确认后更新 session.json 的 status 为 confirmed
12. **将本次会话中用户提供的、可跨会话复用的配置写入 memory.json**（合并写入，不覆盖已有的其他字段）—— 写入前告知用户将保存哪些信息

### 可变区域 — "用例编写要求"

此部分需要根据场景定制：

```markdown
#### 用例编写要求

{{根据测试方式生成步骤编写规范}}

**依赖与互斥标注**：每条用例必须标注"依赖用例"和"互斥用例"两个字段，用于执行时的调度：
- **依赖用例**（需要输出传递）：
  - 无依赖填 `-`
  - 有依赖填用例编号，如 `TC-002`；多个依赖用逗号分隔，如 `TC-002, TC-003`
  - 判断标准：需要另一个用例的执行结果作为输入（如依赖 TC-002 创建的记录 ID）→ 必须标注依赖
- **互斥用例**（不能并行但无需输出传递）：
  - 无互斥填 `-`
  - 有互斥填用例编号，如 `TC-003`；多个用逗号分隔
  - 判断标准：
    - 共享同一有状态的执行环境（如同一浏览器页面、同一 shell 会话）→ 标注互斥
    - 操作同一资源的写操作且可能互相覆盖（如多个用例都修改同一条记录的同一字段）→ 标注互斥
- **不需要标注的情况**（可以并行）：
  - 纯读操作、操作不同资源、操作不同模块
  - 操作同一资源的不同部分（如 TC-001 创建用户 A、TC-002 创建用户 B，虽然都操作用户表但互不影响）
- 概览表格需包含"依赖"和"互斥"两列

示例 - 如果是 api 方式：
- 步骤要写清楚 HTTP 方法、路径、请求头、请求体
- 不能写"调用登录接口"，要写"POST /api/login，body: {\"username\": \"admin\"}"
- 两个用例分别创建不同的用户 → 无依赖、无互斥，可并行
- 一个用例创建用户，另一个用例修改该用户 → 修改者依赖创建者

示例 - 如果是 cli 方式：
- 步骤要写清楚完整命令、参数、输入
- 不能写"运行工具"，要写"执行 mytool --input data.csv --format json"
- 两个用例分别处理不同的输入文件 → 无依赖、无互斥，可并行

示例 - 如果是 ui 方式：
- 步骤要具体到 playwright-cli 可执行的粒度
- 不能写"填写表单"，要写"在用户名输入框输入 admin"
- 同一浏览器页面上的多个操作用例 → 互斥（共享浏览器状态），必须串行
- 不同页面的操作 → 视情况判断，同一标签页内互斥，不同标签页可并行
```

---

## qa-run 模板

### Frontmatter

```yaml
---
name: qa-run
description: "执行测试用例，支持首次执行和复测。根据用例的测试方式自动选择工具进行测试，记录通过/失败结果。当用户要求执行测试、跑测试、运行用例、复测、重新测试失败用例时触发。包括但不限于：'执行测试'、'跑一下用例'、'开始跑测试'、'复测一下'、'重新测试失败的'、'retest'。只要用户意图是执行或复测测试用例，都应触发此 skill。"
---
```

### 固定流程

1. **定位目标会话**：
   - 扫描 `testcase/sessions/active/` 下的所有会话目录
   - 如果只有一个活跃会话 → 直接使用
   - 如果有多个活跃会话 → 列出所有会话（ID、scope、status），让用户确认要执行哪个
   - 如果没有活跃会话 → 提示用户先通过 qa-plan 创建会话
2. 读取目标会话的 session.json，检查 status 为 confirmed 或 testing
3. **读取 `testcase/memory.json`**，加载全局配置（如 baseUrl、credentials 等），用于命令中的变量替换
4. 更新目标会话的 session.json 的 status 为 testing
5. 从 session.json 的 `testcases` 字段筛选用例：
   - 跳过状态为"通过"的用例
   - 执行所有"待执行"、"失败"、"待复测"的用例
   - 如果所有用例均为"通过"，告知用户无需执行
6. {{环境准备步骤}}
7. 依赖分析与调度规划：
   - 根据 testcases.md 中每条用例的"依赖用例"和"互斥用例"字段，构建依赖图（DAG）和互斥关系
   - 调度算法（拓扑排序 + 层级并行）：
     1. 构建依赖图：以用例为节点，"依赖"关系为有向边，"互斥"关系为无向边
     2. 拓扑排序确定层级：无依赖的用例归入第 0 层，仅依赖第 0 层的归入第 1 层，以此类推
     3. 在同一层级内，将有互斥关系的用例拆分到不同的串行槽（同一串行槽内的用例必须按序执行，不同串行槽之间可以并行）
     4. 无互斥关系的同层用例归入同一个并行槽
   - 并行上限：读取 `testcase/memory.json` 中的 `custom.maxParallel`，默认为 5。当同一层级的并行用例数超过上限时，按用例编号顺序分批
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
8. 按调度计划逐层执行用例：
   - **每一层的执行规则**：
     - 同一并行槽内的用例，**必须在同一个 turn 内同时启动所有 subagent**，不得逐个启动。具体做法：在一条消息中发起多个 Agent 工具调用，每个调用执行一个用例
     - 同一串行槽内的用例，按编号顺序逐个执行，前一个完成后再启动下一个
     - 不同并行槽/串行槽之间可以并行
   - **层间衔接**：当前层的所有用例全部完成后，再开始下一层
   - **状态更新**：
     - 并行槽内全部用例完成后，统一更新目标会话的 session.json 中对应用例的 status、actualResult、errorDescription
     - 串行槽内每条用例执行后立即更新目标会话的 session.json 中对应用例的 status、actualResult、errorDescription
9. {{环境清理步骤}}
10. 输出汇总（从目标会话的 session.json 的 `testcases` 字段统计各状态数量）
11. 更新目标会话的 session.json 的 status（全通过 → done，有失败 → 保持 testing）

### 可变区域

需要根据场景生成以下内容：

**环境准备**：如 `playwright-cli open {baseUrl}` 或 "无需额外准备"

**执行方式和命令参考**：这是最核心的可变部分，每种测试方式需要提供：
- 操作命令参考（带注释的常用命令列表）
- 验证方法（怎么读取结果、怎么判断通过/失败）

**环境清理**：如 `playwright-cli close` 或 "无需清理"

### 各测试方式的命令参考

以下是各类测试方式的命令参考模板，生成时根据场景选择对应的内容填入。

#### ui 方式（playwright-cli）

##### 操作命令参考

```bash
# 导航
playwright-cli goto {url}

# 获取页面元素（输出元素树，元素用 e1, e2, e3 编号）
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
playwright-cli press Tab

# 对话框处理
playwright-cli dialog-accept
playwright-cli dialog-dismiss

# 标签页管理
playwright-cli tab-list
playwright-cli tab-new {url}
playwright-cli tab-select 0
playwright-cli tab-close 2

# 复杂场景使用脚本模式
playwright-cli run-code "async page => { await page.waitForLoadState('networkidle'); }"
```

##### 验证方法

```bash
playwright-cli snapshot                          # 查看页面当前状态
playwright-cli eval "document.title"             # 获取页面标题
playwright-cli eval "el => el.textContent" e5    # 获取元素文本
```

根据返回内容，对照用例的"预期结果"判断是否通过。

##### 并行限制

ui 方式通过 playwright-cli 操作浏览器，同一浏览器会话中的页面状态是共享的。因此：

- **同一浏览器页面上的用例必须串行执行**，在用例编写时标注互斥关系
- 操作不同标签页的用例，如果不会互相影响页面状态，可以并行
- 如果用例之间没有互斥标注但实际操作同一页面，执行时仍需串行处理（检测到冲突时降级为串行）

##### 操作命令参考

```bash
# GET 请求
curl -s -w "\n%{http_code}" http://localhost:8080/api/users

# POST 请求
curl -s -w "\n%{http_code}" -X POST http://localhost:8080/api/login \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "123456"}'

# PUT 请求
curl -s -w "\n%{http_code}" -X PUT http://localhost:8080/api/users/1 \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer {token}" \
  -d '{"name": "new-name"}'

# DELETE 请求
curl -s -w "\n%{http_code}" -X DELETE http://localhost:8080/api/users/1 \
  -H "Authorization: Bearer {token}"
```

##### 携带认证

```bash
# 1. 登录，获取完整响应（含 token），从响应中读取 token 值
curl -s -w "\n%{http_code}" -X POST http://localhost:8080/api/login \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "123456"}'

# 2. 用上一步拿到的 token 值替换 {token}，发起需认证的请求
curl -s -w "\n%{http_code}" http://localhost:8080/api/protected \
  -H "Authorization: Bearer {token}"
```

##### 验证方法

- 状态码：通过 `-w "\n%{http_code}"` 获取
- 响应体：检查返回的 JSON 是否包含预期字段和值

#### cli 方式（bash）

##### 操作命令参考

根据被测 CLI 工具的实际命令编写。示例：

```bash
# 执行命令
mytool --input data.csv --format json

# 带管道的命令
echo "input" | mytool process

# 带环境变量的命令
ENV_VAR=value mytool run
```

##### 验证方法

- **exit code**：`echo $?` 检查退出码，0 为成功
- **stdout**：直接检查命令输出内容是否符合预期
- **stderr**：检查是否有错误输出
- **文件输出**：如果命令生成文件，直接读取文件内容检查
  ```bash
  cat output.json
  ```

#### 自定义方式

如果用户的测试场景不属于以上三种，根据用户描述的工具和验证方式，参照上面的模式生成对应的命令参考和验证方法。关键是要提供**足够具体的命令示例**，让执行 skill 时有明确的操作指引。

---

## qa-archive 模板

### Frontmatter

```yaml
---
name: qa-archive
description: "归档当前的QA测试会话，将活跃会话移动到归档目录并生成测试结果摘要。当用户要求归档测试、结束测试、测试结束时触发。包括但不限于：'归档测试'、'测试结束了'、'归档一下'。只要用户意图是结束当前测试会话并保存记录，都应触发此 skill。"
---
```

### 固定流程（完全不需要定制，所有场景通用）

1. **定位目标会话**：
   - 扫描 `testcase/sessions/active/` 下的所有会话目录
   - 如果只有一个活跃会话 → 直接使用
   - 如果有多个活跃会话 → 列出所有会话（ID、scope、status），让用户确认要归档哪个
   - 如果没有活跃会话 → 提示用户没有可归档的会话
2. 读取目标会话的 session.json 和 testcases.md
3. 从 session.json 的 `testcases` 字段统计各状态数量，展示测试结果摘要（用户已明确要求归档，无需再确认，直接执行）
4. 将目标会话目录从 `testcase/sessions/active/{yyyymmdd}-{slug}/` 移动到 `testcase/sessions/archive/{yyyymmdd}-{slug}/`
5. 输出归档路径和结果摘要

---

## qa-verify 模板

qa-verify 是**日常调试验证** skill，与 plan/run/archive 不同：**不建会话、不写 testcases.md、不归档**，目标是快速给出结论。同样写入被测项目 skill 目录，与 qa-plan 等共享 `testcase/memory.json`（含 tips 经验）。

### Frontmatter

```yaml
---
name: qa-verify
description: "快速验证被测系统的某个具体行为，用于日常调试测试（不需要正式编写用例）。当用户想快速确认某个功能是否正常、某个接口返回什么、排查某个现象，且没有要求编写用例或执行正式测试时触发。触发词包括：'验证一下'、'试试'、'调试'、'确认XX是否正常/可用'、'帮我看看XX'、'排查XX现象'。当用户意图是编写用例/制定测试计划/开始一轮正式测试时，转 qa-plan；意图是执行/复测已有用例时，转 qa-run；意图是归档测试时，转 qa-archive。关键分界：用户只是口头点名一个具体行为想立即知道结果，而不是要一轮完整的测试流程。"
---
```

### 固定流程

1. 读取 `testcase/memory.json`（存在则加载 apiBaseUrl、baseUrl、credentials、custom、tips 等配置；不存在则询问用户）
2. 展示相关 tips（见「tips 经验复用」）
3. 解析验证目标（见「目标解析」）
4. 推导验证点：阅读与被测目标相关的代码或参考 {{验证点参考}}，推导最小验证路径（一条命令能验证的不要拆两条）
5. 快速环境检查：探测目标服务是否可达（如 curl 探测 apiBaseUrl 根路径）。缺失时**报一句缺失项即可，不等用户补全**，直接尝试执行
6. 串行执行验证点（**主 agent 直接执行，不启动 subagent**）：{{执行方式和命令参考}}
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

### tips 经验复用

- memory.json 中 `tips` 字段存经验条目：`{"tag": "凭证", "tip": "删除被引用的资源返回 409，需先解绑"}`（tag 为功能关键词）
- **执行前**：用目标中的功能词（如凭证、bot、定时、进程等场景词）匹配 `tips[].tag`，命中的全部展示；无命中则展示最近 3 条（按出现顺序）
- **执行后**：若本次调试发现了可复用的坑或手法，草拟成 tip 条目（tag + tip 一句话），展示给用户确认；用户说"记"才写入 memory.json 的 `tips` 数组（保留已有条目，追加新条目），说"不记"则丢弃。用户未确认不写入

### 留档

- 默认**不留痕**，结论只输出到对话
- 用户明确说"记录/留档/记一下"时，追加到 `testcase/debug-notes.md`：时间 + 验证目标 + 结论 + 本次新增 tips

### 可变区域

需要根据场景生成以下内容：

**验证点参考**：被测系统的主要验证入口速查（API 路由表 / 页面路由 / CLI 命令清单），供推导验证点时引用。与 qa-plan 用例编写要求中的路由/页面信息保持一致，从同一次项目分析中获取

**执行方式和命令参考**：与 qa-run 使用同一套命令参考（从上方「各测试方式的命令参考」选择对应内容），并补充"串行执行、不启动 subagent"说明

### 通用规则（qa-verify 专用，其余与 qa-plan 共用）

- 主 agent 串行执行，不启动 subagent（调试是交互迭代过程，保持上下文连续）
- 验证点不超过 5 个（超过说明目标太宽，回到「目标解析」先收窄范围）
- 不涉及 session.json / testcases.md，会话状态、用例状态规则不适用
- 其余通用规则与 qa-plan 一致（中文输出、优先使用 memory.json 配置、失败只描述现象）

---

## 生成质量要求

- skill 的 description 要"推一点"，让触发更积极，避免用户明确需要时却没触发
- 命令参考要带注释，让执行时一目了然
- 如果用户提供了典型用例示例，将其作为 qa-plan 中"用例编写要求"的示例
- 所有 skill 中写入通用规则（中文输出、纯文本状态、状态由 session.json 管理、失败只描述现象、串行槽立即更新/并行槽统一更新、并行槽同 turn 启动）
- qa-plan 的用例编写要求中必须包含"依赖用例"和"互斥用例"标注规范，概览表格需包含"依赖"和"互斥"两列
- qa-run 必须包含 DAG 调度（拓扑排序 + 层级并行），同一层的并行槽内用例必须在同一个 turn 内同时启动所有 subagent，并行上限默认 5
- 如果场景支持多种测试方式，qa-run 中要明确说明根据用例的"测试方式"字段选择对应工具
- ui 方式的 skill 中必须包含"同一浏览器页面的用例必须串行"的并行限制说明
- qa-verify 必须包含 tips 复用机制（执行前按 tag 匹配展示、执行后草拟确认才写入），且写入 memory.json 的 tips 必须在用户确认之后
- qa-verify 必须包含"目标明确直接跑、目标模糊先确认"与"失败只报现象不深挖"规则
- 生成的 skill 内部一律使用相对路径（如 `testcase/`、`testcase/memory.json`、`testcase/sessions/active/`），**不得写死 skill 安装目录或任何 Agent 专有路径**（如 `.claude/skills/`）。这保证生成的 skill 只依赖被测项目自身的 `testcase/` 目录，可被任意 Agent 加载执行，不与具体 skill 体系绑定
