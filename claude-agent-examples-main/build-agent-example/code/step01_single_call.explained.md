# `step01_single_call.py` 详细解释

> **文档导航**：[step01](./step01_single_call.explained.md) · [step02](./step02_loop_no_memory.explained.md) · [step03](./step03_history.explained.md) · [step04](./step04_system_prompt.explained.md) · [step05](./step05_tool_use.explained.md) · [step06](./step06_skills.explained.md) · [step07](./step07_memory_system.explained.md) · [step08](./step08_plan_todolist.explained.md) · [step09](./step09_subagent.explained.md) · [step10](./step10_agent_team.explained.md) · [step11](./step11_mcp.explained.md) · [step12](./step12_hooks.explained.md)

## 一句话定位

最小可运行的 Anthropic API 示例：读取配置，接收一句用户输入，调用一次 Messages API，打印模型返回的文本。

---

## 1. 这个文件解决了什么问题

它回答最基本的问题：**如何用 Python 让 Claude 说一句话**。不涉及循环、记忆、提示词工程或工具，只保留一次完整的请求-响应：

1. 从 `.env` 读取 API Key、接口地址、模型名；
2. 初始化 `anthropic.Anthropic` 客户端；
3. 在终端读取用户输入；
4. 发送一条 `user` 消息；
5. 遍历响应 `content`，打印文本 block。

---

## 2. 代码结构

| 部分 | 代码 | 作用 |
|------|------|------|
| 环境变量 | `load_dotenv()` | 加载项目 `.env` |
| 客户端初始化 | `anthropic.Anthropic(api_key=..., base_url=...)` | 创建 API 客户端；`base_url` 支持自定义/兼容端点 |
| 模型选择 | `MODEL = os.environ["ANTHROPIC_MODEL"]` | 从环境变量读取模型名 |
| 用户输入 | `input("你: ")` | 命令行读取一行文本 |
| API 调用 | `client.messages.create(model, max_tokens=1000, messages=[...])` | 发送单条用户消息，`max_tokens` 限制回复长度 |
| 解析输出 | 遍历 `message.content`，`block.type == "text"` | 只打印文本内容 |

核心请求结构：

```python
message = client.messages.create(
    model=MODEL,
    max_tokens=1000,
    messages=[{"role": "user", "content": user_input}]
)
```

响应是 `Message` 对象，`content` 是一个 block 列表；简单文本回答通常包含一个 `text` block，因此用循环筛选 `block.type == "text"` 再取 `block.text`。

---

## 3. 流程图

```mermaid
flowchart TD
    A["程序启动"] --> B["load_dotenv() 读取 .env"]
    B --> C["创建 anthropic.Anthropic 客户端<br/>读取 ANTHROPIC_API_KEY / ANTHROPIC_BASE_URL"]
    C --> D["读取 ANTHROPIC_MODEL"]
    D --> E["input('你: ') 获取用户输入"]
    E --> F["client.messages.create<br/>model=MODEL, max_tokens=1000<br/>messages=[user 消息]"]
    F --> G["接收 Message 响应"]
    G --> H["遍历 message.content"]
    H --> I{"block.type == 'text' ?"}
    I -->|"是"| J["打印 [Agent回答]: block.text"]
    I -->|"否"| K["跳过该 block"]
    J --> L["程序结束"]
    K --> H
```

---

## 4. 请求时序

```mermaid
sequenceDiagram
    participant P as Python 程序
    participant E as .env / 环境变量
    participant API as Anthropic Messages API
    P->>E: load_dotenv 读取 ANTHROPIC_API_KEY / BASE_URL / MODEL
    P->>P: input() 读取用户输入
    P->>API: POST messages.create(model, max_tokens=1000, messages=[user])
    API-->>P: Message(content=[TextBlock], stop_reason="end_turn")
    P->>P: 找出 text block 并打印
    P->>P: 程序退出
```

---

## 5. 关键点与边界

1. **只执行一轮**：程序接受一次输入后退出，没有循环。
2. **没有记忆**：`messages` 只包含当前这一条用户消息，模型看不到之前问过什么；而且程序退出后一切消失。
3. **没有系统提示词**：使用模型默认行为。
4. **没有工具**：不能执行命令或读取网页。
5. **环境变量强依赖**：`ANTHROPIC_API_KEY`、`ANTHROPIC_BASE_URL`、`ANTHROPIC_MODEL` 均用 `os.environ[...]` 直接索引，缺失会抛 `KeyError`。
6. **`max_tokens=1000`**：如果回答需要更长输出会被截断。
7. **输入只有一行**：`input()` 按回车结束；空输入也会发出一条空消息。

---

## 6. 运行前置与命令

- `.env` 至少包含：

```dotenv
ANTHROPIC_API_KEY=...
ANTHROPIC_BASE_URL=...
ANTHROPIC_MODEL=...
```

- 依赖：`anthropic`、`python-dotenv`；
- 运行：

```bash
python build-agent-example/code/step01_single_call.py
```

---

## 7. 源码行号锚点

| 行号 | 内容 |
|------|------|
| 1–3 | 导入 `os`、`anthropic`、`load_dotenv` |
| 5 | `load_dotenv()` 读取 `.env` |
| 6–9 | 创建 `anthropic.Anthropic`，显式传入 `ANTHROPIC_API_KEY` 与 `ANTHROPIC_BASE_URL` |
| 10 | 读取 `ANTHROPIC_MODEL` |
| 12 | `input("你: ")` 读取一句用户输入 |
| 14–18 | `client.messages.create(...)`：`max_tokens=1000`，`messages` 只包含当前这一条 user 消息 |
| 20–22 | 遍历 `message.content`，仅打印 `type == "text"` 的 block |

## 8. 输入/输出示例

`.env` 示例：

```dotenv
ANTHROPIC_API_KEY=sk-ant-...
ANTHROPIC_BASE_URL=https://api.anthropic.com
ANTHROPIC_MODEL=claude-sonnet-4-5
```

终端交互（模型具体回复内容由模型决定，以下仅为形态示意）：

```text
你: 你好，请用一句话介绍你自己
[Agent回答]: 你好！我是 Claude，一个乐于助人的 AI 助手。
```

没有循环：程序打印一次回答后立即退出。

## 端到端数据流示例：输入 → 中间产物 → 输出

**场景**：用户在终端问一句"你好，请介绍你自己"。

| 阶段 | 产物 | 示例 |
|------|------|------|
| 输入（环境） | `.env` 加载到 `os.environ` | `ANTHROPIC_MODEL=claude-sonnet-4-5`、`ANTHROPIC_API_KEY=sk-ant-...` |
| 输入（终端） | 变量 `user_input` | `"你好，请介绍你自己"` |
| 请求前中间变量 | `client` 与 `messages` | `messages = [{"role": "user", "content": "你好，请介绍你自己"}]` |
| API 请求体（示意） | `client.messages.create(...)` 实际参数 | `{"model": "claude-sonnet-4-5", "max_tokens": 1000, "messages": [...], "system": 无, "tools": 无}` |
| API 响应（中间产物） | `message` 对象 | `message.content = [TextBlock(text="你好！我是 Claude……")]`；`message.stop_reason = "end_turn"` |
| 输出前处理 | 遍历 `message.content`，取 `block.type == "text"` | 提取文本 `"你好！我是 Claude……"` |
| 最终输出 | 终端打印 | `[Agent回答]: 你好！我是 Claude……` |
| 持久化产物 | 无 | 不保存 `history`，不写任何文件；进程退出即结束 |

**完整轨迹**：

```text
输入: 你: 你好，请介绍你自己
中间: messages = [{"role": "user", "content": "你好，请介绍你自己"}]
中间: API 返回 content=[TextBlock(text="你好！我是 Claude……")], stop_reason="end_turn"
输出: [Agent回答]: 你好！我是 Claude……
结束: 程序退出，无任何磁盘变化（除 .env 的读取外）
```

> 模型回复文本为示意，实际内容由模型生成。

## 9. 静态复核结论

- `ANTHROPIC_API_KEY`、`ANTHROPIC_BASE_URL`、`ANTHROPIC_MODEL` 都用 `os.environ[...]` 直接读取；缺少任意一个都会在启动时抛出 `KeyError`。
- `.env` 依赖 `python-dotenv` 自动从当前工作目录或上层目录加载；如果没有 `.env` 且系统环境变量未设置，也会直接报错。
- 输入使用 `input()`，遇到 `EOFError`（Ctrl-D）或 `KeyboardInterrupt`（Ctrl-C）没有捕获处理。
- 输出只遍历 `message.content` 并打印 text block；如果响应没有 text block（本示例不涉及工具调用，通常会有），不会打印任何内容。
- 未指定 `system`、`tools`，也没有异常重试逻辑；`max_tokens=1000` 限制单次回答长度。

## 10. 小结

这是整个示例系列的起点：**配置 → 输入 → 一次 API 调用 → 打印文本**。后续 step02 在这个基础上加循环，step03 加历史，逐步演进成完整 Agent。

> 说明：本文基于源码静态分析编写，未实际运行脚本验证。
