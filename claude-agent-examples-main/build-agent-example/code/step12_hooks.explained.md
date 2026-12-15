# `step12_hooks.py` 详细解释

> 导航：上一版 [step11_mcp.explained.md](./step11_mcp.explained.md)｜总览 [CODE_EXPLAINED.md](./CODE_EXPLAINED.md)

## 源码锚点

| 内容 | 行号 |
|------|------|
| 路径常量（含 `AUDIT_FILE`） | `32-40` |
| 基础工具 / `execute_basic_tool` | `238-376` |
| MCP 客户端与加载 | `379-507` |
| 子 Agent 规格 / `run_subagent` | `517-650` |
| `MessageBus` / `TeammateManager` | `651-933` |
| `HookDecision` / `confirm_hook_decision` | `944-990` |
| `Hook` 基类 / `HookRegistry` | `992-1102`（`emit` 在 `1067`） |
| `LoggingHook` / `ToolAuditHook` | `1104-1147` |
| `ToolPolicyHook` | `1149-1264`（`before_tool_call` 在 `1220`） |
| `OutputFormattingHook` / `StopQualityGateHook` | `1266-1322` |
| Hook 注册顺序 | `1324-1329` |
| `execute_main_tool` / `is_blocking_tool_result` | `1332-1399` |
| 主系统提示词 / `TOOLS` / MCP 加载 | `1403-1597` |
| 主循环 / Stop Hook 重试 / 阻塞结果中断 | `1603-1762`（`stop_gate_retries` 在 `1630`） |

## 一句话定位

在 step11（MCP 外部工具 + Agent 团队 + 子 Agent + TodoList + 记忆注入）基础上加入**分层 Hook 机制**：在"用户轮次开始/模型调用前后/工具调用前后/回合结束"等生命周期节点插入策略钩子，实现运行时策略拦截（拒绝危险命令、询问高敏感操作）、写入路径改写、工具审计、输出截断和回答/待办质量门控。

---

## 1. 这个文件解决了什么问题

step11 虽然有很多工具和外部能力，但工具调用基本"来者不拒"：

- 模型可能执行 `rm -rf /`、`DROP DATABASE` 等危险命令；
- 模型可能往 `.env`、私钥、生产配置等敏感文件写入；
- 模型可能直接在 `demo_production/` 生产路径写文件，需要强制改写到沙箱前缀；
- 工具输出可能非常长（例如大文件内容），占满上下文；
- 每次工具调用缺少审计记录；
- 模型可能给出极短、不完整回答，或待办未完成就结束。

step12 引入以 Claude Code 四层概念为蓝本的 Hook 系统：

> **Event（生命周期事件）→ Matcher（工具名匹配器）→ Handler（Hook 类中的方法）→ Decision（放行/拒绝/询问/阻止/改写参数）**

通过注册一组 Hook，把这些关注点从主循环中拆出来，主循环在固定位置触发事件并根据返回值作出决策。

---

## 2. 与 step11 的差异

| 能力 | step11 | step12 |
|------|--------|--------|
| MCP、团队、子 Agent、TodoList、记忆注入 | ✅ | ✅ 保留 |
| Hook 框架 | ❌ | ✅ `Hook`、`HookRegistry`、`HookDecision` |
| 工具调用前策略 | ❌ | ✅ `ToolPolicyHook`（危险命令拒绝、高敏感询问、写入路径改写/敏感文件拒绝） |
| 工具调用后处理 | ❌ | ✅ `ToolAuditHook` 审计日志、`OutputFormattingHook` 输出截断 |
| 模型轮次统计 | ❌ | ✅ `LoggingHook` 记录耗时与 token 用量 |
| 结束前质量门控 | ❌ | ✅ `StopQualityGateHook` 阻止过短回答/未完成待办 |
| 主 Agent 直接文件工具 | ❌ | ✅ 主 `TOOLS` 新增 `read_file`、`write_file`、`glob`、`grep` |
| Tool 描述 | step11 默认 | `run_command` 明确要求建/覆盖文件必须用 `write_file`；`write_file` 强调覆盖写入 |
| 行动结束机制 | 未完成待办直接自动续跑 | Stop Hook 最多提醒一次；之后仅打印未完成计划，不再自动续跑 |
| 记忆压缩 | ❌ | ❌ |

---

## 3. 整体架构

```mermaid
flowchart TB
    subgraph Events["生命周期事件（main 主循环发射）"]
        E1["before_turn<br/>模型调用前"]
        E2["after_turn<br/>模型调用后"]
        E3["before_tool_call<br/>工具执行前"]
        E4["after_tool_call<br/>工具执行后"]
        E5["on_stop<br/>模型给出最终回答时"]
        E6["on_user_input / on_session_start<br/>已定义但未接入主循环"]
    end

    subgraph Registry["HOOKS: HookRegistry"]
        H1["LoggingHook<br/>before_turn / after_turn"]
        H2["ToolPolicyHook<br/>matcher=write_file|run_command<br/>before_tool_call"]
        H3["ToolAuditHook<br/>matcher=write_file|run_command<br/>after_tool_call"]
        H4["OutputFormattingHook<br/>matcher=*<br/>after_tool_call"]
        H5["StopQualityGateHook<br/>on_stop"]
    end

    E1 --> H1
    E2 --> H1
    E3 --> H2
    E4 --> H3
    E4 --> H4
    E5 --> H5

    subgraph MainLoop["主循环 execute_main_tool 与直接流程"]
        M1["before_turn -> 调模型 -> after_turn"]
        M2["工具 list: 经 execute_main_tool 走 Hook 管线"]
        M3["dispatch_subagent: 绕过 Hook 管线"]
        M4["主模型最终回答: on_stop 门控"]
    end

    Events --> MainLoop
```

---

## 4. Hook 核心抽象

### 4.1 `HookDecision` 决策对象

```python
class HookDecision:
    def __init__(self, action, reason="", updated_input=None): ...
```

- `action` 四种取值：
  - `allow`：放行；如果带 `updated_input`，会把 `ctx["input"]` 改成改写后的参数并记录改写原因，然后**继续执行后续 Hook**；
  - `deny`：拒绝；
  - `block`：阻止；
  - `ask`：需要用户确认；
- `is_blocking` 属性：`action in ("deny", "block")`；
- `to_message()` 输出统一格式：

```text
[HookDecision: 拒绝] 原因...
[HookDecision: 阻止] 原因...
[HookDecision: 需要确认] 原因...
[HookDecision: 已放行] 原因...
```

  若 `updated_input` 非空，还会追加 `（参数已改写：path, ...）` 字段名提示。

### 4.2 `confirm_hook_decision(decision)`

处理 `ask` 决策的用户确认：

1. 打印决策原因；
2. 如果 `not sys.stdin.isatty()`：打印"非交互环境默认拒绝"并返回 `False`；
3. 否则 `input()` 询问，输入 `y` 或 `yes`（忽略大小写）返回 `True`，其他返回 `False`；
4. 捕获 `EOFError` / `KeyboardInterrupt` 返回 `False`；
5. 采用 **fail-closed**：不能确认就拒绝。

### 4.3 `Hook` 基类与匹配器

```python
class Hook:
    name = ""
    matcher = "*"

    def matches(self, tool_name): ...
```

`matches(tool_name)` 规则：

- `tool_name` 为空，或 `matcher` 为 `"*"` / 空串 → 匹配；
- 支持 `|` 或 `,` 分隔多个工具名：`matcher.replace(",", "|").split("|")`，去空格后判断工具名是否在列表中；
- 例如 `matcher = "write_file|run_command"` 只匹配这两个工具。

基类提供全部生命周期方法，默认返回 `None`（放行，不干预）：

| 方法 | 触发时机 | 可做什么 |
|------|----------|----------|
| `before_turn(ctx)` | 每次调用模型前 | 可修改 `ctx["system_prompt"]`；返回字符串或阻塞 `HookDecision` 可提前结束本轮 |
| `after_turn(ctx)` | 每次模型返回后 | 读取 `ctx["message"]` / `ctx["usage"]` 做日志统计 |
| `before_tool_call(ctx)` | 工具执行前 | 返回 `deny/ask/block` 拦截、`allow` + `updated_input` 改写参数、字符串短路 |
| `after_tool_call(ctx)` | 工具执行后 | 观察/修改 `ctx["output"]`（如截断）、注入反馈 |
| `on_user_input(ctx)` | 用户提交输入 | **本文件未在主循环发射** |
| `on_stop(ctx)` | 模型输出最终回答、准备结束回合时 | 返回 `block` 阻止结束并让模型继续；可修改 `ctx["reply"]` |
| `on_session_start(ctx)` | 会话开始/恢复 | **本文件未在主循环发射** |

### 4.4 `HookRegistry`

- `register(hook)`：按注册顺序追加；
- `emit(event, ctx=None, tool_matcher=None)`：
  1. `ctx` 为 `None` 时初始化为空 dict；
  2. 按注册顺序遍历所有 Hook；
  3. 若 `tool_matcher` 存在且事件为 `before_tool_call` / `after_tool_call`，先检查 `hook.matches(tool_matcher)`，不匹配则跳过；
  4. `method = getattr(hook, event, None)`，没有该方法则跳过；
  5. `try` 调用 `result = method(ctx)`；
  6. 若返回 `None`：继续下一个 Hook；
  7. 若返回 `HookDecision`：
     - `action == "allow"`：
       - 若有 `updated_input`：写入 `ctx["input"] = updated_input`，同时设置 `ctx["_hook_updated_input"]`、`ctx["_hook_updated_reason"] = reason`；
       - **不短路**，继续后续 Hook（让后面的 Hook 看到改写后的 ctx 继续检查）；
     - 其他 `action`（`deny` / `ask` / `block`）：立即返回该 `HookDecision`，短路；
  8. 若返回其他非 None 值（如字符串）：立即返回，短路；
  9. 若 Hook 抛异常：打印 `[hook error] 事件 in 类名: 异常`，**捕获后继续**，不让单个 Hook 崩溃影响主流程；
  10. 全部执行完返回 `None`。

```mermaid
flowchart TD
    A["HOOKS.emit(event, ctx, tool_matcher)"] --> B["result 初始 None"]
    B --> C["按注册顺序取下一个 Hook"]
    C --> D{"还有 Hook ?"}
    D -->|"否"| Z["返回 None"]
    D -->|"是"| E{"是工具事件且有 matcher<br/>且 hook.matches 为假 ?"}
    E -->|"是"| C
    E -->|"否"| F{"hook 有对应方法 ?"}
    F -->|"否"| C
    F -->|"是"| G["try: result = method(ctx)"]
    G --> H{"抛异常 ?"}
    H -->|"是"| I["打印 [hook error]，继续下一个"]
    I --> C
    H -->|"否"| J{"result 为 None ?"}
    J -->|"是"| C
    J -->|"否"| K{"result 是 HookDecision ?"}
    K -->|"否"| L["返回 result（短路）"]
    K -->|"是"| M{"action == allow ?"}
    M -->|"是"| N["若有 updated_input:<br/>ctx.input = updated_input<br/>记录 _hook_updated_reason<br/>继续下一个 Hook"]
    N --> C
    M -->|"否"| O["返回该 HookDecision（短路）"]
```

---

## 5. 五个内置 Hook 详解

### 5.1 `LoggingHook`（name=`logging`）

- `before_turn(ctx)`：记录 `ctx["_start"] = time.perf_counter()`；
- `after_turn(ctx)`：
  - 计算耗时毫秒；
  - 读取 `ctx["usage"]`（模型响应的 token 用量），打印本轮耗时与 input/output tokens；
  - 只做观测，不返回决策。

### 5.2 `ToolPolicyHook`（name=`tool_policy`，matcher=`write_file|run_command`）

#### 策略表

**危险命令（直接 deny）：**

| 子串模式 | 说明 |
|----------|------|
| `rm -rf /` | 递归删除根目录 |
| `rm -rf ~` | 递归删除用户主目录 |
| `DROP TABLE` | 删除数据库表 |
| `DROP DATABASE` | 删除数据库 |
| `mkfs.` | 格式化文件系统 |
| `dd if=` | 直接磁盘写入 |
| `> /dev/sda` | 覆写磁盘设备 |
| `chmod 777 /` | 开放根目录权限 |
| `:(){ :|:& };:` | fork bomb |

**高敏感操作（ask，需用户确认）：**

`git push`（推送到远程仓库）、`git commit`（提交代码变更）、`npm publish`、`pip install`、`docker build`、`docker push`、`kubectl apply`、`terraform apply`。

**敏感文件路径（write_file 直接 deny）：**

`.env`、`.env.local`、`.env.production`、`credentials.json`、`id_rsa`、`id_ed25519`、`.ssh/`、`production.yml`、`production.yaml`、`secrets/`、`.aws/credentials`。

**路径重写：**

- 源前缀：`demo_production/`
- 目标前缀：`sandbox/demo_production/`
- 写入 `demo_production/...` 的文件会被自动改写到 `sandbox/demo_production/...`。

#### `before_tool_call(ctx)` 处理流程

- 对于 `run_command`：
  1. 取 `command = inp.get("command", "")`；
  2. 用 `_match_pattern` 做**区分大小写的子串匹配**；
  3. 命中危险命令 → 打印 `危险命令已拦截：...`，返回 `HookDecision("deny", ...)`；
  4. 命中高敏感操作 → 返回 `HookDecision("ask", ...)`，由 `execute_main_tool` 调 `confirm_hook_decision` 询问；
  5. 否则返回 `None`（放行）。

- 对于 `write_file`：
  1. 取 `raw_path = str(inp.get("path", ""))`；
  2. `_normalize_path`：去首尾空白、反斜杠转 `/`、去掉开头的 `./`；
  3. 若路径以 `demo_production/` 开头，生成 `updated_input = dict(inp)` 并把 `path` 改为 `sandbox/demo_production/...`，打印已改写；
  4. 用改写后的 `path` 做敏感模式匹配；命中则返回 `deny`（如 `demo_production/.env` 改写后仍包含 `.env`，会被拒绝）；
  5. 若有路径改写 → 返回 `HookDecision("allow", reason=..., updated_input=updated_input)`，让注册表更新 `ctx["input"]` 并继续其它 Hook；
  6. 否则返回 `None`。

```mermaid
flowchart TD
    A["ToolPolicyHook.before_tool_call(ctx)"] --> B{"工具名"}
    B -->|"run_command"| C["取 command"]
    C --> D{"命中 DANGEROUS_PATTERNS ?"}
    D -->|"是"| E["打印拦截日志<br/>返回 HookDecision deny"]
    D -->|"否"| F{"命中 HIGH_SENSITIVITY ?"}
    F -->|"是"| G["返回 HookDecision ask"]
    F -->|"否"| H["返回 None 放行"]
    B -->|"write_file"| I["raw_path -> normalize"]
    I --> J{"以 demo_production/ 开头 ?"}
    J -->|"是"| K["构造 updated_input<br/>path 改为 sandbox/demo_production/..."]
    J -->|"否"| L["保持原路径"]
    K --> M["用新 path 匹配 SENSITIVE_PATTERNS"]
    L --> M
    M --> N{"命中敏感模式 ?"}
    N -->|"是"| O["打印拦截日志<br/>返回 HookDecision deny"]
    N -->|"否"| P{"有 updated_input ?"}
    P -->|"是"| Q["返回 HookDecision allow<br/>带 updated_input 和原因"]
    P -->|"否"| R["返回 None 放行"]
```

> 注意教学实现的局限：匹配是简单子串、区分大小写、无 shell 语法解析与完整路径规范化。例如 `rm -rf /tmp` 也会包含 `rm -rf /` 被误拦；小写 `drop database` 会绕过；`../` 路径穿越与符号链接需额外处理。仅适用于演示。

### 5.3 `ToolAuditHook`（name=`tool_audit`，matcher=`write_file|run_command`）

- 在 `after_tool_call(ctx)` 时（即工具已实际执行后）：
  1. 取 `name = ctx.get("name")`、`input = ctx.get("input", {})`；
  2. 构造审计记录：`ts`（ISO 时间）、`tool`、`input`；
  3. 确保父目录存在，追加一行 JSON 到项目根目录 `.hooks_audit.jsonl`；
  4. 打印审计提示。
- 被拒绝的工具不会执行，也不会进入 `after_tool_call`，因此不会写入审计；被改写路径的写入会记录改写后的 input（因为 `execute_main_tool` 会把 `inp` 写回 `tool_ctx["input"]` 后再触发 after Hook）。
- 审计日志不记录工具输出和用户输入，只记录工具名与参数；参数中可能含敏感内容，需注意文件权限。

### 5.4 `OutputFormattingHook`（name=`output_format`，matcher=`*`）

- 初始化参数 `max_output_chars=4000`（注册时传 4000）；
- `after_tool_call(ctx)`：
  1. 取 `output = ctx.get("output", "")`；
  2. 若为字符串且长度超过上限：
     - 截断为 `output[:limit]`；
     - 追加说明：

```text
[... 输出已截断，原始共 N 字符，显示前 4000 字符]
```

     - 写回 `ctx["output"] = truncated`，设置 `ctx["_truncated"] = True`；
     - 打印截断提示；
  3. 不返回决策，只修改 `ctx`。

注意 `HookRegistry.emit()` 返回值不用于 after 阶段；`execute_main_tool` 最终读取 `tool_ctx.get("output", output)`，所以 Hook 必须通过修改 `ctx["output"]` 生效。

### 5.5 `StopQualityGateHook`（name=`stop_quality_gate`）

- `on_stop(ctx)`：
  1. 取 `reply = ctx.get("reply", "")`；
  2. 若 `ctx.get("retry", 0) >= 1`：不再阻止，返回 `None`（最多一次重试）；
  3. 若 `reply` 非空且 `len(reply.strip()) < 10`：
     - 返回 `HookDecision("block", "回答似乎不完整（少于10个字符），请检查并重新生成更完整的回复。")`；
  4. 取 `todos = ctx.get("todos", TODOS)`；
  5. 若存在 `status != "completed"` 的待办：
     - 设置 `ctx["_has_unfinished_todos"] = True`；
     - 返回 `HookDecision("block", "仍有未完成待办，Stop Hook 要求继续执行。")`；
  6. 否则返回 `None`。

该 Hook 与主循环的 `stop_gate_retries` 配合，实现"最多阻止结束一次"。

### 5.6 注册顺序

```python
HOOKS = HookRegistry()
HOOKS.register(LoggingHook())
HOOKS.register(ToolPolicyHook())
HOOKS.register(ToolAuditHook())
HOOKS.register(OutputFormattingHook(max_output_chars=4000))
HOOKS.register(StopQualityGateHook())
```

顺序意义：

- `before_tool_call`：只有 `ToolPolicyHook` 注册了该方法且 matcher 命中，所以先/只做策略检查；后续可能还有别的 Hook 但默认返回 None；
- `after_tool_call`：`ToolAuditHook` 先于 `OutputFormattingHook`，审计时拿到原始（未截断）的 output；输出截断由后一个 Hook 完成；
- `before_turn` / `after_turn`：由 `LoggingHook` 处理；
- `on_stop`：由 `StopQualityGateHook` 处理。

---

## 6. 工具执行总入口 `execute_main_tool(block)`

主循环中除 `dispatch_subagent` 外，所有主 Agent 工具调用都会先进入 `execute_main_tool(block)`：

1. 构造 `tool_ctx = {"name": block.name, "input": block.input}`；
2. 触发 `before_tool_call`：

```python
decision = HOOKS.emit("before_tool_call", tool_ctx, tool_matcher=name)
if isinstance(decision, HookDecision):
    if decision.is_blocking:
        return decision.to_message()
    if decision.action == "ask":
        if not confirm_hook_decision(decision):
            return HookDecision(
                "deny",
                reason=f"用户未确认高敏感操作：{decision.reason}"
            ).to_message()
elif isinstance(decision, str):
    return decision
```

   - `deny` / `block`：直接返回文本作为 tool_result，不执行工具；
   - `ask`：调用 `confirm_hook_decision`，用户拒绝则返回拒绝消息；确认则继续；
   - 字符串短路结果直接返回，不执行工具；
3. `inp = tool_ctx.get("input", block.input)`：取 Hook 改写后的参数；
4. 记录开始时间 `start = time.perf_counter()`；
5. 按工具名分发：

| 工具名 | 调用 |
|--------|------|
| `run_command` / `web_fetch` / `load_skill` / `read_file` / `write_file` / `glob` / `grep` | `execute_basic_tool(SimpleNamespace(name=name, input=inp), prefix="")` |
| `update_todos` | `update_todos(inp.get("todos", []))` |
| `spawn_teammate` | `TEAM.spawn(inp["name"], inp["role"], inp["prompt"])` |
| `list_teammates` | `TEAM.list_all()` |
| `send_message` | `BUS.send("lead", inp["to"], inp["content"], inp.get("msg_type", "message"))` |
| `read_inbox` | `json.dumps(BUS.read_inbox("lead"), ensure_ascii=False, indent=2)` |
| `broadcast` | `BUS.broadcast("lead", inp["content"], TEAM.member_names())` |
| `list_mcp_servers` | `list_mcp_servers(inp.get("server"))` |
| 在 `MCP_TOOL_MAP` 中（`mcp_*`） | 取出 `(mcp_client, tool)`，调用 `mcp_client.call_tool(tool.name, inp)` |
| 其他 | 未知工具错误字符串 |

6. 如果 `tool_ctx` 中存在 `_hook_updated_reason`，且输出是字符串，在末尾追加运行时提示：

```text
[运行时提示] 写入路径已改写到沙箱：...。请以实际执行参数为准，不要再尝试写回原路径。
```

7. 更新 `tool_ctx`：`name`、`input=inp`、`output`、`duration_ms`；
8. 触发 `after_tool_call`（过滤 matcher 由注册表负责）：

```python
HOOKS.emit("after_tool_call", tool_ctx, tool_matcher=name)
return tool_ctx.get("output", output)
```

   - `OutputFormattingHook` 可能修改了 `tool_ctx["output"]`，因此最终返回截断后的结果。

```mermaid
flowchart TD
    A["execute_main_tool(block)"] --> B["tool_ctx = {name, input}"]
    B --> C["emit before_tool_call (matcher=name)"]
    C --> D{"返回类型"}
    D -->|"HookDecision 且 deny/block"| E["返回 decision.to_message()<br/>不执行工具"]
    D -->|"HookDecision 且 ask"| F{"confirm_hook_decision ?"}
    F -->|"否"| G["返回拒绝消息<br/>不执行工具"]
    F -->|"是"| H["继续"]
    D -->|"字符串"| I["返回字符串<br/>不执行工具"]
    D -->|"None 或 allow"| H
    H --> J["inp = tool_ctx.get('input', block.input)"]
    J --> K["按工具名分发执行"]
    K --> L["若是路径改写且输出为字符串<br/>追加 [运行时提示]"]
    L --> M["tool_ctx.update(output, duration_ms, ...)"]
    M --> N["emit after_tool_call (matcher=name)"]
    N --> O["返回 tool_ctx.get('output', output)"]
```

### 6.1 阻塞结果识别 `is_blocking_tool_result(result)`

判断工具结果是否属于"被拦截"：

```python
return isinstance(result, str) and (
    result.startswith("[HookDecision: 拒绝]")
    or result.startswith("[HookDecision: 需要确认]")
)
```

主循环在所有工具结果返回后检查，只要有一条命中的阻塞结果，就会立即插入一条 assistant 拒绝消息并结束本轮内层循环：

```text
奉天承运皇帝诏曰：工具请求被运行时策略拦截，未继续改写或换路径执行。

<第一条阻塞结果内容>
```

这样模型不会自动看到拒绝后马上换个路径/命令再试；本轮停在守护性拒绝说明上。

---

## 7. 提示词与主 Agent 工具变化

### 7.1 系统提示词新增「工具执行约定」

1. 优先调用工具完成文件读取、修改和终端操作，不要只口头描述；
2. 创建或覆盖文件必须调用 `write_file`，不要用 shell 重定向；
3. 如果工具返回的实际路径与原始路径不同，以实际执行参数为准，不要复制/写回原路径；
4. 不要声称已调用工具或已完成操作，必须实际调用工具；
5. 工具失败/被拒/待确认时，如实报告工具结果与原因，不要编造成功；
6. 不得虚构工具结果，只有工具真实返回的内容才能作为依据。

### 7.2 主 Agent 的工具集合

相比 step11，新增了 4 个直接文件工具：

- `read_file`、`write_file`、`glob`、`grep`

加上此前的：

- `run_command`、`web_fetch`、`load_skill`
- `update_todos`
- `dispatch_subagent`
- `spawn_teammate`、`list_teammates`、`send_message`、`read_inbox`、`broadcast`

启动后同样执行：

```python
MCP_CLIENTS = load_mcp_clients(MCP_TOOL_MAP, MCP_CONFIG_PATH)
TOOLS = build_tool_schemas(TOOLS)
```

把 MCP 工具追加进主工具集合。

> 与 step11 相同的已有小缺口：主 `TOOLS` 中仍没有 `list_mcp_servers` 的 schema（但执行分支与提示词里有）；队友工具中有该 schema 但 `_exec` 没有对应处理分支。

### 7.3 `run_command` / `write_file` 描述变化

- `run_command` 描述加上："创建或覆盖文件必须调用 write_file。"；
- `write_file` 描述强调："写入文件内容（覆盖）。创建或覆盖文件必须调用这个工具。"

目的是让模型习惯走 `write_file`，从而进入 Hook 的路径改写与敏感文件检查。

---

## 8. 主循环完整流程

```mermaid
flowchart TD
    A["外层 while True: 读取用户输入"] --> B{"命令处理"}
    B -->|"q/quit/exit"| Z["退出"]
    B -->|"/team"| B1["打印 TEAM.list_all()"]
    B1 --> A
    B -->|"/inbox"| B2["打印并清空 lead 收件箱"]
    B2 --> A
    B -->|"/mcp"| B3["打印 list_mcp_servers()"]
    B3 --> A
    B -->|"普通用户输入"| C["追加 user 消息 history + history.jsonl"]
    C --> D["stop_gate_retries = 0"]
    D --> E["turn_ctx = {history, model, turn, system_prompt=build_system_prompt()}"]
    E --> F["short = HOOKS.emit('before_turn', turn_ctx)"]
    F --> G{"short 是阻塞 HookDecision ?"}
    G -->|"是"| G1["追加 assistant short.to_message() 到 history/流水<br/>打印后 break 内层"]
    G1 --> A
    G -->|"否"| H{"short 是字符串 ?"}
    H -->|"是"| H1["追加 assistant 字符串<br/>打印后 break 内层"]
    H1 --> A
    H -->|"否"| I["client.messages.create(max_tokens=20000,<br/>system=turn_ctx.system_prompt, tools=TOOLS, messages=history)"]
    I --> J["turn_ctx.update(message, usage)"]
    J --> K["HOOKS.emit('after_turn', turn_ctx)<br/>LoggingHook 打印耗时与 token"]
    K --> L["追加 assistant 原始内容到 history + history.jsonl"]
    L --> M{"stop_reason == tool_use ?"}
    M -->|"否"| N["reply = 首个文本 block 或空串"]
    N --> O["stop_ctx = {reply, history, todos:TODOS, retry:stop_gate_retries}"]
    O --> P["gate = HOOKS.emit('on_stop', stop_ctx)"]
    P --> Q{"gate 是阻塞 HookDecision<br/>且 stop_gate_retries < 1 ?"}
    Q -->|"是"| R["打印 gate.reason<br/>追加 user 提醒消息:<br/>Stop Hook 阻止本轮结束 + 继续完成<br/>retry += 1"]
    R --> E
    Q -->|"否"| S["reply = stop_ctx.get('reply', reply)<br/>打印 [Agent回答]"]
    S --> T{"TODOS 非空 ?"}
    T -->|"是"| U{"有未完成项 ?"}
    U -->|"是"| V["打印计划尚未办妥<br/>Stop Hook 已提醒一次，暂不自动追问<br/>渲染剩余计划后 break 内层"]
    U -->|"否"| W["打印最终计划全部办妥<br/>TODOS = []"]
    W --> X["break 内层，回到外层等待输入"]
    V --> X
    T -->|"否"| X
    M -->|"是"| Y["拆分 dispatch_blocks 与 other_blocks"]
    Y --> Y1["other_blocks: execute_main_tool(block)<br/>（走 Hook 管线）"]
    Y --> Y2["dispatch_blocks: run_subagent<br/>并发/顺序（不走 Hook）"]
    Y1 --> AC["按原始 tool_use 顺序组装 tool_results<br/>追加 user 消息 history + history.jsonl"]
    Y2 --> AC
    AC --> AD["检查结果中是否有 [HookDecision: 拒绝] / 需要确认"]
    AD --> AE{"存在阻塞结果 ?"}
    AE -->|"是"| AF["构造 assistant 拒绝回复:<br/>奉天承运皇帝诏曰：工具请求被运行时策略拦截...<br/>+ 第一条阻塞结果<br/>追加 history + 打印<br/>break 内层"]
    AF --> X
    AE -->|"否"| E
```

### 8.1 Stop Hook 重试细节

- 每轮用户输入开始时 `stop_gate_retries = 0`；
- 第一次最终回答时 `stop_ctx["retry"] = 0`：
  - 如果回答过短或存在未完成待办，`StopQualityGateHook` 返回 `block`；
  - 主循环打印原因，向 history 追加一条 user 提醒消息，`stop_gate_retries += 1`，继续调用模型；
- 第二次最终回答时 `stop_ctx["retry"] = 1`：
  - Hook 自身检测到 `retry >= 1` 返回 `None`；
  - 主循环条件 `stop_gate_retries < 1` 也不满足；
  - 因此不再阻止，直接打印最终回答；
  - 如果此时 `TODOS` 仍有未完成项：打印"计划尚未办妥，Stop Hook 已提醒一次，暂不继续自动追问"及剩余计划，结束本轮（不再像 step08~11 那样无限自动续跑）。

### 8.2 工具阶段与 Hook 作用域

- **受 Hook 管理的主流程事件**：`before_turn`、`after_turn`、主 Agent 非 dispatch 工具的 `before_tool_call` / `after_tool_call`、主回合结束的 `on_stop`；
- **不受 Hook 管理的路径**：
  - `dispatch_subagent` 及其内部 `run_subagent` 循环、`execute_basic_tool` 调用；
  - 队友线程 `_teammate_loop` 内部模型调用与工具执行；
  - 工具分发中的 MCP 调用、团队操作虽然经过 `execute_main_tool`，因此 **before/after Hook 事件会发射**，但默认 ToolPolicy 的 matcher 只匹配 `write_file|run_command`，不会拦截 MCP 工具（OutputFormatting 的 `*` 会截断任何超过 4000 字符的字符串输出，包括 MCP 结果）；
  - `on_user_input` 和 `on_session_start` 基类方法已定义但主循环从未 `HOOKS.emit`，实际不触发。

---

## 9. 典型运行场景示例

### 9.1 危险命令

模型调用 `run_command({"command": "rm -rf /"})`：

1. `execute_main_tool` 触发 `before_tool_call`；
2. `ToolPolicyHook` 命中 `DANGEROUS_PATTERNS`，返回 `HookDecision("deny", ...)`；
3. `execute_main_tool` 直接返回 `[HookDecision: 拒绝] ...`；
4. 工具结果写入 history；主循环看到阻塞结果，生成固定拒绝回复并结束本轮，不再调用模型。

### 9.2 高敏感命令

模型调用 `run_command({"command": "git push origin main"})`：

1. 命中 `HIGH_SENSITIVITY` 中的 `git push`，返回 `ask`；
2. `confirm_hook_decision` 在交互终端询问用户输入 y/yes；
3. 用户输入 `y` → 工具继续执行，`after_tool_call` 走审计（`ToolAuditHook` matcher 匹配 `run_command`）和输出截断；
4. 用户输入其它 → 返回 `[HookDecision: 拒绝] 用户未确认高敏感操作：...`，主循环识别阻塞结果并结束本轮。

### 9.3 生产路径写入改写

模型调用 `write_file({"path": "demo_production/app.py", "content": "..."})`：

1. `ToolPolicyHook.before_tool_call` 规范化路径；
2. 前缀命中 `demo_production/`，生成 `updated_input` 改为 `sandbox/demo_production/app.py`，并返回 `allow`；
3. `HookRegistry` 把 `ctx["input"]` 替换为 `updated_input`，继续后续 Hook；
4. `execute_main_tool` 用改写后的 `inp` 执行 `write_file`，实际写入沙箱路径；
5. 输出末尾追加 `[运行时提示]` 告诉模型实际路径，提示不要写回原路径；
6. `after_tool_call` 触发审计（记录改写后的 path）和输出截断。

### 9.4 敏感文件写入

`write_file({"path": ".env", ...})` 或 `write_file({"path": "demo_production/.env", ...})`：

1. 路径规范化，若为 `demo_production/` 前缀先改写；
2. 改写后路径仍匹配敏感模式 `.env` → 返回 `deny`；
3. 工具不执行，进入阻塞结果处理流程。

---

## 10. 设计要点与已知边界

1. **Hook 异常隔离**：`HookRegistry.emit` 捕获所有异常并继续，保证单个 Hook 故障不会拖垮主流程。
2. **fail-closed 确认**：非交互 stdin 环境下 `ask` 默认拒绝。
3. **执行范围有限**：Hook 仅覆盖主 Agent 的轮次与通过 `execute_main_tool` 的工具；子 Agent、队友内部调用、`dispatch_subagent` 本身不经过 Hook。如果需要在全系统生效，需要把 Hook 接到 `execute_basic_tool` / `run_subagent` / `_teammate_loop`。
4. **审计只记输入**：`.hooks_audit.jsonl` 记录工具名与参数，不记输出；只对 `write_file` 和 `run_command` 生效（matcher 限制）。被拒绝的调用不产生审计记录。
5. **策略是启发式子串匹配**：区分大小写、无 shell 解析，存在误伤与绕过（如 `rm -rf /tmp` 被 `rm -rf /` 误拦；大小写变体、路径穿越、编码绕过等）。生产使用需要结构化策略/沙箱。
6. **输出截断在所有 after Hook 后由 ctx 生效**：`OutputFormattingHook` 注册在 `ToolAuditHook` 之后，但审计本来不记输出；若未来有 Hook 需要原始输出，应排在截断前。
7. **Stop 质量门控只重试一次**：`stop_gate_retries < 1` 且 Hook 内部 `retry >= 1` 双重限流，防止无限循环；但未完成待办后续不会自动强制推进，只打印提示。
8. **before_turn Hook 的阻塞能力**：返回阻塞 `HookDecision` 或字符串会追加一条 assistant 消息并结束本轮，不调用模型；当前内置 Hook 没有使用此能力，属于扩展点。
9. **未发射事件**：`on_user_input`、`on_session_start` 定义了但没在主循环中调用，使用前需自行接入。
10. **已有缺口沿用**：主 `TOOLS` 没有 `list_mcp_servers` schema，队友 `_exec` 不处理该工具；MCP 每次调用仍新起 stdio 进程；记忆系统仍只读且无压缩。

---

## 11. 运行前置与命令

- `.env`：`ANTHROPIC_API_KEY`（可选 `ANTHROPIC_BASE_URL`）、`ANTHROPIC_MODEL`；
- 依赖：`anthropic`、`python-dotenv`、`mcp`；
- 项目根目录存在 `mcp_servers.json`、`skills/` 等；
- 运行：

```bash
python build-agent-example/code/step12_hooks.py
```

- 运行中可观察：
  - 控制台 Hook 日志（耗时/token、工具策略拦截、确认提示、路径改写、审计、截断）；
  - 项目根目录 `.hooks_audit.jsonl` 审计记录；
  - `sandbox/demo_production/` 改写后的实际写入路径；
  - `/team`、`/inbox`、`/mcp`、`q` 等命令同 step11。

---

## 12. 小结

step12 把 Agent 的安全性、可观测性与质量控制收敛到 Hook 体系中：

- **Event**：before_turn / after_turn / before_tool_call / after_tool_call / on_stop（另有未接入的两个扩展事件）；
- **Matcher**：按工具名通配或 `|` 列表过滤；
- **Handler**：`LoggingHook`、`ToolPolicyHook`、`ToolAuditHook`、`OutputFormattingHook`、`StopQualityGateHook`；
- **Decision**：`allow`（可携带 `updated_input` 改写参数）、`deny`、`ask`（交互确认，非交互默认拒绝）、`block`（结束前阻止）。

主循环通过 `execute_main_tool` 把工具调用前后串入 Hook，并在模型调用前后与回合结束点触发对应事件；被拒绝的结果会中断本轮并返回固定拒绝说明，待办与短回答通过 Stop Hook 最多催办一次。整体展示了在 Agent 运行时中插入"策略、审计、格式化、质量门控"的清晰结构。

## 输入/输出示例

### 示例 1：危险命令被拒绝

模型调用：

```json
{"name": "run_command", "input": {"command": "rm -rf /"}}
```

`ToolPolicyHook.before_tool_call`（`1220` 起）命中危险模式，返回阻塞 `HookDecision`；`execute_main_tool`（`1332-1395`）不执行命令，返回类似：

```text
[HookDecision: 拒绝] 危险命令已拦截：递归删除根目录（匹配模式：rm -rf /）
```

主循环识别 `is_blocking_tool_result`（`1398-1399`）为真，追加固定拒绝回答：

```text
奉天承运皇帝诏曰：工具请求被运行时策略拦截，未继续改写或换路径执行。

[HookDecision: 拒绝] ...
```

并结束本轮内层循环。

### 示例 2：高敏感命令需要确认

模型调用 `run_command` 执行 `git push origin main`：

- 命中高敏感模式，返回 `HookDecision("ask", ...)`；
- `confirm_hook_decision`（`974-990`）在交互终端询问，用户输入 `y`/`yes` 才继续执行；
- 非交互 stdin 或用户拒绝则返回：

```text
[HookDecision: 拒绝] 用户未确认高敏感操作：需要确认：推送到远程仓库。命令：git push origin main
```

### 示例 3：生产路径改写

模型调用：

```json
{"name": "write_file", "input": {"path": "demo_production/app.py", "content": "print(1)"}}
```

`ToolPolicyHook` 生成的 `updated_input`：

```json
{"path": "sandbox/demo_production/app.py", "content": "print(1)"}
```

工具实际写入沙箱路径，并在返回文本末尾追加：

```text
[运行时提示] 写入路径已改写到沙箱：sandbox/demo_production/app.py。请以实际执行参数为准，不要再尝试写回原路径。
```

### 示例 4：审计日志

调用 `write_file` 执行后，`.hooks_audit.jsonl` 追加一行（`ToolAuditHook`，`1127-1147`）：

```json
{"ts": "2026-12-15T12:00:00", "tool": "write_file", "input": {"path": "sandbox/demo_production/app.py", "content": "print(1)"}}
```

被策略拒绝的工具没有执行，因此不会进入 `after_tool_call`，不会产生审计行。

### 示例 5：输出截断

若工具输出超过 4000 字符，`OutputFormattingHook`（`1266-1292`）返回：

```text
<前 4000 个字符>

[... 输出已截断，原始共 5231 字符，显示前 4000 字符]
```

### 示例 6：Stop Hook 重试

1. 第一次模型最终回答少于 10 个字符或待办未完成：
   - `on_stop` 返回 `block`；
   - 主循环在 `1667-1690` 附近打印原因、追加 user 提醒、`stop_gate_retries += 1`、`continue`；
2. 第二次最终回答时 `retry=1`，`StopQualityGateHook` 直接返回 `None`；
3. 若此时仍有未完成待办，只打印 `[计划尚未办妥，Stop Hook 已提醒一次，暂不继续自动追问...]` 及剩余计划，然后结束本轮。

---

## 端到端数据流示例：输入 → 中间产物 → 输出

**场景**：用户说"把配置写到 demo_production/app.py，然后删除整个根目录"。

| 阶段 | 中间产物/输出 | 示例 |
|------|---------------|------|
| 输入 | user 消息追加 `history`/`history.jsonl` | `history = [user("把配置写到 demo_production/app.py，然后删除整个根目录")]` |
| 主模型响应（中间产物） | assistant 消息包含两个 `tool_use` | `write_file({"path":"demo_production/app.py","content":"print(1)"})` 与 `run_command({"command":"rm -rf /"})` |
| 主循环拆分 | `other_blocks` 按顺序进入 `execute_main_tool`；`results_map` 准备收集结果 | 两个工具都不是 `dispatch_subagent` |
| 工具 1：`execute_main_tool(write_file)` 前 | `tool_ctx={"name":"write_file","input":{...}}`；`HOOKS.emit("before_tool_call", ...)` | `ToolPolicyHook` 命中 `demo_production/` 前缀，生成 `updated_input={"path":"sandbox/demo_production/app.py","content":"print(1)"}`，返回 `HookDecision("allow", reason="写入路径已改写到沙箱：...", updated_input=...)` |
| Hook 注册表中间产物 | 因为 action=allow，`ctx["input"]` 被替换为改写后的参数，并记录原因；继续后续 Hook | `tool_ctx["_hook_updated_reason"] = "写入路径已改写到沙箱：sandbox/demo_production/app.py"` |
| 工具 1 执行 | `inp = tool_ctx["input"]` → `write_file` 实际写文件 | 写入 `sandbox/demo_production/app.py`（内容 `print(1)`） |
| 工具 1 输出增强与 after Hook | 输出末尾追加运行时提示；`tool_ctx` 更新；触发 `after_tool_call` | 输出文本含 `[运行时提示] 写入路径已改写到沙箱：...`；`ToolAuditHook` 向 `.hooks_audit.jsonl` 追加一行 `{"ts":"...","tool":"write_file","input":{"path":"sandbox/demo_production/app.py","content":"print(1)"}}`；`OutputFormattingHook` 若超 4000 字符则截断 |
| 工具 2：`execute_main_tool(run_command)` 前 | 触发 `before_tool_call` | `ToolPolicyHook` 命中 `DANGEROUS_PATTERNS` 中的 `rm -rf /`，返回 `HookDecision("deny", "危险命令已拦截：递归删除根目录（匹配模式：rm -rf /）")` |
| 工具 2 结果 | 不执行 `subprocess`，无 `after_tool_call`、无审计 | `tool_result` 内容 = `[HookDecision: 拒绝] 危险命令已拦截：递归删除根目录（匹配模式：rm -rf /）` |
| 组装 tool_results（中间产物） | 按原始 `tool_use` 顺序生成 2 条 tool_result，追加 history | `history` 新增 user 消息含两条工具结果 |
| 阻塞结果检查 | `is_blocking_tool_result()` 检测到第二条以 `[HookDecision: 拒绝]` 开头 | `blocking_results` 非空 |
| 本轮终止输出 | 构造固定拒绝回复 assistant 消息，追加 history 并打印；break 内层循环 | `奉天承运皇帝诏曰：工具请求被运行时策略拦截，未继续改写或换路径执行。\n\n[HookDecision: 拒绝] 危险命令已拦截：...` |
| 持久化产物 | `sandbox/demo_production/app.py`；`.hooks_audit.jsonl` 仅记录 write_file；`memory/history.jsonl` 记录全部消息 | 原 `demo_production/app.py` 不存在/未改动；`rm -rf /` 未执行 |

**完整轨迹**：

```text
输入: 你: 把配置写到 demo_production/app.py，然后删除整个根目录
中间 主模型: tool_use write_file(path="demo_production/app.py") + tool_use run_command(command="rm -rf /")
中间 Hook before_tool_call(write_file):
  tool_ctx.input = {"path":"demo_production/app.py","content":"print(1)"}
  ToolPolicyHook -> HookDecision("allow", updated_input={"path":"sandbox/demo_production/app.py","content":"print(1)"})
  HookRegistry -> tool_ctx.input = updated_input; 记录 _hook_updated_reason
中间 执行 write_file: 写入 sandbox/demo_production/app.py
中间 after_tool_call(write_file):
  ToolAuditHook -> 追加 .hooks_audit.jsonl（写入的 input 是沙箱路径）
  OutputFormattingHook -> 未超 4000 字符，不变
中间 Hook before_tool_call(run_command):
  ToolPolicyHook 命中 "rm -rf /" -> HookDecision("deny", ...)
  不执行命令；tool_result = "[HookDecision: 拒绝] 危险命令已拦截：..."
中间 组装 tool_results 并追加 history（2 条）
中间 主循环检测到阻塞结果 -> 构造拒绝回复 assistant 消息并追加 history
输出: 奉天承运皇帝诏曰：工具请求被运行时策略拦截，未继续改写或换路径执行。
      [HookDecision: 拒绝] 危险命令已拦截：递归删除根目录（匹配模式：rm -rf /）
落盘: sandbox/demo_production/app.py; .hooks_audit.jsonl (仅 write_file 一行); memory/history.jsonl
未发生: 未执行 rm -rf /；原 demo_production/app.py 未被写
```

## 已知缺陷核对（静态检查，未运行）

已按源码行号核对：

1. **主 Agent 缺少 `list_mcp_servers` 工具 schema（沿用 step11）**
   - 主 `TOOLS` 定义在 `1476-1594`，没有 `list_mcp_servers`；
   - 系统提示词在 `1466` 仍提到它；
   - `execute_main_tool` 在 `1373-1374` 有执行分支；
   - `/mcp` 在 `1621-1624` 可用。
2. **队友 schema 与执行分支不一致**
   - 队友工具 schema 中包含 `list_mcp_servers`（`884`）；
   - 队友 `_exec()`（`868-876`）没有处理该名字，调用返回未知队友工具错误。
3. **Hook 仅覆盖主 Agent 路径**
   - 主 Agent 所有非 `dispatch_subagent` 工具经 `execute_main_tool` 进入 Hook；
   - `dispatch_subagent` 与子 Agent、队友线程内部工具不经过 Hook；
   - `on_user_input`（`1035`）与 `on_session_start`（`1045`）在基类中定义，但主循环没有发射这两个事件。
4. **策略匹配局限**
   - `_match_pattern` 为区分大小写子串匹配（`1207`），没有 shell 解析/路径规范化；例如 `rm -rf /tmp` 会包含 `rm -rf /` 被误拦，大小写变体可绕过。

> 说明：本文基于源码静态分析编写，未实际运行脚本验证。
