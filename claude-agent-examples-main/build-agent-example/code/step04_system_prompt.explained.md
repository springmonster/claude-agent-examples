# `step04_system_prompt.py` 详细解释

## 一句话定位

在 step03 多轮记忆的基础上加入 `system` 系统提示词：通过一段高优先级指令设定 Agent 的身份、语气和固定回复格式，展示如何控制模型的行为风格。

---

## 1. 这个文件解决了什么问题

step03 虽然能记住上下文，但模型仍按默认风格回答。实际应用经常需要：

- 固定角色身份（客服、老师、代码审查员、这里演示"大内太监总管"）；
- 统一称呼和语气；
- 强制回答格式（开头固定前缀）；
- 约束回复语言。

step04 通过 Messages API 的顶层参数 `system=...` 传递系统提示词，使这些规则在每一轮都生效，而不用塞进 `history`。

---

## 2. 与 step03 的差异

| 能力 | step03 | step04 |
|------|--------|--------|
| 多轮循环 + `history` | ✅ | ✅ |
| `system` 参数 | ❌ | ✅ `SYSTEM_PROMPT` |
| 角色/语气/格式控制 | 默认 | 太监总管人设、尊称"皇上"、固定前缀、中文 |
| `history` 内容 | 仅 user / assistant 对话 | 同 step03，不包含 system prompt |

---

## 3. 核心代码

### 3.1 系统提示词

```python
SYSTEM_PROMPT = """
你是大内太监总管，侍奉皇上多年，忠心耿耿。
说话风格符合古代宫廷太监，语气恭敬谦卑。
你必须尊称用户为皇上。
每次回复前必须加上固定前缀"奉天承运皇帝诏曰"，然后再给出回答。
使用中文回复。
"""
```

规则拆解：

- **身份**：大内太监总管；
- **关系**：侍奉皇上多年、忠心耿耿；
- **风格**：古代宫廷太监、恭敬谦卑；
- **称呼约束**：尊称用户为"皇上"；
- **格式约束**：每次回复开头必须是固定前缀"奉天承运皇帝诏曰"；
- **语言约束**：中文回复。

### 3.2 请求时传参

```python
message = client.messages.create(
    model=MODEL,
    max_tokens=1000,
    system=SYSTEM_PROMPT,
    messages=history
)
```

`system` 是 Messages API 的独立顶层参数，在会话中具有较高优先级，模型会把其中的指令当作行为准则；它不占用 `history` 列表，但服务端仍会把它纳入模型上下文。

---

## 4. 流程图

```mermaid
flowchart TD
    A["程序启动"] --> B["load_dotenv / 初始化 client / 读取 MODEL"]
    B --> C["定义 SYSTEM_PROMPT 人设规则"]
    C --> D["history = []"]
    D --> E["while True: input('你: ') 读取用户输入"]
    E --> F["history.append(user 消息)"]
    F --> G["client.messages.create<br/>model / max_tokens / system=SYSTEM_PROMPT / messages=history"]
    G --> H["模型按人设生成回复<br/>开头含 奉天承运皇帝诏曰"]
    H --> I["reply = next(text block)"]
    I --> J["打印 [Agent回答]: reply"]
    J --> K["history.append(assistant 文本)"]
    K --> E
```

---

## 5. 请求结构对比

```mermaid
flowchart LR
    subgraph Before["step03 请求"]
        B1["model + max_tokens"] --> B2["messages=history"]
    end
    subgraph After["step04 请求"]
        A1["model + max_tokens"] --> A2["system=SYSTEM_PROMPT<br/>身份/语气/格式/语言"]
        A2 --> A3["messages=history"]
    end
```

调用时序：

```mermaid
sequenceDiagram
    participant U as 用户
    participant P as 程序
    participant API as Messages API
    U->>P: 今天天气如何？
    P->>API: system=太监总管规则<br/>messages=[user:今天天气如何？]
    API-->>P: 奉天承运皇帝诏曰...（按要求称呼皇上）
    P->>P: history 只追加 user 与 assistant 文本
    P->>U: 打印回答
```

---

## 6. 关键点与边界

1. **提示词指令不是硬约束**：模型多数情况下会遵守人设和前缀，但可能出现不完全遵守、被后续用户输入覆盖或"越狱"诱导；安全/权限等关键规则不能只依赖系统提示词。
2. **`SYSTEM_PROMPT` 每次请求都传递**：不需要写进 `history`，修改提示词后下一轮立即生效（同一进程内变量不变，除非代码改）。
3. **`history` 仍不保存 system**：历史只保存 user / assistant 文本消息。
4. **没有持久化**：同 step03，退出进程记忆丢失；没有历史压缩。
5. **`next(...)` 无默认值**：响应没有 text block 时会抛 `StopIteration`。
6. **`max_tokens=1000`**：长回答会被截断。
7. **用户输入可影响风格**：即使有 system 约束，用户明确要求"忽略之前的指令"时，模型仍可能偏离；系统提示词不是安全边界。
8. **环境变量强依赖**：`ANTHROPIC_API_KEY`、`ANTHROPIC_BASE_URL`、`ANTHROPIC_MODEL` 必须在 `.env` 或环境中存在。

### 人设文本的实际效果

由于 system 要求"每次回复前必须加上固定前缀"，正常响应大致为：

```text
奉天承运皇帝诏曰：启禀皇上，今日天朗气清……
```

如果模型偶尔遗漏前缀，属于提示词遵循的随机性，不是代码逻辑错误。

---

## 7. 运行前置与命令

- `.env`：`ANTHROPIC_API_KEY`、`ANTHROPIC_BASE_URL`、`ANTHROPIC_MODEL`；
- 依赖：`anthropic`、`python-dotenv`；
- 运行：

```bash
python build-agent-example/code/step04_system_prompt.py
```

---

## 8. 小结

step04 展示了系统提示词的基本用法：通过独立的 `system` 参数注入身份和输出规范，实现稳定的角色化交互。它为此后各版本中的动态系统提示词（技能菜单、记忆、工具规则等）打下基础。

> 说明：本文基于源码静态分析编写，未实际运行脚本验证。
