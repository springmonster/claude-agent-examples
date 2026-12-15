# `step09_subagent.py` 详细解释

> 导航：上一版 [step08_plan_todolist.explained.md](./step08_plan_todolist.explained.md)｜下一版 [step10_agent_team.explained.md](./step10_agent_team.explained.md)｜总览 [CODE_EXPLAINED.md](./CODE_EXPLAINED.md)

## 源码锚点

| 内容 | 行号 |
|------|------|
| 路径常量 / `SkillLoader` / `MemoryStore` | `22-115` |
| `_json_safe` / `_TextExtractor` / `web_fetch` | `118-169` |
| Todo 状态 / `render_todos` / `update_todos` | `172-209` |
| `execute_basic_tool`（7 个基础工具） | `212-352` |
| `build_subagent_prompt` / `SUBAGENT_SPECS` | `354-423` |
| `resolve_subagent_type` | `427-432` |
| `run_subagent` | `435-484` |
| 主 Agent 系统提示词 / `TOOLS` | `488-596` |
| 主循环 / 派单拆分与并发 / 结果收集 | `600-693`（并发在 `662-675`） |

## 一句话定位

在 step08（TodoList 计划）基础上引入**子 Agent（Subagent）机制**：主 Agent 把探索、查证、读写文件等细节任务派给拥有独立上下文的小 Agent，只把精简结论收回主对话；并支持多个互不依赖的子任务并发执行。

---

## 1. 这个文件解决了什么问题

主 Agent 如果亲自完成所有探索，会出现两个问题：

1. **主上下文被大量中间输出污染**：读文件、grep、命令输出都堆进 `history`，很快变长；
2. **没有权限分层**：主 Agent 如果什么工具都有，简单只读任务也可能误写文件。

step09 的解决方案：

- 抽象出 7 个基础工具和统一执行函数 `execute_basic_tool()`；
- 定义 5 种"小太监"子 Agent 身份，每种有明确的职责边界、工具白名单和最大轮数；
- 主 Agent 只保留 `run_command / web_fetch / load_skill / update_todos / dispatch_subagent`，文件读写等能力交给子 Agent；
- 主 Agent 通过 `dispatch_subagent` 派单，一个或多个子 Agent 在独立 `messages` 中运行，结束后只把一段结论字符串返回主 Agent；
- 同一条 assistant 消息里出现多个 `dispatch_subagent` 时，用 `ThreadPoolExecutor` 并发执行。

---

## 2. 与 step08 的差异

| 能力 | step08 | step09 |
|------|--------|--------|
| 基础工具 | 3 个 | 7 个：新增 `read_file`、`write_file`、`glob`、`grep` |
| 工具执行 | 主循环内联分发 | 抽成 `execute_basic_tool(block, prefix)` 共用 |
| 主 Agent 工具集 | 含全部基础工具 | 只直接持有 `run_command/web_fetch/load_skill/update_todos/dispatch_subagent` |
| 子 Agent | ❌ | 5 种子 Agent 身份，独立 system prompt、工具白名单、轮数上限 |
| 并发 | ❌ | 多个 `dispatch_subagent` 用线程池并行 |
| 上下文隔离 | ❌ | 子 Agent 的中间消息不进入主 `history`，只返回摘要 |
| 记忆压缩 | ❌ | ❌（同 step08） |

---

## 3. 整体架构

```mermaid
flowchart TD
    subgraph Main["主 Agent（皇上身边的总管）"]
        A["用户输入 -> history"] --> B["调用主模型<br/>tools=基础3件套+update_todos+dispatch_subagent"]
        B --> C{"stop_reason == tool_use ?"}
        C -->|"否"| D["输出最终回答<br/>检查 TODOS 是否全部 completed"]
        D --> E["清空计划 / 结束或提醒继续"]
        C -->|"是"| F["拆分 tool_use blocks"]
        F --> G["普通工具 blocks"]
        F --> H["dispatch_subagent blocks"]
    end

    subgraph Normal["普通工具顺序执行"]
        G --> G1["run_command / web_fetch / load_skill"]
        G --> G2["update_todos"]
        G1 --> R["收集 tool_result"]
        G2 --> R
    end

    subgraph Sub["子 Agent 执行（可并发）"]
        H --> H1{"dispatch 数量 > 1 ?"}
        H1 -->|"否"| H2["run_subagent(...) 顺序"]
        H1 -->|"是"| H3["ThreadPoolExecutor 并发调用 run_subagent"]
        H2 --> H4["返回结论字符串"]
        H3 --> H4
    end

    H4 --> R
    R --> S["按原始 tool_use 顺序组装 user tool_result 消息<br/>追加 history / history.jsonl"]
    S --> B
```

主 Agent 的上下文只多出一次 `dispatch_subagent` 调用和一条简短结论；子 Agent 内部读了哪些文件、执行了哪些命令、轮次过程都不会进入主 `history`。

---

## 4. 七个基础工具

`_TOOL_SCHEMAS` 定义并在 `execute_basic_tool()` 中实现：

| 工具 | 参数（核心） | 实现要点 |
|------|--------------|----------|
| `run_command` | `command` | `subprocess.run(shell=True, capture_output=True, text=True)`；打印命令前 200 字符；返回 stdout 或 stderr |
| `web_fetch` | `url`、`mode`、`max_chars` | urllib 抓取 + HTMLParser 正文提取（跳过 script/style），支持 raw/text、默认 8000 字符截断 |
| `load_skill` | `name` | 调 `SkillLoader.get_content()` 返回 `<skill>` 包裹正文 |
| `read_file` | `path` | `Path.read_text()`，异常返回错误文本 |
| `write_file` | `path`、`content` | 自动创建父目录，覆盖写入；返回写入结果 |
| `glob` | `pattern` | `Path(".").glob(pattern)`，排序后返回路径列表，无匹配返回提示 |
| `grep` | `pattern`、`path` | 调用系统 `grep -r --include=*.py --include=*.md -n`，默认路径 `.` |

`execute_basic_tool(block, prefix="")` 接受带 `.name` / `.input` 的对象（主循环传 `ToolUseBlock`，子 Agent 和队友可传 `SimpleNamespace`）：

- 打印带 `prefix` 的调用日志；
- 按工具名分发到具体实现；
- 未知工具返回错误字符串而不是抛异常；
- 所有输出最终转换为字符串作为 `tool_result`。

```mermaid
flowchart LR
    A["ToolUse block"] --> B{"工具名"}
    B -->|"run_command"| C["shell 子进程"]
    B -->|"web_fetch"| D["urllib + HTML 提取"]
    B -->|"load_skill"| E["SkillLoader"]
    B -->|"read_file"| F["Path.read_text"]
    B -->|"write_file"| G["mkdir + write_text"]
    B -->|"glob"| H["Path.glob"]
    B -->|"grep"| I["grep 子进程"]
    B -->|"其他"| J["返回未知工具错误"]
    C --> K["统一返回字符串"]
    D --> K
    E --> K
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
```

---

## 5. 子 Agent 身份与权限

### 5.1 身份表

| key / 身份 | 职责 | 工具白名单 | 最大轮数 |
|------------|------|------------|----------|
| `xiaohuangmen` 通传小黄门 | 轻量只读跑腿 | `run_command`、`read_file`、`glob`、`grep` | 8 |
| `sili_suitang` 司礼监随堂小太监 | 阅读文档、技能 | `load_skill`、`read_file`、`glob`、`grep` | 12 |
| `dongchang_tanshi` 东厂探事小太监 | 调查检索（含网页） | `run_command`、`web_fetch`、`load_skill`、`read_file`、`glob`、`grep` | 15 |
| `shangbao_dianbu` 尚宝监典簿小太监 | 核验结果 | `run_command`、`read_file`、`glob`、`grep` | 12 |
| `neiguan_yingzao` 内官监营造小太监 | 可写文件的完整执行者 | 全部 7 个基础工具 | 20 |

`SUBAGENT_TYPE_OPTIONS = list(SUBAGENT_SPECS.keys())` 用于主 Agent 的工具枚举参数；`resolve_subagent_type()` 对输入做去空格、未知或空值回退为默认 `neiguan_yingzao`。

### 5.2 子 Agent 系统提示词 `build_subagent_prompt()`

- 明确身份（title）、职责（duty）、权限边界（boundary）；
- 不需要皇帝口吻/奉天承运前缀；
- 通过调用工具完成任务，最后返回简短中文结论；
- 只报告结论与关键依据，不返回大段中间过程；
- 不允许再派发其他子 Agent。

### 5.3 子 Agent 运行函数 `run_subagent()`

签名：

```python
def run_subagent(task, agent_type="neiguan_yingzao", purpose="", max_turns=None) -> str
```

执行步骤：

1. 全局计数器 `_SUBAGENT_COUNTER` 自增，生成显示标签（优先 `purpose`，否则取 `task` 前 40 字）；
2. 解析 `agent_type`，取出 spec（title / system_prompt / tools / max_turns）；
3. 允许调用方通过 `max_turns` 覆盖轮数；
4. 构造该身份专属的 `tools = [_TOOL_SCHEMAS[t] for t in spec["tools"]]`；
5. 创建全新的隔离消息列表：`messages = [{"role": "user", "content": task}]`；
6. 最多循环 `turns` 次：
   - 调用模型，`max_tokens=2000`，传子 Agent 的 system prompt、白名单工具、自己的 messages；
   - 将 assistant 原始内容追加到子 messages；
   - 若 `stop_reason != "tool_use"`：取最终文本（无文本则空串），打印结束与报告，**返回该文本**；
   - 否则逐个 `tool_use` 调用 `execute_basic_tool(block, prefix="子(标签)·")`，收集 tool_result，作为 user 消息追加到子 messages；
7. 达到轮数上限仍未结束：打印并返回失败说明字符串。

```mermaid
flowchart TD
    A["run_subagent(task, agent_type, purpose, max_turns)"] --> B["计数 + 解析身份 spec"]
    B --> C["tools = 白名单对应 schema<br/>messages = [user task]"]
    C --> D["for turn in range(turns)"]
    D --> E["client.messages.create(max_tokens=2000, system, tools, messages)"]
    E --> F["messages.append(assistant)"]
    F --> G{"stop_reason != tool_use ?"}
    G -->|"是"| H["取最终文本<br/>打印并返回给主 Agent"]
    G -->|"否"| I["遍历 tool_use blocks<br/>execute_basic_tool(prefix=子标签)"]
    I --> J["messages.append(user tool_results)"]
    J --> K{"还有轮数 ?"}
    K -->|"是"| D
    K -->|"否"| L["打印达到上限<br/>返回失败说明字符串"]
```

---

## 6. 主 Agent 与派单流程

### 6.1 主 Agent 系统提示词

在 step08 的"行事规矩"基础上新增：

- 第 5 条：需要大量探索、核验或读写文件的细节任务，使用 `dispatch_subagent` 派给小太监；主 Agent 只做决策和汇总；
- 第 6 条：多个互不依赖的子任务可并行派发；选择身份时遵循权限最小化原则（只读任务不要选可写身份）；
- 列出 5 个身份的说明，供模型填入 `agent_type`。

### 6.2 `dispatch_subagent` 工具 schema

- `task`（必填）：交给子 Agent 的任务说明；
- `agent_type`（必填，enum 为 5 种 key）；
- `purpose`（可选）：显示在日志前缀中的用途标签。

### 6.3 主 Agent 可用工具

`TOOLS` 只包含：

1. `run_command`
2. `web_fetch`
3. `load_skill`
4. `update_todos`
5. `dispatch_subagent`

注意：主 Agent **没有直接暴露** `read_file`、`write_file`、`glob`、`grep`；它只能通过子 Agent 完成这些操作。主循环对普通工具的分发也只处理前三个基础工具和 `update_todos`。

### 6.4 并发与结果排序

当一条 assistant 消息中包含多个 `tool_use`：

1. 先拆成 `dispatch_blocks`（`name == "dispatch_subagent"`）与 `other_blocks`；
2. 普通工具顺序执行并把结果写入 `results_map[block.id]`；
3. `dispatch_blocks`：
   - 数量 > 1：打印并发提示，定义 `_run_one(block)` 调用 `run_subagent(...)` 并返回 `(block.id, 结论)`；用 `ThreadPoolExecutor(max_workers=len(dispatch_blocks)).map(...)` 并行执行；打印 `[主上下文压缩]` 及摘要字符数；
   - 数量 == 1：直接顺序调用；
4. 最终按原始 `tool_blocks` 顺序生成 tool_result 列表，保证每个 `tool_use_id` 都能对应；
5. 作为一条 user 消息追加到主 `history` 和 `history.jsonl`。

```mermaid
sequenceDiagram
    participant Main as 主 Agent 循环
    participant API as 主模型
    participant Pool as ThreadPoolExecutor
    participant Sub as run_subagent
    Main->>API: messages.create(history)
    API-->>Main: assistant(content=[ToolUse(dispatch_subagent x2), ToolUse(update_todos)])
    Main->>Main: other_blocks 顺序执行 update_todos
    Main->>Pool: 提交两个 dispatch_subagent 任务
    par 子 Agent A
        Pool->>Sub: run_subagent(task A)
        Sub-->>Pool: 结论 A
    and 子 Agent B
        Pool->>Sub: run_subagent(task B)
        Sub-->>Pool: 结论 B
    end
    Pool-->>Main: [(tool_use_id_A, 结论A), (tool_use_id_B, 结论B)]
    Main->>Main: 按原始 tool_use 顺序组装 tool_result user 消息
    Main->>Main: 追加 history / history.jsonl
    Main->>API: 下一轮 messages.create(history)
```

---

## 7. 主循环完整流程

```mermaid
flowchart TD
    A["外层 while True: input() 用户输入"] --> B["追加 user 消息到 history 和 history.jsonl"]
    B --> C["内层: 调用主模型 max_tokens=20000"]
    C --> D["追加 assistant 原始内容到 history 和 history.jsonl"]
    D --> E{"stop_reason == tool_use ?"}
    E -->|"否"| F["取最终文本并打印"]
    F --> G{"TODOS 有未完成项 ?"}
    G -->|"是"| H["打印计划尚未办妥<br/>追加提醒 user 消息"]
    H --> C
    G -->|"否"| I["全部完成则打印并清空 TODOS<br/>结束本轮"]
    I --> A
    E -->|"是"| J["拆分 tool_use blocks"]
    J --> K["普通 blocks 顺序执行"]
    J --> L["dispatch blocks 并发或顺序执行"]
    K --> M["results_map 按 id 汇总"]
    L --> M
    M --> N["按原始 tool_use 顺序生成 tool_results<br/>追加 user 消息 history / history.jsonl"]
    N --> C
```

---

## 8. 设计要点与潜在边界

1. **真正的上下文隔离**：子 Agent 的 `messages` 是局部变量，轮次结束即销毁；主 Agent 只收到返回字符串，大幅节省主上下文。
2. **权限白名单靠 schema 实施**：子 Agent 只被传入自己允许的工具 schema，不提供可调用的工具模型就无法发起；这是软约束（提示词层面还要求不能互相派发），没有后端业务鉴权。
3. **并发共享客户端与打印**：多个 `run_subagent` 线程共享全局 Anthropic client 和 `execute_basic_tool` 打印；计数器 `_SUBAGENT_COUNTER += 1` 没有锁，依赖 GIL 但严格说不具备原子性保证。
4. **没有 MCP、没有 hooks、没有压缩**：这是 step09 的边界，后续 step10/11/12 逐步加上。
5. **`max_tokens=2000` 对子 Agent**：复杂子任务可能因输出截断提前结束；子 Agent 轮数按身份限制（8~20）。
6. **主 Agent 不能直接读写文件**：如果任务需要读写，只能通过 `dispatch_subagent`（默认身份可写文件）；注意 `neiguan_yingzao` 具备全部 7 个工具，包括 `write_file`。
7. **警告**：`run_command` 仍为 `shell=True`，`write_file` 可覆盖任意相对/绝对路径，`web_fetch` 可访问任意 URL；这些是教学代码简化，不适合直接用于生产。

---

## 9. 运行前置与命令

- `.env`：`ANTHROPIC_API_KEY`（可选 `ANTHROPIC_BASE_URL`）、`ANTHROPIC_MODEL`；
- 项目根目录存在 `skills/`、`templates/USER.md`、`memory/MEMORY.md`；
- 在项目根目录运行：

```bash
python build-agent-example/code/step09_subagent.py
```

---

## 10. 小结

step09 把 Agent 从"单线程全能助手"升级成"主从协作结构"：

- 基础工具集中实现并复用；
- 5 种子 Agent 按职责和权限分工，拥有独立上下文与轮数上限；
- 主 Agent 负责拆解、派单、汇总，并可并发派出多个子 Agent；
- 子 Agent 结果以摘要形式回到主上下文，有效控制主上下文体积。

## 输入/输出示例

### 示例 1：单次派单

主模型发出工具调用：

```json
{
  "name": "dispatch_subagent",
  "input": {
    "task": "阅读 step08 的 TodoList 实现，总结状态校验规则",
    "agent_type": "sili_suitang",
    "purpose": "核对 step08 文档"
  }
}
```

`run_subagent()`（`435-484`）会：

1. 新建隔离 `messages = [{"role": "user", "content": task}]`；
2. 只给子 Agent 传入 `sili_suitang` 白名单工具（`load_skill`、`read_file`、`glob`、`grep`）；
3. 循环调用模型并用 `execute_basic_tool(..., prefix="子(司礼监随堂小太监)·")` 执行工具；
4. 模型结束工具调用后，把最终文本作为 `tool_result` 返回主 Agent，例如：

```text
[小太监回禀]: step08 的 update_todos 要求全量提交；同一时间只允许一个 in_progress；所有项 completed 后会清空 TODOS。
```

主 `history` 中只新增这条 assistant `tool_use` 和对应 `tool_result` 摘要，不包含子 Agent 内部读文件/搜索的中间消息。

### 示例 2：并发派单

同一条 assistant 消息里出现 2 个 `dispatch_subagent` 时（`662-675`）：

- 拆分 `dispatch_blocks`；
- 打印 `[并发派遣 2 个小太监...]`；
- `ThreadPoolExecutor(max_workers=len(dispatch_blocks))` 并发执行 `run_subagent`；
- 每个结果打印 `[主上下文压缩]: 子代理仅向主 history 追加 N 字`；
- 结果按原始 `tool_blocks` 顺序写入 `tool_results`（`686-693`），保证 `tool_use_id` 一一对应。

### 示例 3：未知身份回退

若模型传入不存在的 `agent_type`（如 `"unknown"`），`resolve_subagent_type()` 会回退为 `neiguan_yingzao`（`427-431`），该身份拥有全部 7 个基础工具，包括 `write_file`。

---

## 端到端数据流示例：输入 → 中间产物 → 输出

**场景**：用户要求"审查 step08 的 TodoList 实现并写入 summary.md"。

| 阶段 | 中间产物/输出 | 示例 |
|------|---------------|------|
| 主输入 | 主 `history` 新增 user 消息 | `history = [user("审查 step08 的 TodoList 实现并写入 summary.md")]` |
| 主模型第 1 次响应 | 主模型发出 `dispatch_subagent` | `tool_use {"name":"dispatch_subagent","input":{"task":"审查 step08 ...","agent_type":"neiguan_yingzao","purpose":"审查 TodoList"}}` |
| 主循环拆分（中间产物） | `dispatch_blocks` 与非 dispatch blocks 分离 | 该次只有 1 个 dispatch block → 顺序调用 `run_subagent(...)` |
| 子 Agent 初始化（中间产物） | 独立 `messages`、独立 system prompt、白名单 `tools` | `messages = [user("审查 step08 ...")]`；`tools` 为 `neiguan_yingzao` 专属 7 个基础工具 |
| 子 Agent 工具循环（中间产物，仅在子上下文） | 子模型调用 `read_file`/`glob`/`grep`/`write_file` 等；每次 tool_result 追加到子 `messages` | 例：`read_file("build-agent-example/code/step08_plan_todolist.py")` 返回源码文本；`write_file("summary.md", "...")` 返回写入说明；这些中间消息**不进入主 `history`** |
| 子 Agent 最终响应 | 取最终文本作为结论 | `"已审查：update_todos 强制同时仅一个 in_progress；全部完成后清空。已写入 summary.md。"`（示意） |
| 主 `history` 新增 | 主模型 assistant `tool_use` + 一条 user `tool_result`（仅摘要字符串） | `history = [user, assistant(tool_use dispatch_subagent), user(tool_result("已审查：..."))]` |
| 主模型第 2 次响应 | 汇总后给用户最终回答 | `stop_reason="end_turn"`，文本如"奉天承运皇帝诏曰：已派小太监审查……" |
| 输出/持久化 | 终端打印；子 Agent 通过工具写入的 `summary.md` 是唯一磁盘产物；主 `history.jsonl` 记录主消息 | 子 Agent 的完整 `messages` 在 `run_subagent` 返回后被丢弃 |

**完整轨迹**：

```text
输入: 你: 审查 step08 并写入 summary.md
中间 主 history: [user(...)]
中间 主模型: tool_use dispatch_subagent(task="审查 step08 ...", agent_type="neiguan_yingzao")
中间 子 messages: [user("审查 step08 ...")]
中间 子模型: tool_use read_file(path="...step08...") / grep(pattern=...) / ...
中间 子 tool_result: 文件内容、grep 输出等（仅保留在子 messages）
中间 子模型: tool_use write_file(path="summary.md", content="...") -> 工具结果
中间 子模型最终文本: "已审查……已写入 summary.md"
中间 主 tool_result: "已审查……已写入 summary.md"（仅摘要）
中间 主模型最终回答: "奉天承运皇帝诏曰：……"
输出: 终端打印最终回答
落盘: summary.md（子 Agent 写入）；主 history.jsonl 记录主消息
丢弃: 子 messages 全部中间工具调用和输出
```

若有 2 个 `dispatch_subagent` tool_use，则在"拆分"阶段进入 `ThreadPoolExecutor` 并发执行，每个子任务仍只把各自最终结论汇总回主 `history`，结果按原始 `tool_use` 顺序排列。

## 已知缺陷核对（静态检查）

本次已按源码行号核对（未运行脚本）：

- 主 Agent `TOOLS`（`531-596`）只包含 `run_command`、`web_fetch`、`load_skill`、`update_todos`、`dispatch_subagent`，不直接暴露读写文件工具；
- 子 Agent 工具由 `spec["tools"]` 白名单构造成 schema（`448`），没有 MCP/hooks/压缩；
- 子 Agent 内部消息是局部变量，返回后丢弃（`453-469`）；
- 并发路径共享全局 `client` 与打印函数，`_SUBAGENT_COUNTER += 1` 无锁（`441-442`）。

> 说明：本文基于源码静态分析编写，未实际运行脚本验证。
