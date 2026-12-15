# `step10_agent_team.py` 详细解释

> 导航：上一版 [step09_subagent.explained.md](./step09_subagent.explained.md)｜下一版 [step11_mcp.explained.md](./step11_mcp.explained.md)｜总览 [CODE_EXPLAINED.md](./CODE_EXPLAINED.md)

## 源码锚点

| 内容 | 行号 |
|------|------|
| 团队/消息常量 | `28-40` |
| `SkillLoader` / `MemoryStore` / 基础工具 | `42-366` |
| `build_subagent_prompt` / `SUBAGENT_SPECS` / `run_subagent` | `369-500` |
| `MessageBus`（send / read_inbox / broadcast） | `503-558` |
| `TeammateManager`（spawn / `_teammate_loop` / `_exec` / `_teammate_tools` / `list_all`） | `561-775` |
| 主系统提示词 / `TOOLS` | `779-953` |
| 主循环 / 斜杠命令 / 工具分发 / 最终回答提醒 | `957-1085`（`/team` `/inbox` 在 `964-974`） |

## 一句话定位

在 step09（子 Agent 派单）基础上加入**可长期存活的 Agent 团队（Agent Team）**：主 Agent 作为 `lead`，可以招募常驻队友线程，通过基于文件的收件箱（MessageBus）给队友派任务、广播和收发消息；队友空闲时轮询收件箱，有任务就继续在同一会话上下文里工作。

---

## 1. 这个文件解决了什么问题

step09 的 `dispatch_subagent` 是一次性的：

- 子 Agent 跑完就销毁，不能继续追问；
- 没有队友之间的消息协作；
- 没有跨轮次保留身份和进度的团队成员。

step10 增加"常驻团队"：

- 队友由 `TeammateManager.spawn()` 创建为后台守护线程；
- 每个队友有独立的持久 `messages` 历史、固定角色与系统提示词；
- 主 Agent（`lead`）和队友通过 JSONL 收件箱文件通信；
- 队友可执行基础工具，并可在需要时发消息回 lead 或接收新消息；
- 团队配置持久化在 `.team/config.json`，进程重启后旧线程不存在，启动时自动把残留的 `working/idle` 状态标为 `offline`。

同时保留 step09 的一次性子 Agent 机制：一次性探索用 `dispatch_subagent`，长期项目成员用 `spawn_teammate`。

---

## 2. 与 step09 的差异

| 能力 | step09 | step10 |
|------|--------|--------|
| 一次性子 Agent `dispatch_subagent` | ✅ | ✅ 保留 |
| 常驻队友 | ❌ | ✅ 守护线程 + 持久消息历史 |
| 团队持久配置 | ❌ | `.team/config.json` |
| 消息总线 | ❌ | `.team/inbox/{name}.jsonl` |
| 主/队友消息工具 | ❌ | `spawn_teammate`、`list_teammates`、`send_message`、`read_inbox`、`broadcast` |
| 主循环斜杠命令 | 无 | `/team`、`/inbox` |
| 工作状态机 | 无 | `working / idle / offline / shutdown` |
| 记忆压缩 / hooks / MCP | ❌ | ❌ |

---

## 3. 整体架构

```mermaid
flowchart TB
    subgraph LeadProcess["主进程：主 Agent (lead)"]
        U["用户"] --> Main["main 主循环"]
        Main --> LeadModel["主模型调用<br/>含 dispatch / team 工具"]
        LeadModel --> LeadTools["工具分发"]
        LeadTools --> Basic["execute_basic_tool"]
        LeadTools --> Todo["update_todos"]
        LeadTools --> Dispatch["dispatch_subagent -> 一次性子 Agent"]
        LeadTools --> TeamTools["spawn_teammate / list_teammates<br/>send_message / read_inbox / broadcast"]
    end

    subgraph Team["TeammateManager 全局对象"]
        Config[".team/config.json<br/>成员与状态"]
        Threads["threads: name -> Thread"]
    end

    subgraph Bus["MessageBus (.team/inbox/*.jsonl)"]
        LeadInbox["lead.jsonl"]
        MemberInbox["{name}.jsonl"]
    end

    TeamTools --> Team
    TeamTools --> Bus
    Team --> Threads
    Threads --> Worker["队友守护线程 _teammate_loop"]
    Worker --> Bus
    Worker --> WorkerModel["队友模型调用<br/>tools = 7基础+send_message+read_inbox"]
    WorkerModel --> Basic
    WorkerModel --> WorkerBus["send_message / read_inbox"]
    WorkerBus --> Bus
    Bus --> LeadInbox
    Bus --> MemberInbox
    Worker --> MemberInbox
    Main -->|"/inbox 或 read_inbox 工具"| LeadInbox
```

关键点：

- 所有队友线程和主循环在同一个 Python 进程内，共享 `client`、`execute_basic_tool`、`TODOS` 等全局对象；
- 队友线程在后台无限循环运行，主线程等待用户输入；
- 消息通过磁盘文件传递，进程内线程共享文件系统。

---

## 4. 消息总线 MessageBus

### 4.1 常量与目录

```python
TEAM_DIR = Path(__file__).parent / ".team"
INBOX_DIR = TEAM_DIR / "inbox"
VALID_MSG_TYPES = {
    "message", "broadcast", "shutdown_request",
    "shutdown_response", "plan_approval_response",
}
RUNTIME_STATUSES = {"idle", "working"}
TERMINAL_STATUSES = {"offline", "shutdown"}  # 定义但本文件中基本未使用
```

### 4.2 方法

- `send(sender, to, content, msg_type="message", extra=None)`
  1. 校验 `msg_type` 是否在 `VALID_MSG_TYPES`，非法返回错误字符串；
  2. 构造消息 `{type, from, content, timestamp}`，再合并 `extra`；
  3. 追加一行 JSON 到 `.team/inbox/{to}.jsonl`；
  4. 返回"已送达"说明字符串。

- `read_inbox(name)`
  1. 收件箱文件不存在返回 `[]`；
  2. 逐行读取，跳过空行；
  3. 每行解析 JSON；解析失败时构造一条来自 `system` 的解析错误消息；
  4. **读取后清空文件**（`write_text("")`），相当于"收件箱被取走"；
  5. 返回消息列表。

- `broadcast(sender, content, teammates)`
  - 遍历 `teammates`，跳过发送者自己，逐个 `send(..., msg_type="broadcast")`；
  - 返回发送数量。

### 4.3 全局实例

```python
BUS = MessageBus(INBOX_DIR)
```

```mermaid
sequenceDiagram
    participant L as lead 主循环
    participant B as BUS (MessageBus)
    participant F as .team/inbox/worker1.jsonl
    participant W as worker1 线程
    L->>B: send("lead", "worker1", "任务内容")
    B->>F: append JSON line
    Note over F: 文件追加一行<br/>{type,from,content,timestamp}
    W->>B: read_inbox("worker1")
    B->>F: 读取全部行
    B->>F: write_text("") 清空
    B-->>W: 返回消息列表
    W->>W: 追加为 user 消息 `<inbox>...</inbox>`
```

> 队列语义：读取即清空，没有已读回执；多个读取者/追加者并发时存在竞态可能（教学实现未加文件锁）。

---

## 5. TeammateManager 团队管理

### 5.1 初始化

- 创建 `.team` 与 `.team/inbox` 目录；
- `config_path = .team/config.json`；
- `_load_config()`：文件不存在或 JSON 解析失败返回默认结构：

```json
{"team_name": "default", "members": []}
```

- `threads: dict[str, threading.Thread]` 记录成员名到线程；
- `lock = threading.Lock()` 保护配置读写与 threads 访问；
- `_mark_stale_members_offline()`：启动时把配置中状态为 `idle/working` 的成员改成 `offline`（因为上次进程的线程已不存在）。

成员记录结构：

```json
{"name": "worker1", "role": "代码审查员", "status": "working"}
```

### 5.2 `spawn(name, role, prompt)`

这是主 Agent 创建/唤醒队友的入口：

1. `name` 去空格；`role` 为空时默认 `"teammate"`；空名字返回错误；
2. 加锁查找成员：
   - 成员已存在且 `threads[name]` 存活：
     - 通过 `BUS.send("lead", name, prompt)` 把新任务投递到其收件箱；
     - 更新 `role/status="working"`，保存配置；
     - 返回"已在队中，新任务已放入收件箱"。
     - 注意：已存在线程的 system prompt/role 是创建线程时捕获的，继续改 role 不会重建线程。
   - 成员已存在但线程不在/已死亡：
     - 更新 `role/status="working"`，保存配置；
     - 后面按"重新启动线程"处理。
   - 成员不存在：
     - 追加 `{name, role, status:"working"}` 并保存。
3. 释放锁后创建 `threading.Thread(target=self._teammate_loop, args=(name, role, prompt), daemon=True)`，存入 `threads[name]` 并 `start()`；
   - 新线程直接把 `prompt` 作为第一条 user 消息放入自己的 `messages`；
   - 旧线程存活的情况下，上面的 `BUS.send` 负责把新任务送到 inbox，新线程多传的 prompt 不会重复处理。
4. 返回启动/唤醒结果字符串。

```mermaid
flowchart TD
    A["spawn(name, role, prompt)"] --> B{"name 为空 ?"}
    B -->|"是"| Z["返回错误"]
    B -->|"否"| C["加锁查找成员"]
    C --> D{"成员存在且线程存活 ?"}
    D -->|"是"| E["BUS.send lead -> name prompt<br/>更新 role/status=working<br/>保存配置"]
    E --> F["返回 已在队中/新任务入收件箱"]
    D -->|"否"| G{"成员已存在但无线程 ?"}
    G -->|"是"| H["更新 role/status=working<br/>保存配置"]
    G -->|"否"| I["追加新成员<br/>status=working 保存"]
    H --> J["释放锁，创建守护线程<br/>_teammate_loop(name, role, prompt)"]
    I --> J
    J --> K["threads[name]=thread; start()"]
    K --> L["返回 已招募/已重启"]
```

### 5.3 队友循环 `_teammate_loop(name, role, prompt)`

队友线程的完整生命周期：

1. 构造队友系统提示词：
   - 你是常驻队友，名字 `name`，角色 `role`，工作目录；
   - 不是一次性子 Agent；
   - 可以使用 `send_message` 和 `read_inbox`；
   - 完成任务后向 `lead` 报告；
   - 收到 `shutdown_request` 时回复 `shutdown_response` 并退出。
2. `tools = _teammate_tools()`：7 个基础工具 + `send_message` + `read_inbox`；
3. `messages = [{"role": "user", "content": prompt}]`；
4. `has_work = True`；
5. 无限循环 `while True`：
   - `inbox = BUS.read_inbox(name)`（读取并清空收件箱）；
   - 遍历 inbox 消息：
     - 若 `type == "shutdown_request"`：发送 `shutdown_response` 给发送者（缺省 `lead`），`_set_status(name, "shutdown")`，线程 `return` 结束；
     - 其他类型：追加一条 user 消息 `"\n<inbox>\n" + json.dumps(msg) + "\n</inbox>"`，`has_work = True`；
   - 若 `not has_work`：设置状态 `idle`，`time.sleep(1)`，继续轮询；
   - 设置状态 `working`；
   - 内层最多 20 轮模型调用：
     - 尝试 `client.messages.create(max_tokens=4000, system, tools, messages)`；
     - 异常：向 lead 发送错误消息，状态改 `idle`，`has_work=False`，跳出内层；
     - 正常：追加 assistant 原始内容到 `messages`；
     - `stop_reason != "tool_use"`：取最终文本（默认空串），非空则 `BUS.send(name, "lead", final)` 报告；打印回到空闲；状态 `idle`；`has_work=False`；跳出内层；
     - `stop_reason == "tool_use"`：逐个执行工具（`_exec`），打印输出前 160 字符；结果作为 tool_result user 消息追加到 `messages`；
   - 如果 20 轮用尽仍未结束：`for...else` 分支向 lead 发送达到上限的消息，状态 `idle`，`has_work=False`；
6. 注意 `messages` 在多次任务之间**不重置**，队友保留之前的工作上下文；也没有压缩。

```mermaid
flowchart TD
    A["线程启动 _teammate_loop(name, role, prompt)"] --> B["构建 system prompt<br/>tools = 7基础 + send_message + read_inbox<br/>messages = [user prompt]<br/>has_work = True"]
    B --> C["无限循环"]
    C --> D["inbox = BUS.read_inbox(name) 清空收件箱"]
    D --> E{"遍历消息"}
    E -->|"shutdown_request"| F["BUS.send shutdown_response 给 from/lead<br/>status=shutdown"]
    F --> Z["线程 return 结束"]
    E -->|"其他类型"| G["messages.append user `<inbox>json</inbox>`<br/>has_work = True"]
    G --> H{"has_work ?"}
    E -->|"无消息"| H
    H -->|"False"| I["status=idle<br/>sleep(1)"]
    I --> C
    H -->|"True"| J["status=working"]
    J --> K["内层最多 20 轮"]
    K --> L["client.messages.create(max_tokens=4000)"]
    L --> M{"异常 ?"}
    M -->|"是"| N["BUS.send 给 lead 错误信息<br/>status=idle; has_work=False; 跳出内层"]
    N --> C
    M -->|"否"| O["messages.append(assistant content)"]
    O --> P{"stop_reason != tool_use ?"}
    P -->|"是"| Q["取最终文本<br/>非空则 BUS.send 给 lead<br/>status=idle; has_work=False; 跳出内层"]
    Q --> C
    P -->|"否"| R["遍历 tool_use 执行 _exec<br/>追加 tool_result 到 messages"]
    R --> S{"轮数 < 20 ?"}
    S -->|"是"| L
    S -->|"否"| T["for-else: 通知 lead 达到 20 轮上限<br/>status=idle; has_work=False"]
    T --> C
```

### 5.4 队友工具执行 `_exec(sender, tool_name, args)`

- 工具名在 `_TOOL_SCHEMAS` 中（7 个基础工具）：
  - 调用 `execute_basic_tool(SimpleNamespace(name=tool_name, input=args), prefix=f"队友({sender})·")`；
- `send_message`：调用 `BUS.send(sender, args["to"], args["content"], args.get("msg_type", "message"))`；
- `read_inbox`：返回 `json.dumps(BUS.read_inbox(sender))`，**注意这会清空该队友自己的收件箱**；
- 其他：返回 `未知队友工具: ...` 错误字符串。

### 5.5 其它查询方法

- `list_all()`：加锁读取配置，返回团队名 + 每个成员 `name(role): status`；提示 `offline` 成员需要重新 spawn 才能处理收件箱；没有成员时返回提示文本；
- `member_names()`：加锁返回成员名列表，供 `broadcast` 使用。

> 本文件没有 MCP 相关代码；`list_mcp_servers` 等要到 step11 才出现。

---

## 6. 主 Agent 侧集成

### 6.1 新增系统提示词规则

在 step09 规则基础上新增：

- 规则 7：长期项目/持续协作的任务，用团队工具招募队友、发消息、广播；
- 规则 8：区分一次性 `dispatch_subagent` 与常驻 `spawn_teammate`；
- "Agent Team" 说明段落：
  - 可用工具：`spawn_teammate`、`list_teammates`、`send_message`、`read_inbox`、`broadcast`；
  - 状态含义：`working` 正在执行、`idle` 线程存活可接新任务、`offline` 配置存在但线程不存在需要重新 spawn、`shutdown` 已退出；
  - 固定团队用于持续协作，一次性探索优先使用 `dispatch_subagent`。

### 6.2 主 Agent 新增工具 schema

| 工具 | 参数 | 说明 |
|------|------|------|
| `spawn_teammate` | `name`、`role`、`prompt`（均必填） | 创建/唤醒常驻队友并派首任务 |
| `list_teammates` | 无 | 查看成员及状态 |
| `send_message` | `to`、`content`、`msg_type`（enum） | 主 Agent 以 `lead` 身份给指定队友发消息 |
| `read_inbox` | 无 | 主 Agent 读取 `lead` 收件箱（取出后清空） |
| `broadcast` | `content` | 以 `lead` 身份向所有其他成员广播 |

主 Agent 仍保留 step09 的 `run_command`、`web_fetch`、`load_skill`、`update_todos`、`dispatch_subagent`。主 Agent 仍没有直接暴露 `read_file/write_file/glob/grep`。

### 6.3 主循环斜杠命令

外层读取输入使用 `try/except` 捕获 `EOFError` 和 `KeyboardInterrupt` 退出。输入会做 `strip()` 并转小写判断：

- `q` / `quit` / `exit`：退出；
- `/team`：打印 `TEAM.list_all()`；
- `/inbox`：打印 `json.dumps(BUS.read_inbox("lead"), ensure_ascii=False, indent=2)` 并继续。

其他普通输入作为用户消息追加到 `history` 和 `history.jsonl`。

### 6.4 主循环工具分发

内层循环与 step09 相同：`max_tokens=20000`，最终回答时若 `TODOS` 未完成则追加提醒并 `continue`。工具调用时拆分 `dispatch_blocks` 和 `other_blocks`：

- `other_blocks` 顺序执行：
  - `run_command` / `web_fetch` / `load_skill` → `execute_basic_tool`
  - `update_todos` → `update_todos`
  - `spawn_teammate` → `TEAM.spawn(name, role, prompt)`
  - `list_teammates` → `TEAM.list_all()`
  - `send_message` → `BUS.send("lead", to, content, msg_type)`
  - `read_inbox` → `json.dumps(BUS.read_inbox("lead"), ensure_ascii=False, indent=2)`
  - `broadcast` → `BUS.broadcast("lead", content, TEAM.member_names())`
  - 其他 → 未知工具错误
- `dispatch_blocks`（`dispatch_subagent`）仍走 step09 的并发/顺序执行和结果汇总；
- 所有结果按原始 `tool_blocks` 顺序打包成 user `tool_result` 消息，追加到 `history` 和 `history.jsonl`。

```mermaid
flowchart TD
    A["主模型返回 tool_use blocks"] --> B["拆分 blocks"]
    B --> C["dispatch_blocks: dispatch_subagent<br/>ThreadPool 并发 / 顺序"]
    B --> D["other_blocks: 顺序执行"]
    D --> D1["run_command / web_fetch / load_skill"]
    D --> D2["update_todos"]
    D --> D3["spawn_teammate -> TEAM.spawn"]
    D --> D4["list_teammates -> TEAM.list_all"]
    D --> D5["send_message -> BUS.send lead"]
    D --> D6["read_inbox -> BUS.read_inbox lead"]
    D --> D7["broadcast -> BUS.broadcast lead"]
    C --> E["results_map by tool_use_id"]
    D1 --> E
    D2 --> E
    D3 --> E
    D4 --> E
    D5 --> E
    D6 --> E
    D7 --> E
    E --> F["按原始顺序组装 tool_result user 消息<br/>追加 history 和 history.jsonl"]
```

### 6.5 主 Agent 读取队友汇报的方式

队友执行完任务后会 `BUS.send(name, "lead", final)` 写入 `.team/inbox/lead.jsonl`，但主循环**不会自动把 lead 收件箱注入模型的 context**。主 Agent 只有两种方式看到汇报：

1. 模型主动调用 `read_inbox` 工具（取出即清空 `lead` 收件箱）；
2. 用户输入 `/inbox` 命令打印队列内容（同样会取出清空）。

因此实际交互中，需要提示主 Agent "查看队友回禀"，或用户手动 `/inbox`。

---

## 7. 状态机与配置持久化

```mermaid
stateDiagram-v2
    [*] --> working: spawn 新队友 / 收到任务
    working --> idle: 完成本轮并发送报告
    idle --> working: 收件箱收到新消息
    idle --> shutdown: 收到 shutdown_request
    working --> shutdown: 处理到 shutdown_request
    working --> offline: 进程退出后下次启动被标记
    idle --> offline: 进程退出后下次启动被标记
    offline --> working: 再次 spawn 创建新线程
    shutdown --> working: 再次 spawn 创建新线程
```

- `.team/config.json` 持久化成员名、角色、状态；
- Python 线程不会持久化：进程退出后线程消失，重启时 `_mark_stale_members_offline()` 把 `working/idle` 记录改为 `offline`；
- 若 `offline` 成员收件箱里有消息，需要再次 `spawn_teammate` 启动新线程后才会被读取（新线程创建时传入的 prompt 直接进入 messages，然后轮询 inbox）。
- 没有自动清理旧成员/收件箱文件的逻辑。

---

## 8. 设计要点与潜在边界

1. **每个队友一个线程**：受 Python 线程与 API 速率限制，成员数量应受控；没有并发上限。
2. **消息文件无锁**：`MessageBus.send()` 追加 JSON 行、`read_inbox()` 读取后清空，多线程同时读写同一收件箱理论上存在竞态；需要生产使用时应加文件锁或改为队列服务。
3. **队列读取即清空**：如果消息被取走但后续处理失败，消息不会回到队列；没有 ACK/重试机制。
4. **队友上下文累积不压缩**：同一队友跨多个任务继续追加 `messages`，没有 `compact_history`；长期运行会越来越长。
5. **线程内异常处理**：模型调用异常会通知 lead 并回到 `idle`；工具执行异常若在 `_exec` 内未被捕获可能终止该队友线程（线程变为不可用，需要再次 spawn）。
6. **lead 收件箱不自动注入**：必须在对话中调用 `read_inbox` 或 `/inbox`，否则队友报告只是写入了文件。
7. **shutdown 流程**：没有主动的 `/shutdown` 命令，只有队友消息循环收到 `shutdown_request` 才退出；用户可用其他工具添加该消息或通过测试触发。
8. **记忆系统**：本文件沿用 step08 的只读记忆注入 + `history.jsonl` 追加，没有自动压缩/更新。

---

## 9. 运行前置与命令

- `.env`：`ANTHROPIC_API_KEY`（可选 `ANTHROPIC_BASE_URL`）、`ANTHROPIC_MODEL`；
- 项目根目录 `.team/` 会自动创建；
- 运行中常用交互：

```text
/team    查看团队成员
/inbox   查看并清空 lead 收件箱
q/quit/exit  退出
```

- 在项目根目录运行：

```bash
python build-agent-example/code/step10_agent_team.py
```

---

## 10. 小结

step10 在单次子 Agent 之外提供了"长期团队"：

- `TeammateManager` 管理成员配置、线程生命周期与状态迁移；
- `MessageBus` 用 JSONL 收件箱实现 lead 与队友、队友之间的消息传递；
- 队友拥有独立上下文，可反复接收任务并持续使用基础工具；
- 主 Agent 通过 5 个团队工具组建、查看、派活和广播，同时保留一次性的 `dispatch_subagent`。

## 输入/输出示例

### 示例 1：向队友发送消息

```python
BUS.send("lead", "worker1", "请核对 step09 的并发逻辑", "message")
```

写入 `.team/inbox/worker1.jsonl` 的一行（示意）：

```json
{"type": "message", "from": "lead", "content": "请核对 step09 的并发逻辑", "timestamp": 1797338185.123}
```

返回值：`已送达 worker1 的 inbox：message`。

队友 `read_inbox("worker1")` 取到消息后清空该文件，并把消息作为 user 内容追加到自己的 `messages`：

```text
<inbox>
{"type": "message", "from": "lead", "content": "请核对 step09 的并发逻辑", "timestamp": 1797338185.123}
</inbox>
```

### 示例 2：spawn 队友的两种结果

首次创建：

```text
已召入/唤回队友 'worker1'（职司：coder），队友线程已启动
```

成员已存在且线程存活时再次 `spawn`（新任务进入 inbox）：

```text
'worker1' 已在队中，已把新差事送入 inbox
```

（对应 `TeammateManager.spawn`，`613-643`；线程存活判断在 `622-628`。）

### 示例 3：队友完成并回禀

队友模型最终输出后执行：

```python
BUS.send(name, "lead", final.strip())
```

终端打印类似 `[队友 worker1 空闲]: 本轮 3 次调用后回到 idle`，并把自身状态设为 `idle`。

主端 `/inbox` 输出（读取并清空 lead 收件箱）：

```json
[
  {
    "type": "message",
    "from": "worker1",
    "content": "step09 并发派单结果已核对，未发现漏项。",
    "timestamp": 1797338190.456
  }
]
```

### 示例 4：`/team` 输出

```text
Team: default
  - worker1（coder）：idle
  - worker2（reviewer）：offline（需重新 spawn 才会处理 inbox）
```

状态含义与 `list_all()` 实现对应（`759-768`）。

---

## 端到端数据流示例：输入 → 中间产物 → 输出

**场景**：用户说"请招募一个审查员，检查 step09 的并发派单逻辑"。

| 阶段 | 中间产物/输出 | 示例 |
|------|---------------|------|
| 主输入 | `history` 新增 user 消息；`history.jsonl` 追加 | `history = [user("请招募一个审查员，检查 step09 的并发派单逻辑")]` |
| 主模型第 1 次响应 | 发出 `spawn_teammate` 工具调用 | `tool_use {"name":"spawn_teammate","input":{"name":"reviewer","role":"代码审查员","prompt":"检查 step09 的并发派单逻辑"}}` |
| `TEAM.spawn`（中间产物） | 写入 `.team/config.json`；启动守护线程 | `config.members` 新增 `{"name":"reviewer","role":"代码审查员","status":"working"}`；`threads["reviewer"]` 指向后台线程 |
| 队友线程初始化（中间产物） | 独立 `messages`、system prompt、tools | `messages = [user("检查 step09 的并发派单逻辑")]`；tools = 7 基础 + `send_message` + `read_inbox` |
| 主模型收到 tool_result | `spawn` 返回文本写入主 `history` | `"已召入/唤回队友 'reviewer'……"`（示意）作为 user `tool_result` |
| 队友内部循环（中间产物） | 队友模型调用 `read_file`/`grep` 等；结果只追加到队友 `messages`；最终文本通过 `BUS.send("reviewer","lead", final)` 发送 | 终端打印队友工作日志；`.team/inbox/lead.jsonl` 新增一行 `{"type":"message","from":"reviewer","content":"并发派单结果已核对……","timestamp":...}` |
| 队友结束本轮 | 状态改为 `idle`，`has_work=False`，继续每秒轮询自己的 inbox | `.team/config.json` 中 reviewer 状态变为 `idle` |
| 主 Agent 查看回禀（中间产物） | 模型调用 `read_inbox` 或用户输入 `/inbox`；读取后清空 `lead.jsonl` | `tool_result` 为消息 JSON 数组 `[{"type":"message","from":"reviewer",...}]`；`lead.jsonl` 变为空文件 |
| 主模型最终回答 | 综合回禀答复用户 | `"奉天承运皇帝诏曰：审查员回禀……"` |
| 持久化产物 | `.team/config.json` + `.team/inbox/*.jsonl` + `memory/history.jsonl` | 进程退出后线程消失；下次启动配置里的 `working/idle` 会被标为 `offline` |

**完整轨迹**：

```text
输入: 你: 请招募一个审查员，检查 step09 并发派单逻辑
中间 主 history: [user(...)]
中间 主模型: tool_use spawn_teammate(name="reviewer", role="代码审查员", prompt="检查 step09 ...")
落盘 .team/config.json: members += reviewer(status=working)
中间 线程启动: _teammate_loop("reviewer", ...)
中间 队友 messages: [user("检查 step09 ...")]
中间 队友模型: tool_use read_file/grep/... -> 仅追加到队友 messages
中间 队友最终文本: "并发派单结果已核对……"
落盘 .team/inbox/lead.jsonl: 追加 {"type":"message","from":"reviewer","content":"并发派单结果已核对……"}
中间 队友状态: idle
主模型/用户: 调用 read_inbox 或输入 /inbox
中间 tool_result: [{"type":"message","from":"reviewer",...}]；lead.jsonl 被清空
输出: 主模型最终回答
```

## 已知缺陷核对（静态检查）

本次已按源码行号核对（未运行脚本）：

- `MessageBus.send` 追加文件、`read_inbox` 读取后 `write_text("")` 清空（`510-546`），没有文件锁/ACK；
- `spawn` 对已存在且存活线程只投递 inbox，不会更新线程捕获的 system prompt/role（`613-643`）；
- 队友 `_teammate_loop` 的 `messages` 跨任务保留且不压缩（`655-714`）；
- lead 收件箱只在模型调用 `read_inbox` 工具或用户输入 `/inbox` 时读取（`1046-1047`、`971-974`）。

> 说明：本文基于源码静态分析编写，未实际运行脚本验证。
