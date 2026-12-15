# `step03_history.py` 详细解释

## 一句话定位

在 step02 的多轮循环中加入 `history` 对话历史：每次把用户输入和模型回答都追加进列表，并把完整历史作为 `messages` 发给模型，让 Agent 在单次进程内拥有上下文记忆。

---

## 1. 这个文件解决了什么问题

step02 每次请求都只带当前问题，模型无法引用前文。step03 在客户端维护一个 `history: list[dict]`：

- 发送前：把本轮 `user` 消息加入 `history`；
- 请求时：把整个 `history` 作为 `messages` 传给 API；
- 收到回答后：把助手回复作为 `assistant` 消息追加回 `history`。

这样下一轮请求就包含之前的全部用户与助手消息，模型能够连续对话。

---

## 2. 与 step02 的差异

| 能力 | step02 | step03 |
|------|--------|--------|
| 多轮循环 | ✅ | ✅ |
| `history` 变量 | ❌ | ✅ 跨轮累积 |
| 每轮 `messages` | 只有当前 user 消息 | 全部历史消息 |
| 上下文记忆 | ❌ | ✅ 仅当前进程、内存中 |
| 响应解析 | 遍历所有 text block 打印 | `next(...)` 取第一个 text block 作为 `reply` 存储 |

---

## 3. 核心代码

```python
history = []

while True:
    user_input = input("你: ")

    history.append({"role": "user", "content": user_input})

    message = client.messages.create(
        model=MODEL,
        max_tokens=1000,
        messages=history
    )

    reply = next(b.text for b in message.content if b.type == "text")
    print(f"[Agent回答]: {reply}\n")
    history.append({"role": "assistant", "content": reply})
```

`history` 中消息结构：

```python
[
    {"role": "user", "content": "我叫小明"},
    {"role": "assistant", "content": "奉天承运... 朕知道了"},
    {"role": "user", "content": "我叫什么？"},
    ...
]
```

---

## 4. 流程图

```mermaid
flowchart TD
    A["程序启动"] --> B["load_dotenv / 初始化 client / 读取 MODEL"]
    B --> C["history = []"]
    C --> D["while True: input('你: ') 读取用户输入"]
    D --> E["history.append({role:user, content:输入})"]
    E --> F["client.messages.create<br/>messages=history（完整历史）"]
    F --> G["接收 Message"]
    G --> H["reply = 第一个 type=text 的 block 文本"]
    H --> I["打印 [Agent回答]: reply"]
    I --> J["history.append({role:assistant, content:reply})"]
    J --> D
```

---

## 5. 对话时序

```mermaid
sequenceDiagram
    participant U as 用户
    participant P as 程序(history)
    participant API as Messages API
    U->>P: 我叫小明
    P->>P: history += user:我叫小明
    P->>API: messages=[user:我叫小明]
    API-->>P: assistant: 朕记下了
    P->>P: history += assistant:朕记下了
    P->>U: 打印回答
    U->>P: 我叫什么？
    P->>P: history += user:我叫什么？
    P->>API: messages=[user:我叫小明, assistant:朕记下了, user:我叫什么？]
    API-->>P: assistant: 皇上名叫小明
    P->>P: history += assistant 回复
    P->>U: 打印回答
```

---

## 6. 关键点与边界

1. **记忆范围仅限当前进程内存**：程序退出后 `history` 丢失，没有持久化到磁盘。
2. **`history` 只保存文本回答**：助手消息保存的是 `reply` 字符串（仅第一段 text）；这一版还没有工具调用结构。
3. **`next(...)` 没有默认值**：如果响应 `content` 中没有任何 `text` block（例如只有工具调用或空响应），会抛 `StopIteration` 导致崩溃。
4. **`history` 会在每轮请求中把全部历史发给模型**：消息只会累积、不会压缩，对话变长后 token 成本上升，最终可能超出上下文窗口。
5. **“记忆”本质是客户端重发**：API 无状态，模型能记住内容是因为历史消息随每次请求重新发送。
6. **无退出机制**：只能 Ctrl+C 或输入流结束（`input()` 抛 `EOFError`）。
7. **无系统提示词、无工具**：保持最小示例，方便逐步叠加能力。
8. **环境配置**：仍是 `ANTHROPIC_API_KEY`、`ANTHROPIC_BASE_URL`、`ANTHROPIC_MODEL`。

---

## 7. 运行前置与命令

- `.env`：`ANTHROPIC_API_KEY`、`ANTHROPIC_BASE_URL`、`ANTHROPIC_MODEL`；
- 依赖：`anthropic`、`python-dotenv`；
- 运行：

```bash
python build-agent-example/code/step03_history.py
```

---

## 8. 小结

step03 引入的 `history` 是后续所有 Agent 的核心数据结构：上下文记忆不是模型状态，而是客户端在每次请求里附带的历史。后续 step04 加系统提示词控制人设，step05 会让 `history` 进一步容纳 `tool_use` / `tool_result` 结构。

> 说明：本文基于源码静态分析编写，未实际运行脚本验证。
