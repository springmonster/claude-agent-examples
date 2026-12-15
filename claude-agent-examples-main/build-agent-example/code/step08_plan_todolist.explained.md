# `step08_plan_todolist.py` 详细解释

> 导航：上一版 [step07_memory_system.explained.md](./step07_memory_system.explained.md)｜下一版 [step09_subagent.explained.md](./step09_subagent.explained.md)｜总览 [CODE_EXPLAINED.md](./CODE_EXPLAINED.md)

## 源码锚点

| 内容 | 行号 |
|------|------|
| 路径常量 | `20-23` |
| `SkillLoader` | `25-69` |
| `MemoryStore`（只读） | `72-113` |
| `_TextExtractor` / `web_fetch` | `127-170` |
| Todo 状态常量 / `render_todos` / `update_todos` | `172-209` |
| `build_system_prompt` | `211-241` |
| `TOOLS`（含 `update_todos`） | `243-314` |
| 主循环 / 未完成计划提醒 / 工具分发 | `316-402`（提醒在 `338-361`） |

## 一句话定位

在 step07（记忆系统）基础上**去掉自动记忆压缩，加入 TodoList 计划工具与"未完成待办自动催办"机制**：让 Agent 先列出步骤、逐项推进，并在模型试图提前结束时检查计划是否仍有未完成项。

---

## 1. 这个文件解决了什么问题

前一个版本有两个问题：

1. 复杂任务中，模型容易直接给结论，缺少明确的执行计划和进度跟踪；
2. 模型有时声称完成但待办未闭环。

step08 通过一个全局 `TODOS` 列表 + `update_todos` 工具，把计划显式化：

- 模型需要一次性提交完整待办列表；
- 每项有 `pending / in_progress / completed` 状态；
- 同时只允许一个 `in_progress`；
- 当模型输出最终回答但仍有未完成待办时，主循环会追加一条提醒消息并**让本轮继续**，直到全部完成或模型不再调用计划工具。

另外，本文件对 step07 做了精简：`MemoryStore` 只保留读取与追加历史，不再提供写入 `MEMORY.md`、`USER.md`、情景文件的方法，也不再包含 `compact_history`。

---

## 2. 与 step07 的差异

| 能力 | step07 | step08 |
|------|--------|--------|
| 系统提示词注入长期记忆/画像/今日情景 | ✅ | ✅ |
| 历史流水 `history.jsonl` | ✅ | ✅ |
| 写入/更新 `MEMORY.md`、`USER.md`、每日情景 | ✅ | ❌（只读） |
| `compact_history` 压缩 | ✅ | ❌ |
| TodoList 计划工具 | ❌ | ✅ `update_todos` |
| 未完成待办自动提醒继续 | ❌ | ✅ |
| `max_tokens` | 1000 | 20000 |
| 工具 | `run_command`、`web_fetch`、`load_skill` | 上述 + `update_todos` |

---

## 3. 整体结构

```mermaid
flowchart TD
    subgraph Init["启动阶段"]
        A["读取 .env 与模型配置"] --> B["SkillLoader 加载技能菜单"]
        B --> C["MemoryStore.ensure_files()"]
        C --> D["准备 TOOLS: run_command/web_fetch/load_skill/update_todos"]
    end

    subgraph Outer["外层循环：每一轮用户输入"]
        E["input() 获取用户输入"] --> F["追加 user 消息到 history 和 history.jsonl"]
        F --> G["内层调用模型"]
    end

    subgraph Inner["内层循环"]
        G --> H["client.messages.create(max_tokens=20000, system, tools, messages=history)"]
        H --> I["追加 assistant 原始内容到 history 和 history.jsonl"]
        I --> J{"stop_reason == tool_use ?"}
        J -->|"是"| K["遍历 tool_use blocks"]
        K --> L["分发 web_fetch / run_command / load_skill / update_todos"]
        L --> M["追加含 tool_result 的 user 消息"]
        M --> H
        J -->|"否"| N["取出最终文本并打印"]
        N --> O{"TODOS 非空且有未完成项 ?"}
        O -->|"是"| P["打印计划提醒<br/>追加以 rendered 待办为内容的 user 消息"]
        P --> H
        O -->|"否"| Q{"TODOS 非空且全部完成 ?"}
        Q -->|"是"| R["打印全部办妥并清空 TODOS"]
        Q -->|"否"| S["结束本轮"]
        R --> S
        S --> E
    end
```

---

## 4. 核心数据结构

### 4.1 记忆文件（只读注入）

`MemoryStore` 方法：

- `ensure_files()`：创建 `memory/` 目录、`MEMORY.md`、`history.jsonl`、`templates/USER.md`；
- `append_history(role, content)`：追加 JSONL 历史记录；
- `read_memory()`：读 `MEMORY.md`；
- `read_user()`：读 `templates/USER.md`；
- `read_today_episode()`：读 `memory/YYYY-MM-DD.md`，不存在返回空字符串。

`build_system_prompt()` 仍把人设、长期记忆、用户画像、今日情景、技能菜单拼接进 system prompt，并在每次 API 调用前重新生成。

### 4.2 TodoList 全局状态

```python
TODOS: list[dict] = []
VALID_STATUS = {"pending", "in_progress", "completed"}
STATUS_ICON = {"pending": "[ ]", "in_progress": "[~]", "completed": "[x]"}
```

每一项的结构：

```json
{"id": 1, "content": "整理需求文档", "status": "in_progress"}
```

### 4.3 `update_todos` 工具 schema

- 工具名：`update_todos`
- 参数 `todos`：对象数组，每项含：
  - `id`（integer）
  - `content`（string）
  - `status`（enum: `pending` / `in_progress` / `completed`）
- 三个字段都 `required`；
- 描述强调每次提交**完整列表**，而不是增量更新。

---

## 5. 关键函数解析

### 5.1 `render_todos()`

- `TODOS` 为空时返回占位文本（如"当前没有计划"）；
- 否则按顺序输出类似：

```text
[~] #1 整理需求文档
[ ] #2 编写示例代码
[x] #3 核对结果
```

### 5.2 `update_todos(todos)`

处理流程：

1. 遍历传入的 `todos`，`enumerate(..., start=1)`；
2. 跳过 `content` 为空或纯空白的项；
3. `id` 缺省时使用当前序号；
4. `status` 缺省或不在 `VALID_STATUS` 中时回退为 `pending`；
5. 统计 `in_progress` 数量，若大于 1：
   - 打印错误；
   - **不修改**原 `TODOS`；
   - 返回错误字符串给模型；
6. 全部合法时替换全局 `TODOS`；
7. 打印 `[计划已更新]` 和格式化后的列表；
8. 返回汇总：总数、已完成、进行中、待处理，以及 `render_todos()` 文本。

```mermaid
flowchart TD
    A["update_todos(todos)"] --> B["遍历每个 item，序号作为默认 id"]
    B --> C{"content 为空 ?"}
    C -->|"是"| D["跳过该项"]
    C -->|"否"| E{"status 合法 ?"}
    E -->|"否"| F["status = pending"]
    E -->|"是"| G["保留 status"]
    F --> H["加入 cleaned 列表"]
    G --> H
    D --> I["统计 in_progress 数量"]
    H --> I
    I --> J{"in_progress > 1 ?"}
    J -->|"是"| K["返回错误，不修改 TODOS"]
    J -->|"否"| L["TODOS = cleaned"]
    L --> M["打印 [计划已更新] 与渲染结果"]
    M --> N["返回数量汇总文本"]
```

### 5.3 提示词中的"行事规矩"

系统提示词要求模型：

- 多步骤任务先用 `update_todos` 写出完整、有顺序的计划；
- 同一时刻只能有一项 `in_progress`；
- 完成一项后更新为 `completed`，再开始下一项；
- 简单问答不需要建计划；
- 需要特定能力时先 `load_skill` 查看技能说明。

### 5.4 工具实现（沿用 step07）

- `web_fetch`：抓取网页，提取文本或返回原始 HTML，支持截断；
- `run_command`：执行 shell 命令并返回输出；
- `load_skill`：返回技能正文；
- `update_todos`：调用上面的函数。

工具调用在主循环中通过遍历 `tool_use` block 内联分发，没有独立的 `execute_tool` 风格函数；未知工具会返回错误提示。所有 `tool_result` 按原始顺序打包成一条 user 消息加入 `history` 和 `history.jsonl`。

---

## 6. 主循环流程细节

### 6.1 模型最终回答时的分支

```python
if message.stop_reason != "tool_use":
    reply = next((b.text for b in message.content if b.type == "text"), "")
    print(f"[Agent回答]: {reply}\n")

    if TODOS:
        unfinished = [t for t in TODOS if t["status"] != "completed"]
        if unfinished:
            print("[计划尚未办妥，继续执行...]")
            print(render_todos())
            reminder_message = {
                "role": "user",
                "content": "当前计划尚未全部完成：\n" + render_todos()
                + "\n请继续逐项执行，并把进度更新到 update_todos。"
            }
            history.append(reminder_message)
            MEMORY.append_history("user", reminder_message["content"])
            continue
        else:
            print("[最终计划状态 - 全部办妥]")
            print(render_todos())
            TODOS = []
            break
    break
```

含义：

- 有未完成待办：不结束本轮，自动以"用户提醒"的身份把未完成计划再次推给模型；
- 全部完成：打印最终计划并清空 `TODOS`；
- 没有计划：直接结束本轮。

### 6.2 计划状态机

```mermaid
stateDiagram-v2
    [*] --> 无计划
    无计划 --> 有待办: update_todos 创建计划
    有待办 --> 有待办: 更新状态 / 新增项 / 删除项
    state 有待办 {
        [*] --> pending
        pending --> in_progress: 开始执行
        in_progress --> completed: 完成
        completed --> pending: 重新打开
    }
    有待办 --> 未完成提醒: 模型输出最终回答但仍有非 completed 项
    未完成提醒 --> 有待办: 追加提醒消息后继续调用模型
    有待办 --> 无计划: 所有项 completed，清空 TODOS
```

---

## 7. 设计要点与潜在边界

1. **自动催办没有重试上限**：如果模型始终输出最终回答却不去更新 `TODOS`，`continue` 会反复触发。`shortcut: 未限制自动续跑次数，需要时引入 max_reminders`。
2. **状态可信度**：`completed` 由模型自行申报，运行时没有校验任务是否真的完成。
3. **计划仅进程内保存**：`TODOS` 是内存全局变量，退出进程即消失；同一进程内如果用户开启新话题而上一计划未完成，提醒会在后续轮次继续出现。
4. **`update_todos` 整批拒绝**：多于一个 `in_progress` 时整次更新丢弃，模型必须重新提交完整列表。
5. **无记忆压缩**：相比 step07，`history` 不再被压缩，长对话依赖模型上下文窗口。
6. **工具安全边界**：仍有 `shell=True` 和 `web_fetch` 任意 URL 抓取，无权限确认逻辑。

---

## 8. 运行前置与命令

- `.env`：`ANTHROPIC_API_KEY`（可选 `ANTHROPIC_BASE_URL`）、`ANTHROPIC_MODEL`；
- 项目根目录存在 `skills/`、`templates/USER.md`、`memory/MEMORY.md`（不存在会自动创建）；
- 在项目根目录运行：

```bash
python build-agent-example/code/step08_plan_todolist.py
```

---

## 9. 小结

step08 的核心变化是"让 Agent 有显式的执行计划"：

- `TODOS` + `update_todos` 把计划变成可校验的结构化状态；
- 主循环在模型提前结束时检查未完成待办，自动追加提醒并继续执行；
- 相比 step07 精简了记忆写入与压缩，专注于计划执行闭环。

## 输入/输出示例

### 示例 1：正常更新计划

模型发起工具调用：

```json
{
  "todos": [
    {"id": 1, "content": "阅读源码", "status": "completed"},
    {"id": 2, "content": "撰写解释文档", "status": "in_progress"},
    {"id": 3, "content": "复核流程图", "status": "pending"}
  ]
}
```

`update_todos()` 返回的内容包含：各状态数量汇总 + `render_todos()` 文本，例如：

```text
[计划已更新] 共 3 项（完成 1 / 进行中 1 / 待办 1）
[~] #2 撰写解释文档
[ ] #3 复核流程图
[x] #1 阅读源码
```

（渲染顺序以 `TODOS` 列表顺序为准；上面只示意内容构成。）

### 示例 2：非法更新（两个 in_progress）

```json
{
  "todos": [
    {"id": 1, "content": "任务 A", "status": "in_progress"},
    {"id": 2, "content": "任务 B", "status": "in_progress"}
  ]
}
```

`update_todos()` 检测到 `in_progress` 数量大于 1，返回错误字符串并**保持原 `TODOS` 不变**（`step08_plan_todolist.py:184-209`，校验在 `190` 行附近）。

### 示例 3：未完成计划的自动催办

模型输出最终回答后，主循环检查 `TODOS`（`338-361`）。若 `#2` 仍为 `in_progress`，终端会打印：

```text
[计划尚未办妥，继续执行...]
[~] #2 撰写解释文档
...
```

并向 `history` 追加一条 user 提醒消息：

```text
差事尚未办妥，以下任务仍未完成，请按计划继续执行，并按规矩更新 todolist 状态：
[~] #2 撰写解释文档
...
```

然后 `continue`，重新调用模型，直到全部 `completed` 或模型更新计划。全部完成后打印 `[最终计划状态 - 全部办妥]` 并执行 `TODOS = []`。

### 示例 4：工具调用返回

`tool_use` 的 `content` 会被包装为：

```json
{"type": "tool_result", "tool_use_id": "<block.id>", "content": "<工具返回字符串>"}
```

多个工具结果组成一条 `role="user"` 消息追加到 `history` 和 `history.jsonl`（`394-402`）。

---

## 端到端数据流示例：输入 → 中间产物 → 输出

**场景**：用户要求完成两件事："先阅读 README，再写一份总结"。

| 阶段 | 中间产物/输出 | 示例 |
|------|---------------|------|
| 输入 | 用户消息追加 `history`/`history.jsonl`；`TODOS` 初始为 `[]` | `history = [user("先阅读 README，再写一份总结")]` |
| 第 1 次响应 | 模型调用 `update_todos` 提交完整计划 | `tool_use {"name":"update_todos","input":{"todos":[{"id":1,"content":"阅读 README","status":"in_progress"},{"id":2,"content":"写总结","status":"pending"}]}}` |
| `update_todos` 处理 | 全局变量 `TODOS` 被替换；返回汇总文本作为 tool_result | `TODOS = [{"id":1,"content":"阅读 README","status":"in_progress"},{"id":2,"content":"写总结","status":"pending"}]`；打印 `[计划已更新]`；tool_result 包含数量汇总和渲染列表 |
| 下一轮响应 | 模型完成第 1 项后可能只输出最终回答，或先调用工具更新状态 | 假设模型先给最终回答，此时 `TODOS` 中 #1 仍非 completed |
| 最终回答检查（中间产物） | 主循环发现未完成项，不结束本轮，追加一条 user 提醒消息 | `history` 新增 `user("当前计划尚未全部完成：\n[~] #1 ...\n[ ] #2 ...\n请继续逐项执行，并把进度更新到 update_todos。")`（实际文案以源码为准） |
| 继续循环（中间产物） | 下一次请求的 `messages` 包含提醒；模型调用 `update_todos` 更新状态 | `TODOS` 变为 2 项均 `completed`；`tool_result` 返回新汇总 |
| 最终回答 | 模型输出总结文本；主循环检查 `TODOS` 全部完成 | 打印 `[最终计划状态 - 全部办妥]`（示意）+ 渲染列表；随后 `TODOS = []` |
| 最终输出/持久化 | 终端打印；`history.jsonl` 追加所有消息；`TODOS` 仅内存 | 进程退出后计划清空，不写计划文件 |

**完整轨迹**：

```text
输入: 你: 先阅读 README，再写一份总结
中间 history: 1 条 user 消息
中间 模型响应: tool_use update_todos(todos=[1:in_progress, 2:pending])
中间 TODOS: [1:in_progress, 2:pending]
中间 tool_result: 计划已更新 + 数量汇总 + 渲染文本
中间 模型最终回答1: "已完成第一部分……"
中间 主循环检查: TODOS 仍有 pending/in_progress -> 追加 user 提醒消息到 history，continue 内层循环
中间 模型响应2: tool_use update_todos(todos=[1:completed, 2:completed])
中间 TODOS: [1:completed, 2:completed]
中间 tool_result2: 计划全部完成汇总
输出 模型最终回答2: 总结正文
输出 主循环: [最终计划状态 - 全部办妥] + 列表；TODOS = []
持久化: history.jsonl 记录全部 user/assistant/tool 消息（仅读取 MEMORY/USER/今日情景，不写回）
```

## 已知缺陷核对（静态检查）

本次已按源码行号核对（未运行脚本）：

- 本文件没有 `execute_tool` 函数，主循环内联分发四个工具（`363-398`）；
- 自动催办 `continue` 没有重试上限（`356` 行位于 `if unfinished` 分支内）；
- `TODOS` 为全局变量，退出进程后不保留；
- 记忆只读：`MemoryStore` 无 `write_memory` / `write_user` / `append_episode`，无 `compact_history`（`72-113`）。

> 说明：本文基于源码静态分析编写，未实际运行脚本验证。
