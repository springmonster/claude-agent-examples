# `step11_mcp.py` 详细解释

> 导航：上一版 [step10_agent_team.explained.md](./step10_agent_team.explained.md)｜下一版 [step12_hooks.explained.md](./step12_hooks.explained.md)｜总览 [CODE_EXPLAINED.md](./CODE_EXPLAINED.md)

## 源码锚点

| 内容 | 行号 |
|------|------|
| 路径常量（含 `MCP_CONFIG_PATH`） | `31-38` |
| 基础工具 / `execute_basic_tool` | `236-374` |
| `_mcp_tool_name` / `_result_to_text` | `377-392` |
| `MCPClient`（list_tools / call_tool） | `395-426` |
| `MCPConfig` / `load_mcp_clients` | `429-471` |
| 全局注册表 / `list_mcp_servers` / `build_tool_schemas` | `474-509` |
| 子 Agent 规格与 `run_subagent` | `515-647` |
| `MessageBus` / `TeammateManager` | `649-933`（队友工具在 `866-914`） |
| 主系统提示词 / `TOOLS` | `935-1114` |
| MCP 启动加载 | `1116-1117` |
| 主循环 / `/mcp` / MCP 调用分支 | `1123-1260`（`/mcp` 在 `1141`，调用分支在 `1199` 起） |

## 一句话定位

在 step10（Agent 团队）基础上接入 **MCP（Model Context Protocol）外部工具**：启动时读取项目根目录 `mcp_servers.json`，通过 stdio 模式连接 MCP Server，把服务器提供的工具动态转成 Anthropic 工具 schema 注入主 Agent；主 Agent 可以直接调用 `mcp_{server}_{tool}` 工具。

---

## 1. 这个文件解决了什么问题

前面所有工具（命令、网页、技能、文件读写等）都是写在本文件里的 Python 函数，能力边界固定。如果想让 Agent 使用外部现成服务（例如时间查询服务 `mcp_server_time.py`、数据库、第三方 API），按以前的方式就要不断改代码。

step11 给出通用扩展机制：

- 配置文件 `mcp_servers.json` 描述要启动哪些 MCP Server（命令、参数、环境变量、是否启用）；
- 启动时自动拉起每个 Server，通过 MCP 协议 `initialize` + `list_tools` 获取工具清单；
- 给每个工具生成统一前缀名 `mcp_{server_name}_{tool_name}`，缓存其参数 schema；
- 每次模型调用 `tool_use` 时，同步包装器启动一个 stdio 会话执行 `call_tool`，把返回内容转成字符串，作为 `tool_result` 交给模型；
- 主 Agent 系统提示词说明 MCP 工具命名规则；用户可用 `/mcp` 手动查看服务器与工具清单。

---

## 2. 与 step10 的差异

| 能力 | step10 | step11 |
|------|--------|--------|
| 常驻团队 / 子 Agent / TodoList / 记忆 | ✅ | ✅ 保留 |
| 外部工具协议 | ❌ | ✅ MCP stdio |
| 配置文件 | 无 | `mcp_servers.json` |
| 动态工具发现 | ❌ | `load_mcp_clients` + `build_tool_schemas` |
| 主 Agent 工具路由 | 固定工具名 | 增加 `mcp_*` 路由与 `mcp_server_time` 示例 |
| 斜杠命令 | `/team`、`/inbox` | 新增 `/mcp` |
| hooks | ❌ | ❌ |
| 记忆压缩 | ❌ | ❌ |

---

## 3. 整体架构

```mermaid
flowchart TB
    subgraph Startup["启动阶段（主进程）"]
        A["读取 .env / MODEL"] --> B["准备基础 TOOLS（含团队、派单等）"]
        B --> C["MCPConfig 读取 mcp_servers.json"]
        C --> D["load_mcp_clients: 逐服务器启动 stdio MCP Server"]
        D --> E["ClientSession.initialize()<br/>list_tools() 获取工具清单"]
        E --> F["注册 MCP_TOOL_MAP[tool_name]=(client, tool)"]
        F --> G["build_tool_schemas(TOOLS)<br/>把 MCP 工具 schema 追加到主 TOOLS"]
    end

    subgraph Runtime["运行阶段"]
        H["主循环 model request"] --> I["模型返回 tool_use"]
        I --> J{"工具名分类"}
        J -->|"内置基础工具 / 团队 / Todo / dispatch"| K["原有分发逻辑"]
        J -->|"mcp_* 在 MCP_TOOL_MAP 中"| L["MCPClient.call_tool(tool.name, input)"]
        L --> M["asyncio.run(_acall_tool)"]
        M --> N["新开 stdio MCP Server 子进程<br/>ClientSession.initialize + call_tool"]
        N --> O["结果 block 转文本"]
        O --> P["tool_result 回到主 history"]
        K --> P
        P --> H
    end

    G --> H
```

注意：startup 中的 MCP Server 进程只在**发现工具/调用工具时**临时存在；调用结束后会话关闭。教学实现的 `MCPClient` 没有保持持久连接。

---

## 4. 配置文件与常量

### 4.1 路径

```python
MCP_CONFIG_PATH = PROJECT_ROOT / "mcp_servers.json"
MCP_CLIENTS = {}     # server 名 -> MCPClient
MCP_TOOL_MAP = {}    # 暴露给模型的工具全名 -> (MCPClient, tool 定义)
```

### 4.2 `mcp_servers.json` 示例（项目中实际内容）

```json
{
  "servers": {
    "time": {
      "enabled": true,
      "command": ".venv/bin/python",
      "args": ["build-agent-example/mcp_server_time.py"]
    }
  }
}
```

- `enabled` 缺省为 `true`，显式 `false` 时跳过该服务器；
- `command` 必填，缺失跳过；
- `args` 默认 `[]`；
- `env` 可选：如果配置了，会与当前进程环境变量合并（`{**os.environ, **env}`），否则传 `None` 使用默认继承环境。

配置由 `MCPConfig` 类解析，`get_params(name)` 返回 `mcp.StdioServerParameters(command, args, env)` 或 `None`。

---

## 5. MCP 核心实现

### 5.1 工具名规范化 `_mcp_tool_name(server_name, mcp_name)`

- 对 MCP 工具原始名做清洗：非 `[a-zA-Z0-9_-]` 字符替换为 `_`；
- 拼成 `f"mcp_{server_name}_{sanitized}"`；
- 例如服务器 `time` 的工具 `get_current_time` → `mcp_time_get_current_time`；
- 注意 `server_name` 本身未做正则清洗（配置名通常约定为安全字符）。
- 模型侧看到的名字带前缀，实际调用时传回 MCP Server 的是原始 `tool.name`。

### 5.2 `MCPClient` 类

负责一个 MCP Server 的连接封装，使用 `mcp` 官方 Python SDK：

```python
class MCPClient:
    def __init__(self, name, params): ...
    async def _alist_tools(self): ...
    async def _acall_tool(self, name, arguments): ...
    def list_tools(self): ...
    def call_tool(self, name, arguments): ...
    def stop(self): ...
```

内部流程：

- `_alist_tools()`：
  1. `async with stdio_client(self.params) as (read, write):`
  2. `async with ClientSession(read, write) as session:`
  3. `await session.initialize()`
  4. `result = await session.list_tools()`
  5. 返回 `list(result.tools)`
- `_acall_tool(name, arguments)`：
  1. 同样新开 `stdio_client` + `ClientSession`；
  2. `initialize()`；
  3. `result = await session.call_tool(name, arguments or {})`；
  4. 用 `_result_to_text(result)` 转成字符串返回。
- 同步方法 `list_tools()` / `call_tool()` 通过 `asyncio.run(...)` 包装；
  - `list_tools()` 第一次调用后将结果缓存在 `self._tools`，后续返回副本；
  - `call_tool()` 每次调用都新起 Server 子进程和会话，结束后进程退出；
  - `stop()` 是空实现（没有持久连接需要关闭）。
- 每次调用都启动子进程的方式适合演示，但有开销；跨调用不保留 Server 端内存状态（除非 Server 自己写外部持久化）。
- `asyncio.run` 在已运行事件循环的线程里不能调用；本脚本在同步主流程/线程池中使用没问题。

```mermaid
sequenceDiagram
    participant M as 主 Agent 循环
    participant C as MCPClient
    participant A as asyncio.run
    participant P as MCP Server 子进程 (stdio)
    participant S as ClientSession
    M->>C: list_tools()
    C->>A: run(_alist_tools)
    A->>P: stdio_client 启动子进程
    A->>S: ClientSession.initialize()
    S->>P: initialize
    A->>S: list_tools()
    S->>P: tools/list
    P-->>S: 工具清单
    S-->>C: 缓存 _tools
    M->>C: call_tool(tool.name, arguments)
    C->>A: run(_acall_tool)
    A->>P: 新开子进程 + initialize
    A->>S: call_tool(name, arguments or {})
    S->>P: tools/call
    P-->>S: CallToolResult
    S-->>C: result
    C-->>M: _result_to_text 字符串
    Note over P: 会话结束后子进程退出
```

### 5.3 结果转换 `_result_to_text(result)`

`CallToolResult.content` 可能包含多种 block：

- 遍历每个 block；
- 若支持 `model_dump()` 就转 dict，否则保留原对象；
- `type == "text"` 取 `text`；其他类型用 `json.dumps` 序列化；
- 用换行拼接所有片段，如果为空返回 `"(empty MCP result)"`。

### 5.4 启动时加载 `load_mcp_clients(registry, config_path)`

1. 读取 `MCPConfig(config_path)`；
2. 对所有 servers 按名称排序遍历；
3. `get_params(name)` 返回 `None`（未启用/缺 command）则跳过；
4. 为每个服务器创建 `MCPClient(name, params)`；
5. 调用 `tools = mcp_client.list_tools()` 启动 Server 并发现工具；
6. 对每个 `tool` 生成 `tool_name = _mcp_tool_name(name, tool.name)`；
7. 写入 `registry[tool_name] = (mcp_client, tool)`，并把 client 存入 `clients[name]`；
8. 打印连接结果与工具数量；
9. 某个 Server 启动/发现失败：打印警告并跳过该 Server，不中断主程序；
10. 返回 `clients`。

### 5.5 工具 schema 合并 `build_tool_schemas(base_tools)`

- 复制一份基础工具列表；
- 遍历 `MCP_TOOL_MAP` 中的 `(tool_name, (client, tool))`：
  - `name = tool_name`
  - `description = tool.description or 默认描述`
  - `input_schema = tool.inputSchema or {"type": "object", "properties": {}}`
- 追加到工具列表并返回；
- 结果直接作为 `client.messages.create(tools=TOOLS, ...)` 的工具定义。

### 5.6 查询与展示 `list_mcp_servers(server=None)`

- 无参数：列出所有已连接服务器；
- 有 `server` 参数：只展示指定服务器，未连接返回提示；
- 每个服务器输出 `## 服务器名`，下面列出：
  - 暴露给模型的工具全名 `mcp_...`
  - MCP 原始工具名
  - 工具描述
- 供 `/mcp` 命令和（代码里存在的）`list_mcp_servers` 工具分支调用。

---

## 6. 主 Agent 集成

### 6.1 系统提示词

在 step10 提示词基础上新增「MCP 外部工具」章节：

- 工具名带 `mcp_` 前缀，命名格式为 `mcp_{server_name}_{tool_name}`；
- 不确定有哪些外部工具时可调用 `list_mcp_servers` 查询；
- 实际工具定义由 `build_tool_schemas()` 动态追加给模型。

### 6.2 主 Agent 工具集合

基础 `TOOLS` 在 step10 基础上保持：

- `run_command`、`web_fetch`、`load_skill`
- `update_todos`
- `dispatch_subagent`
- `spawn_teammate`、`list_teammates`、`send_message`、`read_inbox`、`broadcast`

启动后：

```python
MCP_CLIENTS = load_mcp_clients(MCP_TOOL_MAP, MCP_CONFIG_PATH)
TOOLS = build_tool_schemas(TOOLS)
```

即把发现的 `mcp_*` 工具附加进去。

**代码观察（已知不一致之处）：**

- 主 Agent 的 `TOOLS` 列表里**没有** `list_mcp_servers` 的 schema，但系统提示词提到它，主循环也实现了 `block.name == "list_mcp_servers"` 的分支；也就是说模型无法通过工具调用触发它，但用户输入 `/mcp` 可以正常工作；
- 队友工具集合中加入了 `list_mcp_servers` 的 schema，但队友 `_exec()` 没有处理该工具名的分支，调用会得到"未知队友工具"。

### 6.3 主循环新增部分

外层命令：

- `/team`：打印 `TEAM.list_all()`；
- `/inbox`：打印并清空 lead 收件箱 JSON；
- `/mcp`：打印 `list_mcp_servers()`；
- `q/quit/exit` 退出。

内层工具分发（`other_blocks` 顺序执行）：

- `run_command` / `web_fetch` / `load_skill` → `execute_basic_tool`
- `list_mcp_servers` → `list_mcp_servers(block.input.get("server"))`
- `block.name in MCP_TOOL_MAP` → 取出 `(mcp_client, tool)`，调用 `mcp_client.call_tool(tool.name, block.input)`，结果放入 `results_map[block.id]`
- `update_todos` → `update_todos(...)`
- `spawn_teammate` → `TEAM.spawn(...)`
- `list_teammates` → `TEAM.list_all()`
- `send_message` → `BUS.send("lead", ...)`
- `read_inbox` → `json.dumps(BUS.read_inbox("lead"), ...)`
- `broadcast` → `BUS.broadcast("lead", content, TEAM.member_names())`
- 其他 → 未知工具错误

`dispatch_subagent` 仍先拆分出来并发/顺序执行；所有结果按原始 `tool_use` 顺序打包成 tool_result user 消息。

```mermaid
flowchart TD
    A["主模型返回 tool_use blocks"] --> B{"block.name 分类"}
    B -->|"run_command / web_fetch / load_skill"| C["execute_basic_tool"]
    B -->|"update_todos"| D["update_todos"]
    B -->|"spawn_teammate / list_teammates / send_message / read_inbox / broadcast"| E["TEAM / BUS 团队操作"]
    B -->|"list_mcp_servers"| F["list_mcp_servers 文本"]
    B -->|"在 MCP_TOOL_MAP 中（mcp_*）"| G["MCPClient.call_tool(原始工具名, input)"]
    B -->|"dispatch_subagent（预拆分）"| H["run_subagent，可并发"]
    B -->|"其他"| I["未知工具错误"]
    C --> J["按原始 tool_use 顺序组装 tool_result"]
    D --> J
    E --> J
    F --> J
    G --> J
    H --> J
    I --> J
    J --> K["追加到主 history 和 history.jsonl"]
```

### 6.4 子 Agent 与团队对 MCP 的可见性

- **子 Agent 不可用 MCP**：`run_subagent()` 只给子 Agent 传 `_TOOL_SCHEMAS` 中白名单工具；`execute_basic_tool()` 也没有 MCP 分支；
- **队友不可用动态 MCP 工具**：`_teammate_tools()` 只包含 7 个基础工具 + `send_message` + `read_inbox`（以及上面提到的悬空 `list_mcp_servers` schema），没有追加 `build_tool_schemas()` 的结果；队友 `_exec()` 也不处理 `mcp_*` 工具；
- 因此 MCP 工具只有**主 Agent**能调用。如果子 Agent/队友需要外部服务，当前只能由主 Agent 自己调用或把结果转述给它们。

---

## 7. 完整主流程

```mermaid
flowchart TD
    subgraph Begin["启动"]
        A["读取 .env、初始化 client"] --> B["构建基础 TOOLS"]
        B --> C["load_mcp_clients 读取 mcp_servers.json<br/>启动 MCP Server、发现工具、注册 MCP_TOOL_MAP"]
        C --> D["TOOLS = build_tool_schemas(TOOLS)"]
        D --> E["打印 Step11 + 已连接服务器"]
    end

    E --> F["外层循环：读取用户输入"]
    F --> G{"斜杠命令 / 退出 ?"}
    G -->|"q/quit/exit"| Z["结束"]
    G -->|"/team /inbox /mcp"| H["执行对应查询并 continue"]
    H --> F
    G -->|"普通输入"| I["追加 user 消息 history + history.jsonl"]
    I --> J["内层：调用主模型 max_tokens=20000"]
    J --> K["追加 assistant 内容 history + history.jsonl"]
    K --> L{"stop_reason == tool_use ?"}
    L -->|"否"| M["打印最终文本<br/>检查 TODOS，未完成则追加提醒继续"]
    M --> F
    L -->|"是"| N["拆分 dispatch blocks 与 other blocks"]
    N --> O["other blocks: execute_basic_tool / update_todos / TEAM/BUS / MCP 调用"]
    N --> P["dispatch blocks: run_subagent 并发或顺序"]
    O --> Q["按原始顺序组装 tool_results 并追加 history"]
    P --> Q
    Q --> J
```

---

## 8. 设计要点与潜在边界

1. **每次 MCP 调用都启动新进程**：`MCPClient.call_tool` 内使用全新 `stdio_client` 会话；有进程启动开销，不能依赖 Server 端会话内状态；如果 Server 工具很重，应改成常驻连接池。
2. **MCP Server 异常隔离**：启动阶段单个 Server 失败只打印警告并跳过，不影响其他 Server 与主程序。
3. **工具名冲突**：理论上不同 MCP Server 工具名经清洗后可能冲突（`a-b` vs `a_b`），后注册会覆盖前一个；本示例只有 `time` 服务器。
4. **`env` 合并**：配置中的 `env` 与当前环境合并，便于传递 Server 所需变量，但也把全部父进程环境暴露给子进程。
5. **安全边界**：启动的 MCP Server 是任意本地命令（来自 `mcp_servers.json`），等同于任意代码执行；仅应使用可信配置。
6. **MCP 调用阻塞主循环**：同步 `asyncio.run` 在工具执行线程中阻塞等待 Server 返回；若 Server 很慢会拖慢主循环响应。
7. **schema 不一致**：见 6.2，`list_mcp_servers` 主 Agent schema 缺失、队友处理缺失，是此版本已知小缺口。
8. **未包含 hooks 与记忆压缩**：这些在 step12 才引入 hooks；step08 起就没有自动压缩。

---

## 9. 运行前置与命令

- `.env`：`ANTHROPIC_API_KEY`（可选 `ANTHROPIC_BASE_URL`）、`ANTHROPIC_MODEL`；
- 安装依赖：`anthropic`、`python-dotenv`、`mcp`；
- 项目根目录存在 `mcp_servers.json`，其中 `command` 指向实际的 Python 解释器（示例是 `.venv/bin/python`，需确保相对项目根目录可用）；
- 启动时会拉起 `build-agent-example/mcp_server_time.py` 获取时间工具；
- 在项目根目录运行：

```bash
python build-agent-example/code/step11_mcp.py
```

- 运行中可输入 `/mcp` 查看 MCP 服务器及工具列表。

---

## 10. 小结

step11 为 Agent 打开外部工具生态：

- 通过 `mcp_servers.json` 声明式配置外部 MCP Server；
- 启动时动态发现工具并映射为 `mcp_{server}_{tool}`，自动合并进主 Agent 的工具定义；
- 调用时同步包装异步 MCP SDK，使用 stdio 会话执行 `tools/call`，把复杂结果转成文本喂回模型；
- 保留 step10 的团队、子 Agent、TodoList 和记忆注入，但 MCP 目前只对主 Agent 开放。

## 输入/输出示例

### 示例 1：发现时间工具

`mcp_servers.json` 配置：

```json
{
  "servers": {
    "time": {
      "enabled": true,
      "command": ".venv/bin/python",
      "args": ["build-agent-example/mcp_server_time.py"]
    }
  }
}
```

启动过程（`1116-1117`，`load_mcp_clients` 在 `453-471`）：

1. `MCPConfig` 解析配置；
2. 启动 `.venv/bin/python build-agent-example/mcp_server_time.py`；
3. `MCPClient.list_tools()` 获取工具清单；
4. 若 Server 提供 `get_current_time`，注册名为：

```text
mcp_time_get_current_time
```

5. 终端打印类似：

```text
[MCP] 已连接 'time'，提供 1 个工具
```

6. `build_tool_schemas(TOOLS)` 把 `mcp_time_get_current_time` 的 `input_schema` 追加到主 Agent 工具列表。

### 示例 2：调用 MCP 工具

模型返回 `tool_use`：

```json
{
  "name": "mcp_time_get_current_time",
  "input": {}
}
```

主循环检测 `block.name in MCP_TOOL_MAP`，取回 `(client, tool)` 并通过 `client.call_tool(tool.name, inp)` 调用真实 MCP 工具名 `get_current_time`；结果经 `_result_to_text()` 压平成字符串放入 `tool_result`。若 Server 返回无内容，则结果文本为 `(empty MCP result)`。

### 示例 3：`/mcp` 输出

```text
## time
- `mcp_time_get_current_time` (get_current_time): 获取当前时间
```

### 示例 4：Server 启动失败

```text
[warning] MCP server 'time' 启动失败：<异常信息>
```

该 Server 被跳过，不影响其他 Server 启动和主循环继续运行（`469-470`）。

---

## 端到端数据流示例：输入 → 中间产物 → 输出

**场景**：用户问"现在几点了？"，项目配置了 `mcp_servers.json` 中的 `time` 服务器。

| 阶段 | 中间产物/输出 | 示例 |
|------|---------------|------|
| 启动输入 | 读取 `mcp_servers.json` | `{"servers":{"time":{"enabled":true,"command":".venv/bin/python","args":["build-agent-example/mcp_server_time.py"]}}}` |
| 启动中间产物 1 | `MCPConfig.get_params("time")` + 启动 stdio 子进程 + `ClientSession.initialize()` | 标准输入/输出管道连接 MCP Server 子进程 |
| 启动中间产物 2 | `MCPClient.list_tools()` 返回工具定义；`load_mcp_clients()` 注册 | 假设 Server 提供工具 `get_current_time`；`MCP_TOOL_MAP["mcp_time_get_current_time"] = (mcp_client, tool)`；`MCP_CLIENTS["time"] = mcp_client` |
| 启动中间产物 3 | `build_tool_schemas(TOOLS)` 把 MCP 工具 schema 追加到主工具列表 | `TOOLS` 末尾新增 `{"name":"mcp_time_get_current_time","description":"...","input_schema":{...}}`；终端打印 `[MCP] 已连接 'time'，提供 1 个工具`（示意） |
| 输入 | 用户消息进入 `history` | `你: 现在几点了？` → `history = [user("现在几点了？")]` |
| 主模型请求 | `messages=history`、`tools=TOOLS`（含 MCP schema）、`max_tokens=20000` | — |
| 主模型响应（中间产物） | tool_use 使用暴露给模型的带前缀名称 | `{"type":"tool_use","id":"toolu_01","name":"mcp_time_get_current_time","input":{}}` |
| 主循环路由（中间产物） | 检测到 `block.name in MCP_TOOL_MAP`，取出 `(client, tool)` | 原始工具名为 `get_current_time`；调用 `client.call_tool("get_current_time", {})` |
| MCP 调用内部（中间产物） | `asyncio.run(_acall_tool)` 启动新的 Server 子进程 + `initialize()` + `call_tool()` | 子进程执行 `build-agent-example/mcp_server_time.py`，通过 stdio 返回 `CallToolResult` |
| 结果转换 | `_result_to_text(result)` | `TextContent(text="2026-12-15 14:30:00")` → `"2026-12-15 14:30:00"` |
| 主 `history` 新增 | tool_result user 消息 | `history` 追加 `user([{"type":"tool_result","tool_use_id":"toolu_01","content":"2026-12-15 14:30:00"}])` |
| 主模型第 2 次响应 | 综合工具结果回答 | `"奉天承运皇帝诏曰：启禀皇上，此刻是 2026-12-15 14:30……"` |
| 输出/持久化 | 终端打印；子进程随会话结束退出；无 MCP 状态落盘 | `/mcp` 可随时打印 `## time` 与工具清单；`history.jsonl` 追加主消息 |

**完整轨迹**：

```text
启动输入: mcp_servers.json -> time -> .venv/bin/python build-agent-example/mcp_server_time.py
启动中间: list_tools -> get_current_time
启动注册: MCP_TOOL_MAP["mcp_time_get_current_time"] = (client, tool)
启动输出: TOOLS 追加 schema; [MCP] 已连接 'time'...
输入: 你: 现在几点了？
中间 history: [user("现在几点了？")]
中间 主模型: tool_use mcp_time_get_current_time(input={})
中间 路由: MCP_TOOL_MAP -> tool.name="get_current_time"
中间 MCP: asyncio.run(stdio_client + ClientSession.initialize + call_tool)
中间 工具结果: _result_to_text -> "2026-12-15 14:30:00"
中间 history: [user, assistant(tool_use), user(tool_result)]
输出: 主模型最终回答 "奉天承运皇帝诏曰：……"
```

## 已知缺陷核对（静态检查，未运行）

已按源码行号核对 step11 中的不一致点：

1. **主 Agent 缺少 `list_mcp_servers` 工具 schema**
   - 主 `TOOLS` 定义在 `1000-1114`，其中没有 `list_mcp_servers`；
   - 系统提示词在 `998` 行仍提示"不确定时可调用 `list_mcp_servers`"；
   - 主循环在 `1199-1200` 有对应执行分支；
   - 用户输入 `/mcp` 在 `1141-1144` 可直接工作。
   - 结论：模型无法通过 API 工具定义发现/调用 `list_mcp_servers`，但 `/mcp` 可用。
2. **队友有 schema 但无执行分支**
   - `_teammate_tools()` 在 `876-914` 中加入了 `list_mcp_servers` schema（`882` 行）；
   - `_exec()` 在 `866-874` 只处理 `_TOOL_SCHEMAS`、`send_message`、`read_inbox`，因此队友调用 `list_mcp_servers` 会得到未知工具错误；且队友工具列表没有动态 MCP 工具。
3. **子 Agent 不可用 MCP**
   - `run_subagent`（`596-647`）仅使用 `_TOOL_SCHEMAS` 白名单；`execute_basic_tool`（`236-374`）没有 MCP 分支。
4. **每次 call_tool 都新开子进程**
   - `MCPClient.call_tool` → `asyncio.run(_acall_tool)` → `stdio_client` 新会话（`410-423`），`stop()` 为空实现（`425-426`）。

> 说明：本文基于源码静态分析编写，未实际运行脚本验证；具体 MCP Server 行为取决于 `mcp_server_time.py` 与安装的 `mcp` 包版本。
