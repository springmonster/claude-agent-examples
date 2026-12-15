# `step05_tool_use.py` 详细解释

> **文档导航**：[step01](./step01_single_call.explained.md) · [step02](./step02_loop_no_memory.explained.md) · [step03](./step03_history.explained.md) · [step04](./step04_system_prompt.explained.md) · [step05](./step05_tool_use.explained.md) · [step06](./step06_skills.explained.md) · [step07](./step07_memory_system.explained.md) · [step08](./step08_plan_todolist.explained.md) · [step09](./step09_subagent.explained.md) · [step10](./step10_agent_team.explained.md) · [step11](./step11_mcp.explained.md) · [step12](./step12_hooks.explained.md)

## 一句话定位

在 step04（多轮历史 + 系统提示词）基础上加入**工具调用（Tool Use）闭环**：让模型能请求执行 shell 命令，程序执行后把结果作为 `tool_result` 回传，模型继续推理，直到给出最终回答。

---

## 1. 这个文件解决了什么问题

此前模型只能"说"，不能"做"。step05 打通 Function Calling / Tool Use 流程：

- 用 JSON Schema 告诉模型有一个 `run_command` 工具可用；
- 模型判断需要执行命令时返回 `tool_use` block（工具名 + 参数 + id）；
- 程序执行 `subprocess`，把输出包装成 `tool_result`（绑定 `tool_use_id`）；
- 把结果追加到 `history`，再次请求模型；
- 模型可能继续调工具，也可能给出最终文本回答；循环直到 `stop_reason != "tool_use"`。

这形成了最小的 **Agent 循环**：思考 → 行动 → 观察 → 再思考。

---

## 2. 与 step04 的差异

| 能力 | step04 | step05 |
|------|--------|--------|
| 多轮历史 | ✅ | ✅ |
| 系统提示词 | ✅ | ✅ |
| 工具定义 | ❌ | `TOOLS`：`run_command` |
| 工具执行函数 | ❌ | `run_command(command)` |
| 内层工具循环 | ❌ | ✅ `while True` 直到 `stop_reason != "tool_use"` |
| `history` 中 assistant 内容 | 只存文本字符串 | 存原始 `message.content` blocks（保留 `tool_use`） |
| 工具结果消息 | ❌ | `role=user`，`content` 为 `tool_result` block 列表 |
| 停止条件 | 每轮一次请求 | 只有模型不再请求工具才结束本轮 |

---

## 3. 工具定义

```python
TOOLS = [{
    "name": "run_command",
    "description": "在终端执行一条 shell 命令并返回输出",
    "input_schema": {
        "type": "object",
        "properties": {
            "command": {"type": "string", "description": "要执行的 shell 命令"}
        },
        "required": ["command"]
    }
}]
```

实际执行函数：

```python
def run_command(command: str) -> str:
    result = subprocess.run(command, shell=True, capture_output=True, text=True)
    return result.stdout or result.stderr
```

- `shell=True`：支持管道、重定向等 shell 语法，但也意味着命令字符串直接交给 shell 执行；
- `capture_output=True`、`text=True`：捕获输出并解码为文本；
- 返回 stdout，如果为空则返回 stderr；
- 没有超时、没有输出截断、没有权限确认。

---

## 4. 核心循环与消息结构

```python
history = []

while True:
    user_input = input("你: ")
    history.append({"role": "user", "content": user_input})

    while True:
        message = client.messages.create(
            model=MODEL,
            max_tokens=1000,
            system=SYSTEM_PROMPT,
            tools=TOOLS,
            messages=history
        )

        history.append({"role": "assistant", "content": message.content})

        if message.stop_reason != "tool_use":
            reply = next(b.text for b in message.content if b.type == "text")
            print(f"[Agent回答]: {reply}\n")
            break

        tool_results = []
        for block in message.content:
            if block.type == "tool_use":
                print(f"[执行命令]: {block.input['command']}")
                output = run_command(block.input["command"])
                print(f"[命令输出]: {output}")
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": output
                })

        history.append({"role": "user", "content": tool_results})
```

关键细节：

1. **assistant 消息必须原样保存 `message.content`**：其中既有 text block 也可能有 tool_use block，只有保留 `tool_use` 的 `id` 和 `name/input`，后续 `tool_result` 才能通过 `tool_use_id` 正确对应；如果只存文本，API 会认为工具结果没有来源。
2. **工具结果作为 user 角色消息**：`content` 是一个 block 列表，每项包含 `type="tool_result"`、`tool_use_id`、`content`。
3. **一条 assistant 消息可以包含多个 tool_use**：循环会全部执行，并把所有结果放进同一条 user 消息的列表中。
4. **循环终止条件**：只有 `message.stop_reason != "tool_use"` 才进入最终文本打印并跳出内层循环。

---

## 5. 流程图

### 5.1 总流程

```mermaid
flowchart TD
    A["启动: load_dotenv / 初始化 client / MODEL"] --> B["定义 SYSTEM_PROMPT 与 TOOLS<br/>注册 run_command"]
    B --> C["history = []"]
    C --> D["外层: input('你: ') 读取用户输入"]
    D --> E["history.append(user 消息)"]
    E --> F["内层: client.messages.create<br/>system, tools=TOOLS, messages=history"]
    F --> G["history.append(assistant 消息<br/>content=message.content 原始 blocks)"]
    G --> H{"message.stop_reason != 'tool_use' ?"}
    H -->|"是"| I["reply = 第一个 text block"]
    I --> J["打印 [Agent回答]"]
    J --> K["内层 break，进入下一轮用户输入"]
    K --> D
    H -->|"否"| L["遍历 message.content 中的 tool_use blocks"]
    L --> M["run_command(block.input['command'])"]
    M --> N["子进程执行 shell 命令<br/>返回 stdout 或 stderr"]
    N --> O["收集 tool_result<br/>{type, tool_use_id, content}"]
    O --> P["history.append(user 消息<br/>content=tool_results 列表)"]
    P --> F
```

### 5.2 一次工具调用时序

```mermaid
sequenceDiagram
    participant U as 用户
    participant P as 主程序
    participant API as Messages API
    participant OS as 子进程 shell
    U->>P: 帮我看看当前目录有什么文件
    P->>API: messages=[user]+tools=[run_command]
    API-->>P: Message(stop_reason=tool_use,<br/>content=[ToolUse(id=t1, name=run_command, input={command:ls})])
    P->>P: history += assistant.content
    P->>OS: subprocess.run("ls", shell=True)
    OS-->>P: stdout/stderr 文本
    P->>P: 组装 tool_result {tool_use_id:t1, content:输出}
    P->>P: history += user(tool_results)
    P->>API: messages=[user, assistant(tool_use), user(tool_result)]
    API-->>P: Message(stop_reason=end_turn,<br/>content=[TextBlock("奉天承运...目录内容如下...")])
    P->>P: history += assistant.content
    P->>U: 打印最终回答
```

---

## 6. `history` 中的结构示例

一次调用工具后，`history` 大致如下：

```json
[
  {"role": "user", "content": "帮我看看时间"},
  {"role": "assistant", "content": [
    {"type": "text", "text": "..."},
    {"type": "tool_use", "id": "toolu_xxx", "name": "run_command", "input": {"command": "date"}}
  ]},
  {"role": "user", "content": [
    {"type": "tool_result", "tool_use_id": "toolu_xxx", "content": "2026-..."}
  ]},
  {"role": "assistant", "content": [
    {"type": "text", "text": "奉天承运皇帝诏曰：..."}
  ]}
]
```

下一轮用户再提问时，会继续把新的 user 消息追加到这个列表后，因此模型仍能看到之前执行过哪些命令和结果。

---

## 7. 关键点与边界

1. **最小 Agent 循环**：模型自主决定是否调工具、调几次；外层循环负责用户多轮，内层循环负责同一轮内的工具链。
2. **无工具权限控制**：`shell=True` 会原样执行模型生成的命令，没有白名单、确认或沙箱，是明显的风险点；仅适用于受信学习环境。
3. **无超时与截断**：命令可能长时间挂起，输出可能非常大，把上下文撑满。
4. **只支持单工具**：`run_command` 一个；返回 `stdout or stderr`，若命令无输出则返回空字符串。
5. **最终回答假设有 text block**：`next(b.text ...)` 无默认值，若 `stop_reason` 不是 tool_use 但 content 里无 text（极端情况）会抛 `StopIteration`。
6. **每轮请求都会重发全部历史**：包括大量命令输出，`history` 无压缩，会越来越长。
7. **`max_tokens=1000`**：对带工具调用的回复也可能限制较长输出。
8. **无持久化记忆**：程序退出 `history` 丢失。
9. **工具输入是模型生成的**：`block.input['command']` 直接取用，没有校验类型/必填以外的业务安全规则。
10. **提示词人设对工具调用不冲突**：`system` 仍要求太监人设与固定前缀；工具调用的思考文本也受该人设影响。

---

## 8. 运行前置与命令

- `.env`：`ANTHROPIC_API_KEY`、`ANTHROPIC_BASE_URL`、`ANTHROPIC_MODEL`；
- 依赖：`anthropic`、`python-dotenv`；
- 运行：

```bash
python build-agent-example/code/step05_tool_use.py
```

---

## 9. 源码行号锚点

| 行号 | 内容 |
|------|------|
| 1–4 | 导入 `os`、`subprocess`、`anthropic`、`load_dotenv` |
| 6–11 | `.env`、client、`MODEL` 初始化 |
| 13–19 | `SYSTEM_PROMPT` 人设 |
| 21–31 | `TOOLS` 定义 `run_command` 及 `input_schema` |
| 33–35 | `run_command()`：`subprocess.run(shell=True, capture_output=True, text=True)`，返回 stdout 或 stderr |
| 37 | `history = []` |
| 39–42 | 外层输入循环，追加 user 消息 |
| 44–51 | 内层工具循环，调用 API 时传 `system`、`tools`、`messages` |
| 53 | 将 assistant 原始 `message.content`（含 tool_use block 对象）追加进 history |
| 55–58 | `stop_reason != "tool_use"` 时打印最终文本并 `break` |
| 60–71 | 遍历 `tool_use` block，执行命令，构造 `tool_result`（带 `tool_use_id`） |
| 73 | 把 `tool_results` 作为一条 user 消息追加进 history |

## 10. 输入/输出示例

模型第一次响应（示意）可能包含 `ToolUseBlock`：

```json
{
  "role": "assistant",
  "content": [
    {
      "type": "tool_use",
      "id": "toolu_01ABC",
      "name": "run_command",
      "input": {"command": "ls"}
    }
  ],
  "stop_reason": "tool_use"
}
```

程序执行后追加的 tool_result 消息：

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01ABC",
      "content": "README.md\nbuild-agent-example\n"
    }
  ]
}
```

控制台输出形态：

```text
你: 看看当前目录有哪些文件
[执行命令]: ls
[命令输出]: README.md
build-agent-example
[Agent回答]: 奉天承运皇帝诏曰：启禀皇上，当前目录下有 README.md 和 build-agent-example……
```

若模型一次返回多个 `tool_use` block，代码会依次全部执行，并把所有结果放在同一条 user 消息的 `content` 数组中，再继续下一次模型调用。

## 端到端数据流示例：输入 → 中间产物 → 输出

**场景**：用户问"看看当前目录有哪些文件"。

| 阶段 | 中间产物/输出 | 示例 |
|------|---------------|------|
| 输入 | 用户消息追加到 `history` | `history = [{"role":"user","content":"看看当前目录有哪些文件"}]` |
| 第 1 次请求 | `messages=history`、`tools=[run_command schema]`、`system=SYSTEM_PROMPT` | — |
| 第 1 次响应（中间产物） | assistant 消息含 `ToolUseBlock` | `content=[{"type":"tool_use","id":"toolu_01ABC","name":"run_command","input":{"command":"ls"}}]`，`stop_reason="tool_use"` |
| 追加 assistant | 原始 `message.content` 写入 `history` | `history` 变为 2 条（user + assistant tool_use） |
| 程序执行工具（中间产物） | `block.input["command"]` → `subprocess.run` 输出 | 执行 `ls`，得到 `"README.md\nbuild-agent-example\n"` |
| 构造工具结果 | 新增 user 消息含 `ToolResultBlock` | `{"role":"user","content":[{"type":"tool_result","tool_use_id":"toolu_01ABC","content":"README.md\nbuild-agent-example\n"}]}`，追加后 `history` 共 3 条 |
| 第 2 次请求 | 同一 `history` 带着 tool_result 再发给模型 | — |
| 第 2 次响应 | 最终文本 | `"奉天承运皇帝诏曰：启禀皇上，当前目录下有 README.md 和 build-agent-example……"`，`stop_reason="end_turn"` |
| 追加 assistant + 输出 | `history` 共 4 条；终端打印 | `[Agent回答]: 奉天承运皇帝诏曰：……` |
| 持久化产物 | 无 | `history` 只在内存，退出即失 |

**完整轨迹**：

```text
输入: 你: 看看当前目录有哪些文件
中间 history: [user("看看当前目录有哪些文件")]
中间 模型响应1: stop_reason="tool_use", tool_use={id:"toolu_01ABC", name:"run_command", input:{command:"ls"}}
中间 history: [user, assistant(tool_use)]
中间 工具结果: "README.md\nbuild-agent-example\n"
中间 history: [user, assistant(tool_use), user(tool_result)]
中间 模型响应2: stop_reason="end_turn", text="奉天承运皇帝诏曰：启禀皇上……"
输出: [Agent回答]: 奉天承运皇帝诏曰：启禀皇上……
```

## 11. 静态复核结论

- 第 53 行必须保存 `message.content` 原始对象（而非纯文本），因为下一次请求需要保留 assistant 的 `tool_use` block；否则 API 无法与后续 `tool_result` 的 `tool_use_id` 对应。
- 终止判断是 `message.stop_reason != "tool_use"`，而不是判断是否存在 tool_use block；第 56 行 `next(...)` 无默认值，若终态响应无 text block 会抛 `StopIteration`。
- 内层 `while True` 没有最大轮数限制；理论上模型可以一直请求工具调用。
- `run_command` 使用 `shell=True`，无超时、无用户确认、无沙箱，存在命令注入/误操作风险；仅返回 `stdout or stderr`，未暴露退出码（非零退出时若 stderr 为空则返回空字符串）。
- 外层 `input()` 未捕获 `EOFError`/`KeyboardInterrupt`，无退出命令。
- 工具结果未做长度截断，长输出会直接进入 `history`。

## 12. 小结

step05 完成了从"聊天机器人"到"能调用工具的 Agent"的跨越：

- 客户端声明工具 schema；
- 模型返回 `tool_use`；
- 程序执行并把 `tool_result` 绑定 `tool_use_id` 回传；
- 循环直到模型不再要求使用工具。

后续 step06 会在这个工具循环上增加多个工具（网页抓取、技能加载）和技能发现机制。

> 说明：本文基于源码静态分析编写，未实际运行脚本验证。
