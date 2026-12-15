# `step02_loop_no_memory.py` 详细解释

## 一句话定位

在 step01 基础上加一个 `while True` 交互循环：可以连续问多次，但每次请求**只发送当前这一条用户输入**，模型没有上下文记忆。

---

## 1. 这个文件解决了什么问题

step01 运行一次就退出，不适合持续对话。step02 把"读取输入 → 调用 API → 打印输出"包进无限循环，实现终端里的多轮交互。

关键点在于：虽然用户能连续输入多次，但每次 `messages` 都是重新构造的、只含当前输入的列表，因此**模型对之前的对话一无所知**。这一步刻意展示"有循环 ≠ 有记忆"。

---

## 2. 与 step01 的差异

| 能力 | step01 | step02 |
|------|--------|--------|
| 执行次数 | 1 次 | `while True` 无限循环 |
| 用户连续提问 | ❌ | ✅ |
| 跨轮记忆 | ❌ | ❌ |
| 每轮 `messages` | `[当前用户消息]` | `[当前用户消息]`（每次重新构造） |
| 退出方式 | 自动结束 | 需 Ctrl+C / 关闭终端 / EOF |

---

## 3. 代码结构

配置部分与 step01 完全一致：

- `load_dotenv()`；
- `anthropic.Anthropic(api_key=..., base_url=...)`；
- `MODEL = os.environ["ANTHROPIC_MODEL"]`。

核心只有循环：

```python
while True:
    user_input = input("你: ")

    message = client.messages.create(
        model=MODEL,
        max_tokens=1000,
        messages=[{"role": "user", "content": user_input}]
    )

    for block in message.content:
        if block.type == "text":
            print(f"[Agent回答]: {block.text}\n")
```

注意 `messages=[...]` 每次都是新列表，没有把上一轮的用户输入或模型回答保存下来。

---

## 4. 流程图

```mermaid
flowchart TD
    A["程序启动"] --> B["load_dotenv / 初始化 client / 读取 MODEL"]
    B --> C["进入 while True 循环"]
    C --> D["input('你: ') 读取用户输入"]
    D --> E["client.messages.create<br/>messages=[当前 user 消息]"]
    E --> F["接收响应 message"]
    F --> G["遍历 content blocks"]
    G --> H{"block.type == 'text' ?"}
    H -->|"是"| I["打印文本回答"]
    H -->|"否"| J["跳过"]
    I --> C
    J --> G
```

---

## 5. 对话时序示意

```mermaid
sequenceDiagram
    participant U as 用户
    participant P as 程序
    participant API as Messages API
    U->>P: 第一问 "我叫小明"
    P->>API: messages=[user: 我叫小明]
    API-->>P: 回答
    P->>U: 打印回答
    U->>P: 第二问 "我叫什么？"
    P->>API: messages=[user: 我叫什么？]<br/>（第一问未包含）
    API-->>P: 不知道你的名字
    P->>U: 打印回答
```

---

## 6. 运行效果与观察

1. 先问："我叫小明，请记住。"
2. 再问："我叫什么名字？"
3. 模型会表示不知道或无法从当前消息判断，因为第二问的请求里只有第二问本身。

这直观展示了 API 是**无状态**的：所谓"记忆"必须由客户端自己保存并在后续请求中带上。

---

## 7. 关键点与边界

1. **无记忆**：每轮请求互相独立，`messages` 没有累积。
2. **无限循环没有退出分支**：按 Ctrl+C 会抛 `KeyboardInterrupt` 中断；如果标准输入结束（EOF），`input()` 会抛 `EOFError`。
3. **没有系统提示词**：沿用模型默认风格。
4. **`max_tokens=1000`、单条消息**：与 step01 相同。
5. **异常处理缺失**：网络错误、限流等会直接终止程序。
6. **环境变量强依赖**：`ANTHROPIC_API_KEY`、`ANTHROPIC_BASE_URL`、`ANTHROPIC_MODEL` 缺失即报错。

---

## 8. 运行前置与命令

- `.env`：`ANTHROPIC_API_KEY`、`ANTHROPIC_BASE_URL`、`ANTHROPIC_MODEL`；
- 依赖：`anthropic`、`python-dotenv`；
- 运行：

```bash
python build-agent-example/code/step02_loop_no_memory.py
```

---

## 9. 小结

step02 把单次调用变成多轮交互，但没有解决上下文记忆问题。这一版的价值是作为反例：**循环只让程序反复调用 API，不会自动让模型"记住"上一轮**。下一版 step03 才会引入 `history` 列表。

> 说明：本文基于源码静态分析编写，未实际运行脚本验证。
