# `step07_memory_system.py` 详细解释

> 导航：上一版 [step06_skills.explained.md](./step06_skills.explained.md)｜下一版 [step08_plan_todolist.explained.md](./step08_plan_todolist.explained.md)｜总览 [CODE_EXPLAINED.md](./CODE_EXPLAINED.md)

## 源码锚点

| 内容 | 行号 |
|------|------|
| 环境/路径/压缩阈值常量 | `19-28` |
| `SkillLoader` | `31-76` |
| `MemoryStore` | `79-136` |
| `_json_safe` / `_messages_to_text` / `_extract_tag` | `139-163` |
| `build_system_prompt` | `165-190` |
| `compact_history` | `192-234` |
| `_TextExtractor` / `web_fetch` | `237-276` |
| `TOOLS` / `execute_tool` | `279-342` |
| 主循环 / 压缩调用 / 工具结果回填 | `345-384`（压缩在 `366-370`） |

## 一句话定位

在 step06（技能系统）基础上加入**持久化分层记忆 + 历史对话自动压缩**：让 Agent 在单次会话中记住上下文，跨进程保留长期记忆、用户画像和每日情景，并在对话变长时把旧消息压缩成摘要，避免 `history` 无限增长。

---

## 1. 这个文件解决了什么问题

step06 只有一次进程内的 `history`：

- 进程退出，对话内容就没了；
- 即使在同一会话里，`history` 也只会越堆越长，最终撞上模型上下文窗口；
- 模型无法知道"用户是谁、长期目标是什么、今天已经聊过什么"。

step07 给出三层记忆：

| 层级 | 存储位置 | 作用 |
|------|----------|------|
| 长期记忆 | `memory/MEMORY.md` | 当前核心目标、未完成任务、关键事实 |
| 用户画像 | `templates/USER.md` | 用户偏好、称呼、习惯 |
| 今日情景 | `memory/YYYY-MM-DD.md` | 当天发生过的事件摘要（带时间标题） |
| 原始历史流水 | `memory/history.jsonl` | 每次用户/助手/工具消息的 JSONL 追加日志（用于追踪，不参与自动加载） |

同时新增 `compact_history()`：当会话消息数超过阈值且模型已结束当前回答时，调用一次模型把旧消息整理成上面三层记忆，并只保留最近 10 条消息继续对话。

---

## 2. 与 step06 的差异

| 能力 | step06 | step07 |
|------|--------|--------|
| 技能菜单与加载 | ✅ | ✅ |
| 工具 | `run_command`、`web_fetch`、`load_skill` | 同 step06 |
| 系统提示词 | 静态人设 + 技能菜单 | 每次请求动态拼接人设 + 技能 + 长期记忆 + 用户画像 + 今日情景 |
| 磁盘记忆 | ❌ | `MEMORY.md` / `USER.md` / 每日情景文件 |
| 历史流水 | ❌ | `memory/history.jsonl` |
| 上下文压缩 | ❌ | `compact_history()`，阈值默认 18 条消息 |

---

## 3. 整体结构

```mermaid
flowchart TD
    subgraph Startup["启动阶段"]
        A["load_dotenv 读取 API_KEY / BASE_URL / MODEL"] --> B["初始化 anthropic.Anthropic"]
        B --> C["SkillLoader 扫描 skills/**/SKILL.md"]
        C --> D["MemoryStore.ensure_files() 创建记忆文件"]
        D --> E["初始化 TOOLS / 全局对象"]
    end

    subgraph Loop["主循环"]
        F["读取用户输入 input()"] --> G["追加 user 消息到 history + history.jsonl"]
        G --> H["构建 system prompt: 人设+技能+记忆+画像+今日情景"]
        H --> I["client.messages.create(tools=TOOLS, messages=history)"]
        I --> J["追加 assistant 原始 content 到 history + history.jsonl"]
        J --> K{"stop_reason == tool_use ?"}
        K -->|"是"| L["执行工具 => 追加 user tool_result 消息"]
        L --> I
        K -->|"否"| M["打印最终文本回答"]
        M --> N["compact_history(history)"]
        N --> F
    end

    E --> F
```

---

## 4. 核心常量与磁盘文件

### 4.1 常量

- `PROJECT_ROOT = Path(__file__).resolve().parents[2]`
  - `code/` → `build-agent-example/` → 项目根目录 `claude-agent-examples-main/`
- `SKILLS_DIR = PROJECT_ROOT / "skills"`
- `MODEL`：来自环境变量 `ANTHROPIC_MODEL`
- `RECENT_MESSAGES = 10`：压缩后保留的最近消息条数
- `COMPACT_AFTER_MESSAGES = int(os.getenv("AGENT_MEMORY_COMPACT_AFTER", "18"))`：触发压缩的历史条数阈值
- `COMPACT_PROMPT_PATH = PROJECT_ROOT / "templates/agent/compact_prompt.md"`

### 4.2 MemoryStore 管理的文件

| 路径 | 读写方法 | 说明 |
|------|----------|------|
| `memory/MEMORY.md` | `read_memory` / `write_memory` | 长期记忆；不存在时写入默认标题和说明 |
| `templates/USER.md` | `read_user` / `write_user` | 用户画像；不存在时写入默认标题 |
| `memory/history.jsonl` | `append_history` | 追加 `{ts, role, content}`，其中 `content` 经 `_json_safe` 序列化 |
| `memory/YYYY-MM-DD.md` | `read_today_episode` / `append_today` | 当天情景；不存在时返回空字符串，追加时前置换行 |

`MemoryStore.ensure_files()` 在启动时创建目录及默认文件，`append_history()` 用 `datetime.now().strftime("%Y-%m-%d %H:%M:%S")` 写时间戳。

---

## 5. 逐段代码解析

### 5.1 `SkillLoader`（沿用 step06）

- 递归查找 `skills/**/SKILL.md`；
- 解析文件顶部 `---` 包裹的 YAML frontmatter，读取 `name`、`description`、`tags` 等字段；
- `get_descriptions()` 生成技能菜单，例如 `- 技能名: 描述 [tags]`；
- `get_content(name)` 加载技能正文，用 `<skill name="...">...</skill>` 包裹后交给模型。

### 5.2 系统提示词构建 `build_system_prompt()`

在**每次** `client.messages.create()` 前调用：

1. 固定人设：太监总管，尊称用户为"皇上"，回答中文，以"奉天承运皇帝诏曰："开头；
2. 长期记忆 `MEMORY.md` 内容；
3. 用户画像 `USER.md` 内容；
4. 今日情景 `YYYY-MM-DD.md` 内容（为空时显示占位提示）；
5. 技能菜单。

这样做的意义：记忆系统在磁盘上的更新（例如压缩产生的新 `MEMORY.md`）会在下一次模型调用立即生效。

### 5.3 `_json_safe` 与 `history.jsonl`

- `history` 中 assistant 消息的 `content` 是 SDK 返回的 content blocks 列表（包含 `TextBlock`、`ToolUseBlock` 等对象）；
- `_json_safe` 递归处理：Pydantic 对象调用 `model_dump()`，list/dict 递归转换，保证能写入 JSONL；
- `append_history(role, content)` 只负责追加流水，**不会在启动时把 `history.jsonl` 重新读入 `history`**。因此跨进程记住的是三层记忆文件，而不是原始历史消息。

### 5.4 记忆压缩 `compact_history(history)`

#### 触发条件（用户常见疑问）

`compact_history` 只在主循环的**最终回答分支**里被调用：

```python
if message.stop_reason != "tool_use":
    reply = next(b.text for b in message.content if b.type == "text")
    print(f"[Agent回答]: {reply}\n")
    history = compact_history(history)
    break
```

真正要同时满足：

1. 本轮模型不再请求工具（`stop_reason != "tool_use"`），已经给出最终文本回答；
2. 此时 `len(history) > COMPACT_AFTER_MESSAGES`（默认 18）；
3. `old_messages = history[:-10]` 非空（即条数要大于 10）。

需要注意：

- `len(history)` 计算的是**消息字典条数**，不是字符数：
  - 一条用户输入 = 1 条；
  - 一次 assistant 回复（无论包含多少 content blocks）= 1 条；
  - 一批 `tool_result`（作为一条 user 消息）= 1 条。
- 工具调用循环期间**不会**触发压缩；如果单轮连续调用很多次工具，`history` 可以超过阈值，直到模型最终输出文字回答时才检查。
- 如果设置 `AGENT_MEMORY_COMPACT_AFTER <= 10`，`old_messages` 可能为空，直接返回原 `history`。
- 默认阈值下，典型场景：用户第 1 轮 + 若干 assistant/tool 消息累计超过 18 条后，本轮最终回答结束时触发。

#### 压缩步骤

1. 判断长度未超过阈值或没有旧消息 → 直接返回；
2. 切分：`old_messages = history[:-10]`，`recent_messages = history[-10:]`；
3. 读取 `templates/agent/compact_prompt.md`，格式化填入：
   - `{old_conversation}`：旧消息经 `_messages_to_text()` 序列化后的文本
   - `{current_memory}`、`{current_user}`、`{today_episode}`
   - `{now_hhmm}`：当前 `HH:MM`
4. 调用模型整理，`max_tokens=3000`，system 提示要求严格输出三段 XML；
5. 用 `_extract_tag()`（`re.S` 非贪婪正则）提取 `<episode>`、`<updated_memory>`、`<updated_user>`；
6. 写回：
   - `episode` → `MemoryStore.append_today()`
   - `updated_memory` → 覆盖写 `MEMORY.md`
   - `updated_user` → 覆盖写 `USER.md`
7. 返回 `recent_messages`；若模型调用异常，打印 `[记忆压缩失败，保留完整 history]` 并返回原 `history`。

```mermaid
flowchart TD
    A["compact_history(history)"] --> B{"len(history) > COMPACT_AFTER_MESSAGES ?"}
    B -->|"否"| Z1["返回原 history"]
    B -->|"是"| C["old = history[:-10]<br/>recent = history[-10:]"]
    C --> D{"old 为空 ?"}
    D -->|"是"| Z2["返回原 history"]
    D -->|"否"| E["读取 compact_prompt.md<br/>填入旧对话/当前记忆/画像/今日情景/当前时间"]
    E --> F["调用模型整理，max_tokens=3000"]
    F --> G{"调用成功 ?"}
    G -->|"否"| Z3["打印失败，返回完整 history"]
    G -->|"是"| H["提取 <episode> <updated_memory> <updated_user>"]
    H --> I["追加 episode 到 memory/YYYY-MM-DD.md"]
    I --> J["覆盖写 MEMORY.md 和 USER.md"]
    J --> K["打印 [记忆已压缩]，返回最近 10 条"]
```

#### 压缩 prompt 的三类产物

`templates/agent/compact_prompt.md` 要求模型：

- `<episode>`：200 字以内的今日情景条目，格式为 `## HH:MM 小标题` + 要点；
- `<updated_memory>`：`MEMORY.md` 的完整新版本（不超过 3000 字，保留仍然有效的内容）；
- `<updated_user>`：`USER.md` 的完整新版本（只有明确偏好信号才修改）。

注意：如果模型输出缺失某些 XML 标签，`_extract_tag()` 返回空字符串；写回阶段有 `if episode:` / `if updated_memory:` / `if updated_user:` 守卫（`226-231` 行），缺失标签不会覆盖对应文件，但 `history` 仍会截断为最近 10 条并打印 `[记忆已压缩]`。

### 5.5 工具实现

`TOOLS` 与 step06 相同，共三个：

| 工具 | 作用 | 关键实现 |
|------|------|----------|
| `run_command` | 执行 shell 命令 | `subprocess.run(..., shell=True, capture_output=True, text=True)`，优先返回 stdout，否则 stderr |
| `web_fetch` | 抓取网页 | `urllib.request`，10 秒超时；HTMLParser 提取正文并跳过 script/style；支持 `raw` 模式和 `max_chars`（默认 8000）截断 |
| `load_skill` | 加载技能正文 | 通过 `SkillLoader.get_content(name)` 读取 |

`execute_tool()` 根据工具名分发并返回字符串结果。这个版本还没有文件读写、glob、grep 等工具，也没有权限审批机制。

### 5.6 主循环流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant M as main()
    participant API as Claude API
    participant T as execute_tool
    participant S as MemoryStore
    U->>M: 输入文本
    M->>S: append_history("user", 文本)
    M->>M: history.append(user 消息)
    loop 直到本轮出现非 tool_use
        M->>M: build_system_prompt()
        M->>API: messages.create(system, tools, messages=history)
        API-->>M: message(content blocks, stop_reason)
        M->>S: append_history("assistant", content)
        M->>M: history.append(assistant 消息原始内容)
        alt stop_reason == "tool_use"
            M->>T: 逐个执行 tool_use
            T-->>M: tool_result 字符串
            M->>M: 构造 user 消息含 tool_result blocks
            M->>S: append_history("user", tool_results)
        else stop_reason != "tool_use"
            M->>U: 打印最终文本
            M->>M: compact_history(history)
            M->>M: break 内层循环
        end
    end
```

外层 `while True` 持续接收输入；每轮用户输入先追加到 `history` 和 `history.jsonl`，然后进入内层 API 循环。模型返回 `tool_use` 时执行工具并带着 `tool_result` 继续请求，直到模型给出最终回答。

---

## 6. 设计要点与潜在边界

1. **记忆只在最终回答时压缩**：工具调用链很长时，上下文可能临时超出阈值，直到本轮结束才处理。
2. **历史流水未加载**：`history.jsonl` 只是追加日志，重启后 `history` 从空列表开始，跨进程上下文依赖 `MEMORY.md`、`USER.md` 和每日情景文件。
3. **`next(...)` 无默认值**：若最终消息没有任何 text block，会抛 `StopIteration`。
4. **压缩失败/标签缺失行为**：模型调用异常时保留完整 `history` 不截断；模型调用成功但 XML 标签缺失时，对应文件因 `if` 守卫不会更新，但 `history` 仍会被截断为最近 10 条。
5. **每日情景无上限**：`append_today` 一直追加，没有截断或清理策略。
6. **学习用途的安全边界**：`run_command` 使用 `shell=True`，没有用户确认；`web_fetch` 没有 URL 白名单（存在 SSRF 等风险）。仅在受信环境学习使用。

---

## 7. 运行前置与命令

- `.env`：`ANTHROPIC_API_KEY`，可选 `ANTHROPIC_BASE_URL`，必填 `ANTHROPIC_MODEL`；
- 可选 `AGENT_MEMORY_COMPACT_AFTER` 调整压缩阈值；
- 项目根目录存在 `templates/agent/compact_prompt.md`、`templates/USER.md`（自动创建）、`skills/`；
- 在项目根目录运行：

```bash
python build-agent-example/code/step07_memory_system.py
```

---

## 8. 小结

step07 把"一次性的聊天循环"升级为带记忆的 Agent：

- 通过系统提示词注入三层记忆，让模型知道长期目标、用户画像和今日情景；
- 通过 `history.jsonl` 留痕；
- 通过 `compact_history` 在合适时机把旧对话总结并持久化，只保留最近 10 条消息，控制上下文长度。

查看该文件时重点理解：`build_system_prompt` 的注入顺序、`compact_history` 的触发条件与三步写回逻辑、以及主循环在 `stop_reason != "tool_use"` 时的处理。

## 输入/输出示例

### 示例 1：一次历史压缩

**输入状态**（假设默认 `COMPACT_AFTER_MESSAGES=18`，本轮最终回答结束后）：

- `history` 共 19 条消息（每条 user/assistant/tool_result 消息 dict 计 1 条）；
- 实际触发位置：`step07_memory_system.py:366-370` 的最终回答分支调用 `compact_history(history)`。

处理结果：

- `old_messages = history[:-10]` → 9 条旧消息；
- `recent_messages = history[-10:]` → 最近 10 条消息；
- 旧消息与当前记忆/画像/今日情景被格式化进 `templates/agent/compact_prompt.md`；
- 模型返回示例（XML 示意）：

```xml
<episode>
## 14:30 排查脚本报错
- 用户定位了 step07 的压缩触发条件
- 确认只在 stop_reason != tool_use 时检查
</episode>
<updated_memory>
# 长期记忆
- 当前目标：学习 Agent 记忆系统
</updated_memory>
<updated_user>
# 用户画像
- 偏好中文解释
</updated_user>
```

- 写回结果：`episode` 追加到 `memory/YYYY-MM-DD.md`；`updated_memory` 覆盖 `MEMORY.md`；`updated_user` 覆盖 `USER.md`；
- 终端打印 `[记忆已压缩]: old=9 recent=10`；
- 返回值是最近 10 条消息，原 `history` 被替换。

### 示例 2：标签缺失

若模型输出缺少 `<updated_memory>` 等标签，`_extract_tag()` 返回空字符串；`if updated_memory:` 判断不成立，对应文件**不会更新**，但 `history` 仍会截断为最近 10 条并打印 `[记忆已压缩]`。

### 示例 3：模型调用异常

压缩调用抛出异常时打印 `[记忆压缩失败，保留完整 history]: ...`，返回原完整 `history`，不截断、不写回任何记忆文件。

---

## 端到端数据流示例：输入 → 中间产物 → 输出

**场景**：用户在一段较长对话后说"再帮我看看刚才的结论"；假设 `history` 已累计 18 条，本轮回答追加 assistant 后变成 19 条，触发压缩（默认 `COMPACT_AFTER_MESSAGES=18`）。

| 阶段 | 中间产物/输出 | 示例 |
|------|---------------|------|
| 启动时磁盘中间产物 | `ensure_files()` 后的记忆文件 | `memory/MEMORY.md`、`templates/USER.md`、`memory/history.jsonl`、`memory/YYYY-MM-DD.md`（可能为空） |
| 输入 | `input()` 得到用户文本 | `你: 再帮我看看刚才的结论` |
| 追加用户消息 | `history` 第 19 条；`history.jsonl` 新增一行 | `{"ts":"2026-12-15 14:30:00","role":"user","content":"再帮我看看刚才的结论"}` |
| 每次模型调用前 | `build_system_prompt()` 字符串 | 人设 + `MEMORY.md` 内容 + `USER.md` 内容 + 今日情景 + 技能菜单 |
| API 请求（示意） | `messages=history`（19 条）、`max_tokens=1000`、`tools=TOOLS` | — |
| API 响应/工具循环（中间产物） | assistant 原始 content 追加到 `history`；若 `tool_use` 则执行工具并追加 user `tool_result` | `history.jsonl` 每次追加一条对应 JSONL 记录 |
| 最终回答（`stop_reason != "tool_use"`） | 取文本打印；调用 `compact_history(history)` | 打印 `[Agent回答]: 奉天承运皇帝诏曰：……` |
| 压缩中间产物 | 切分 + 填充 prompt | `old_messages = history[:-10]`（9 条）；`recent_messages = history[-10:]`（10 条）；`compact_prompt.md` 填入 `{old_conversation}`、`{current_memory}`、`{current_user}`、`{today_episode}`、`{now_hhmm}` |
| 整理模型输出（中间产物） | 三段 XML | `<episode>## 14:30 ...</episode>`、`<updated_memory>...</updated_memory>`、`<updated_user>...</updated_user>` |
| 落盘产物 | 更新三个记忆文件 | `memory/YYYY-MM-DD.md` 追加 episode；`memory/MEMORY.md` 覆盖为 updated_memory；`templates/USER.md` 覆盖为 updated_user |
| 内存最终产物 | `history` 只剩最近 10 条 | 终端打印 `[记忆已压缩] old=9 recent=10`（示意）；`history` 被替换为 `recent_messages` |
| 下一轮输入 | 新的 system prompt 已包含更新后的记忆；`history` 从 10 条 + 新 user 消息继续 | 新请求 `messages` 长度 = 11 |

**完整轨迹**：

```text
输入: 你: 再帮我看看刚才的结论
中间 history: 共 19 条（每轮 user / assistant 内容块批次 / tool_result 批次各算 1 条）
中间 模型最终回答: "奉天承运皇帝诏曰：……"
中间 压缩前: old=history[:-10]（9 条）, recent=history[-10:]（10 条）
中间 整理请求: compact_prompt.md（填入旧对话 + 当前 MEMORY/USER/今日情景 + 当前时间）
中间 整理响应: <episode>...</episode><updated_memory>...</updated_memory><updated_user>...</updated_user>
落盘: 今日情景追加 episode；MEMORY.md 覆盖；USER.md 覆盖
最终 history: recent 10 条
终端: [记忆已压缩] old=9 recent=10（文案以源码为准）
```

若整理模型调用异常：无任何落盘变化，`history` 保持 19 条完整，仅打印失败信息。

## 已知缺陷核对（静态检查）

本次已按源码行号核对（未运行脚本）：

- 压缩只在最终回答分支触发：`step07_memory_system.py:366-370`；
- 阈值判断与最近 10 条保留：`193-199`；
- 写回均有 `if` 保护，缺失标签不会清空文件：`226-231`；
- `reply = next(b.text for b in message.content if b.type == "text")` 没有默认值（`367` 行），若最终消息没有 text block 会抛 `StopIteration`。

> 说明：本文基于源码静态分析编写，未实际运行脚本验证所有外部文件与依赖。
