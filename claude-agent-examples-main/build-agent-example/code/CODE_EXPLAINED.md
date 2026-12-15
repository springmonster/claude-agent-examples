# build-agent-example/code 代码解释文档

本目录是一套**从零构建 Claude 风格 Agent 的教学代码**。每个 `stepNN_*.py` 都是**可独立运行的完整脚本**：后一步把前一步的能力复制进来再叠加新能力，因此文件之间会有大量重复的基础代码（SkillLoader、MemoryStore、工具分发等），这是为了教学清晰而刻意保留的。

所有脚本共用同一套环境约定：

- `.env` 中配置 `ANTHROPIC_API_KEY`、`ANTHROPIC_MODEL`（多数脚本也读 `ANTHROPIC_BASE_URL`）
- 项目根目录为 `claude-agent-examples-main/`，通过 `Path(__file__).resolve().parents[2]` 定位
- `skills/*/SKILL.md` 是技能目录，`templates/USER.md` 是用户画像模板，`memory/` 是持久记忆目录
- 交互方式统一为控制台 `input("你: ")`，模型返回被渲染成 `[Agent回答]`

## 总览：每一步解决了什么问题

| 文件 | 新增解决的核心问题 | 关键机制 |
|---|---|---|
| `step01_single_call.py` | 最小可用：发一次请求、打印回答 | `client.messages.create` |
| `step02_loop_no_memory.py` | 可持续对话（但每轮无记忆） | `while True` 交互循环 |
| `step03_history.py` | 让模型记住上下文 | `history` 列表回传全部消息 |
| `step04_system_prompt.py` | 让模型拥有固定人设/规则 | `system=SYSTEM_PROMPT` |
| `step05_tool_use.py` | 让模型能调用外部工具 | `tools` 定义 + `tool_use`/`tool_result` 内循环 |
| `step06_skills.py` | 按需加载领域知识，避免塞满 prompt | 扫描 `SKILL.md` 只放描述，`load_skill` 读正文 |
| `step07_memory_system.py` | 跨会话长期记忆 + 上下文压缩 | `MEMORY.md`/`USER.md`/每日情景 + XML 压缩 |
| `step08_plan_todolist.py` | 多步骤任务规划与持续推进 | `update_todos` + 未完成自动催办 |
| `step09_subagent.py` | 隔离探索型任务的上下文 + 并发 | `dispatch_subagent` 独立循环、角色白名单、线程池并发 |
| `step10_agent_team.py` | 需要长期协作的固定队友 | 持久线程 + 文件 inbox 消息总线 + 状态管理 |
| `step11_mcp.py` | 接入外部 MCP 生态的工具 | stdio MCP 客户端、动态工具注册 |
| `step12_hooks.py` | 运行时治理：权限、审计、截断、质量门禁 | 四层 Hook 模型（Event→Matcher→Handler→Decision） |
| `sp_mcp-skill-tool.py` | 用做菜场景对比 MCP / Skill / Tool 三层分工 | 自造 MCP Server/Client + Skill 菜单 + 内置工具 |

---

## step01_single_call.py — 最小单次调用

**解决什么问题**：验证 SDK 能跑通，建立 Agent 的最基本形态——用户输入进、模型文本出。

**代码流程**：
1. `load_dotenv()` 读取环境变量，创建 `anthropic.Anthropic(api_key, base_url)`，读 `MODEL`。
2. `input("你: ")` 获取用户输入。
3. `client.messages.create(model, max_tokens=1000, messages=[用户消息])` 调一次模型。
4. 遍历 `message.content`，只打印 `block.type == "text"` 的文本。

**特点/局限**：无循环、无历史、无系统提示、无工具；每次运行只回答一句话。

---

## step02_loop_no_memory.py — 循环对话（无记忆）

**解决什么问题**：让交互持续进行，不必每次重新启动脚本。

**代码流程**：与 step01 完全相同，只是把输入和调用包进 `while True`。

**局限**：每次 `messages` 里只有当前这句话，模型看不到之前聊过什么（真·失忆）。

---

## step03_history.py — 加入对话历史

**解决什么问题**：让模型拥有多轮上下文，实现真正连续的聊天。

**代码流程**：
1. 初始化 `history = []`。
2. 每轮把用户输入以 `{"role": "user", "content": ...}` 追加进 `history`。
3. 调用时把整个 `history` 作为 `messages` 传入。
4. 从返回内容里取第一段文本作为 `reply` 打印，并以 `{"role": "assistant", "content": reply}` 追加回 `history`。

**关键点**：这就是最原始的"会话记忆"——纯内存、随进程消失、随轮数增长。

---

## step04_system_prompt.py — 注入系统提示

**解决什么问题**：给模型稳定的身份、语气和输出格式约束，而不是每轮靠用户提醒。

**代码流程**：在 step03 基础上：
1. 定义 `SYSTEM_PROMPT`（太监总管人设：尊称"皇上"、固定前缀"奉天承运皇帝诏曰"、中文回复）。
2. 每次 `messages.create` 时传入 `system=SYSTEM_PROMPT`。

**关键点**：`system` 参数不进入 `history`，始终作为最高层指令生效，每轮都会带上但不会占用/污染对话列表。

---

## step05_tool_use.py — 第一次工具调用

**解决什么问题**：让模型可以"动手"——请求执行 shell 命令，看到结果后再回答。这是 Agent 与普通聊天机器人的分水岭。

**代码流程**：
1. 定义 `TOOLS`：一个 `run_command` 工具，带 JSON Schema 描述参数 `command`。
2. 实现本地函数 `run_command(command)`：`subprocess.run(command, shell=True, capture_output=True, text=True)`，返回 stdout（为空则退回 stderr）。
3. 外层循环读用户输入并追加 `history`。
4. 内层循环（**核心 Agent Loop**）：
   - 调模型，传 `system` + `tools` + `history`。
   - 把整条 assistant 消息对象 `message.content` 原样追加进 `history`（保留 `tool_use` block）。
   - 若 `message.stop_reason != "tool_use"`：取文本打印并 `break` 结束本轮。
   - 若为 `tool_use`：遍历 content 中每个 `tool_use` block，打印命令、执行、打印输出，生成 `{"type": "tool_result", "tool_use_id": block.id, "content": output}`，作为一条 `role: "user"` 消息追加回 `history`，然后继续下一轮模型调用。

**关键点/风险**：模型可以一遍遍要求调用工具，直到自己给出最终文本；`shell=True` 直接执行任意命令，无任何安全约束（后续 step12 才有 Hook 拦截）。

---

## step06_skills.py — Skill 系统

**解决什么问题**：领域知识（比如"红烧肉做法"）很长，全塞进 system prompt 既贵又乱。解法是**渐进式披露**：系统提示只列技能名称+描述，模型判断需要时再调 `load_skill` 取完整正文。

**核心组件 `SkillLoader`**：
- `_load_all()`：递归扫描 `SKILLS_DIR` 下所有 `SKILL.md`，用正则解析 YAML frontmatter（`---` 包裹的元数据）与正文 body，按 `meta["name"]` 存入 `self.skills`。
- `get_descriptions()`：拼出 `- 名称: 描述 [tags]` 菜单文本。
- `get_content(name)`：返回 `<skill name="...">正文</skill>`；名称不存在时返回可用列表的错误提示。

**工具集**：
- `run_command`：同 step05。
- `web_fetch`：`urllib.request` 抓网页（10 秒超时，伪装 User-Agent）；`extract_mode="text"` 时用自定义 `HTMLParser`（`_TextExtractor`）跳过 `script/style`、在块级标签处换行提取纯文本；`raw` 返回原始 HTML；结果截断到 `max_chars`。
- `load_skill`：按 `skill_name` 读取完整技能正文。

**代码流程**：
1. 启动时 `SKILL_LOADER = SkillLoader(SKILLS_DIR)`，把 `get_descriptions()` 嵌入 `SYSTEM_PROMPT`（提示模型遇到不熟悉专题先调 `load_skill`）。
2. 外层输入循环 + 内层 Agent Loop（同 step05）。
3. 遇到 `tool_use` 时按 `block.name` 分支调用 `web_fetch` / `run_command` / `load_skill`，未知工具返回错误文本，统一包装成 `tool_result` 追加回 `history`。

**关键点**：技能正文只有被模型主动选中后才进入上下文；技能目录定位在项目根 `skills/`。

---

## step07_memory_system.py — 记忆系统 + 上下文压缩

**解决什么问题**：`history` 只在本次进程有效且会无限膨胀。step07 引入**跨会话持久记忆**（长期记忆、用户画像、每日情景）和**历史压缩**（超长时调用模型把旧对话蒸馏进记忆文件）。

**`MemoryStore` 管理的四类数据**：
| 数据 | 位置 | 作用 |
|---|---|---|
| 长期记忆 | `memory/MEMORY.md` | 跨会话稳定的世界/任务事实 |
| 用户画像 | `templates/USER.md` | 关于用户的偏好、身份等 |
| 对话归档 | `memory/history.jsonl` | 每条消息按时间追加一行 JSON（只写不读，用于审计/回放） |
| 今日情景 | `memory/YYYY-MM-DD.md` | 每日压缩出的情景记忆 |

主要方法：`ensure_files()` 懒创建目录/文件；`append_history()` 用 `_json_safe` 把 SDK 对象转成可 JSON 序列化结构后追加；`read/write_memory`、`read/write_user`、`read_today_episode`、`append_episode`。

**动态系统提示 `build_system_prompt()`**：每轮调用前重新读取三份记忆文件并拼进 `SYSTEM_PROMPT`（长期记忆、用户画像、今日情景、技能菜单），保证模型看到最新记忆。

**压缩流程 `compact_history(history)`**：
1. 仅当 `len(history) > COMPACT_AFTER_MESSAGES`（环境变量 `AGENT_MEMORY_COMPACT_AFTER`，默认 18）才触发。
2. 切分：`old = history[:-10]`，`recent = history[-10:]`（`RECENT_MESSAGES = 10` 保留最近对话原文）。
3. 读取 `templates/agent/compact_prompt.md`，用 `old_conversation`、`current_memory`、`current_user`、`today_episode`、`now_hhmm` 格式化出压缩提示词。
4. 用独立 system（"你是记忆整理员…严格输出 XML"）调一次模型，`_extract_tag` 解析 `<episode>`、`<updated_memory>`、`<updated_user>`。
5. 分别追加到今日情景文件、覆写 `MEMORY.md`、覆写 `USER.md`；返回 `recent` 作为新的 `history`。
6. 任何异常打印提示并**原样返回完整 history**（压缩失败不丢数据）。

**主循环**：
- 用户消息与每条 assistant / tool_result 消息都调用 `MEMORY.append_history` 落盘。
- 内层工具循环同 step06（工具逻辑抽成 `execute_tool(block)`）。
- 本轮结束（打印最终回答）后执行 `history = compact_history(history)`。
- 注意：工具调用时每轮都会重新 `build_system_prompt()`，因此压缩后的记忆会立即反映到后续上下文。

---

## step08_plan_todolist.py — 计划与 TODO 清单

**解决什么问题**：多步骤复杂任务中模型容易漏步骤、半途而废。通过把计划外化为可读写的 todo 列表，并让代码在未完成时自动催办，强制任务闭环。

**TODO 机制**：
- 全局 `TODOS: list[dict]`，每项 `{id, content, status}`，状态合法值 `pending / in_progress / completed`（显示图标 `[ ] / [~] / [x]`）。
- `render_todos(todos)`：生成终端可读列表。
- `update_todos(todos)`：**全量覆盖**语义；清理空 content；非法 status 归为 pending；校验"同一时间最多一个 `in_progress`"，违反直接返回错误字符串让模型重规划；更新后打印并返回统计摘要 + 当前列表。

**工具与提示**：
- 在 step07 工具基础上新增 `update_todos`（数组参数，每项需 id/content/status）。
- `build_system_prompt()` 新增【行事规矩】：多步骤任务先 `update_todos` 拆解，执行时先把当前步置 `in_progress`，完成置 `completed`；简单问答不必建列表；不熟悉专题先 `load_skill`。

**主流程的新增逻辑（关键）**：
1. 正常 Agent Loop，所有消息照常追加 `history` 和 `MEMORY.append_history`。
2. 当模型结束本轮（`stop_reason != "tool_use"`）打印回答后：
   - 若有 `TODOS` 且存在未完成项：打印提示，追加一条 **user 提醒消息**（"差事尚未办妥…请按计划继续执行…"）到 `history`/归档，然后 `continue` 回到内层循环继续调用模型。
   - 若全部完成：打印最终计划状态并 `TODOS = []` 清空，再 `break` 结束本轮用户请求。
   - 无 TODO 直接 `break`。
3. 其他工具分发同 step07，`update_todos` 单独分支。

**关键点**：`max_tokens` 提高到 20000；催办循环由**代码**驱动，不依赖模型自觉。

---

## step09_subagent.py — 子代理（Subagent）

**解决什么问题**：探索型任务（抓多个网页、批量跑命令、搜索文件）会在主对话里产生大量中间信息，污染主上下文且串行慢。办法是派"一次性小太监"在**独立上下文**里干活，只把最终文字总结带回主对话；多个互不依赖的任务还可**并发**。

**基础工具的扩充**：
- 把工具元数据整理成 `_TOOL_SCHEMAS` 字典；统一分发函数 `execute_basic_tool(block, prefix)`，通过 `prefix` 在终端区分主/子输出。
- 新增工具：`read_file`、`write_file`（自动建父目录、覆盖写）、`glob`（`Path(".").glob`）、`grep`（调用系统 `grep -r` 搜 `.py/.md`）。
- 保留 `run_command`、`web_fetch`、`load_skill`。

**子代理身份 `SUBAGENT_SPECS`**（5 种，身份写在 system prompt，**工具白名单在代码里强制**）：

| 类型 | 定位 | 允许工具 | 最大轮数 |
|---|---|---|---|
| `xiaohuangmen` | 轻量只读跑腿 | run_command, read_file, glob, grep | 8 |
| `sili_suitang` | 只读文书/代码归纳 | load_skill, read_file, glob, grep | 12 |
| `dongchang_tanshi` | 只读外部查访/抓网页 | run_command, web_fetch, load_skill, read_file, glob, grep | 15 |
| `shangbao_dianbu` | 只读盘点/核对 | run_command, read_file, glob, grep | 12 |
| `neiguan_yingzao` | 可读写可执行（默认） | 全部 7 个基础工具 | 20 |

- `build_subagent_prompt(title, duty, boundary)` 生成子代理人设（不要求"奉天承运"前缀、只回禀结论、不能再派子代理）。
- `resolve_subagent_type` 对未知/空类型回退到 `neiguan_yingzao`。

**`run_subagent(task, agent_type, purpose, max_turns)` 流程**：
1. 解析身份，取出 `spec`、轮数上限、**按白名单筛选** `tools` 列表（这是真正的权限边界）。
2. `messages = [{"role": "user", "content": task}]` —— 全新独立上下文。
3. 最多 `turns` 轮循环：调模型（独立 system + tools）；追加 assistant 消息；若不是 `tool_use` 则取最终文本作为汇报返回主 Agent；否则对每个 `tool_use` 调 `execute_basic_tool` 并追加 `tool_result`。
4. 超轮数返回"（小太监未能在限定回合内办妥差事）"。

**主 Agent 新增**：
- 工具 `dispatch_subagent({task, agent_type, purpose})`；系统提示新增规则 5/6：探索型差事派子代理、互不依赖可同时派遣，并列出身份选择指引。
- 主循环在拿到 `tool_use` 后先拆分：
  - `other_blocks`（普通工具）：顺序执行（含 `update_todos`）。
  - `dispatch_blocks`：1 个直接 `run_subagent`；多个用 `ThreadPoolExecutor(max_workers=数量)` **并发放置**；每个结果打印"主上下文压缩"提示。
- 最后按**原始 tool_blocks 顺序**从 `results_map` 组装 `tool_results`（保证与模型发出的 `tool_use_id` 一一对应），追加 `history` 与归档。
- 记忆、TODO 机制沿用 step08。

**关键点**：子代理内部消息完全不进入主 `history`，主上下文只得到一小段总结；并发执行时 `run_subagent` 内部各自维护局部 `messages`，共享的只有只读配置和打印输出。

---

## step10_agent_team.py — Agent Team（持久队友）

**解决什么问题**：子代理是"办完即散"的临时工；有些任务需要固定成员（coder/reviewer 等）跨多轮反复协作、互相通信。step10 引入**持久队友线程 + 基于文件的 inbox 消息总线 + 队友状态机**。

**消息协议与 `MessageBus`**：
- 合法消息类型 `VALID_MSG_TYPES`：`message`、`broadcast`、`shutdown_request`、`shutdown_response`、`plan_approval_response`。
- 存储：`.team/inbox/<成员名>.jsonl`（`TEAM_DIR = code/.team`）。
- `send(sender, to, content, msg_type, extra)`：校验类型后追加一行 JSON（含 from/content/timestamp）。
- `read_inbox(name)`：逐行解析 JSONL，**读取后清空文件**（消费语义）；坏行会转成 system 错误消息。
- `broadcast(sender, content, teammates)`：给除自己外的所有成员各发一条 `broadcast`。

**`TeammateManager`**：
- 持久化配置 `.team/config.json`：`{team_name, members: [{name, role, status}]}`。
- 状态：运行态 `working/idle`（本进程线程活着）、终态 `offline/shutdown`。
- 启动时 `_mark_stale_members_offline()`：上次进程留下的 `idle/working` 一律改成 `offline`（旧线程已不存在，避免误导）。
- `spawn(name, role, prompt)`：
  - 校验 name；若成员已存在且线程仍存活 → 把 prompt 投入其 inbox，更新 role/status 并返回；
  - 若存在但线程不在了（如 offline）→ 更新 role/status 并重新创建线程；
  - 不存在 → 追加成员并启动一个 **daemon 线程** 跑 `_teammate_loop`。
- `_teammate_loop(name, role, prompt)`（队友主循环）：
  1. 构造队友 system prompt（固定队友身份、可收发 inbox、收到 shutdown_request 可退出）。
  2. 初始 `messages = [{"role": "user", "content": prompt}]`，`has_work = True`。
  3. 无限循环：
     - `BUS.read_inbox(name)`；若含 `shutdown_request` → 回发 `shutdown_response`，状态置 `shutdown`，线程退出。
     - 否则把每条消息包装成 `<inbox>...</inbox>` 的 user 消息追加进自己的 `messages`，置 `has_work=True`。
     - 若无工作：状态置 `idle`，`sleep(1)` 继续轮询。
     - 有工作：置 `working`，内层最多 20 轮模型调用（异常时向 lead 发错误消息并回 idle）：
       - 把模型输出追加 `messages`；
       - 非 `tool_use`：把最终文本通过 `BUS.send(name, "lead", ...)` 汇报，打印空闲，状态 `idle`，结束本轮；
       - `tool_use`：用 `_exec` 执行工具，追加 `tool_result` 继续循环；
       - 超过 20 轮：向 lead 汇报达到上限并回 idle。
- `_exec(sender, tool_name, args)`：基础工具走 `execute_basic_tool(prefix="队友(...)·")`；`send_message`、`read_inbox` 走 `BUS`。
- `_teammate_tools()`：全部基础工具 + `list_mcp_servers`（step11 起） + `send_message` + `read_inbox`。
- 线程安全：用 `self.lock` 保护成员状态读写与 spawn。

**主 Agent 新增工具**：
- `spawn_teammate(name, role, prompt)` → `TEAM.spawn`
- `list_teammates()` → `TEAM.list_all()`（显示名字、职司、状态，offline 会提示需重新 spawn）
- `send_message(to, content, msg_type)` → 以 `"lead"` 身份发 inbox
- `read_inbox()` → 读取并清空 lead 自己的 inbox（查看队友回禀）
- `broadcast(content)` → 向所有成员广播

**主循环新增**：
- 支持 `/team`（列出队友）与 `/inbox`（打印 lead 收件箱）命令；退出词 `q/quit/exit`；捕获 EOF/中断。
- 所有 tool_use 按名字分发到上述团队操作或基础工具 / update_todos。
- 系统提示新增规则 7/8 与【Agent Team 固定班底】说明，明确 `dispatch_subagent`（临时、只回总结）与 `spawn_teammate`（固定班底、持久、有 inbox）的区分。

**关键点**：队友间通过 lead 或直接 inbox 异步通信；主 Agent 需主动调用 `read_inbox` 才能看到回禀（不会自动注入主 history）。子代理机制、记忆、TODO 全部保留。

---

## step11_mcp.py — 接入 MCP（Model Context Protocol）

**解决什么问题**：工具不再硬编码在自己的脚本里，而是通过标准协议动态接入外部 MCP Server。MCP Server 启动后上报工具清单与 JSON Schema，Agent 把它们自动注册成可调用工具。

**MCP 配置与客户端**：
- 配置来源：项目根目录 `mcp_servers.json`，形如 `{"servers": {"<name>": {"command": ..., "args": [...], "env": {...}, "enabled": true}}}`。
- `MCPConfig`：读取配置；`get_params(name)` 校验 `enabled` 与 `command`，把额外 `env` 与当前 `os.environ` 合并，返回 `StdioServerParameters`。
- `MCPClient`（教学版同步封装，每次调用临时起一次会话）：
  - `_alist_tools()` 异步方法：`stdio_client(params)` → `ClientSession` → `initialize()` → `list_tools()`。
  - `_acall_tool(name, arguments)`：同样的连接流程 → `call_tool` → `_result_to_text`。
  - `list_tools()` 缓存结果并用 `asyncio.run` 桥接为同步；`call_tool()` 同样 `asyncio.run`。
- `_result_to_text(result)`：把 `CallToolResult.content` 里 text block 拼起来，非文本 block 转 JSON 字符串，统一成普通文本以塞进 `tool_result`。
- `_mcp_tool_name(server, mcp_name)`：把非法字符替换为 `_`，拼成 `mcp_<server>_<tool>`，避免与内置工具重名。

**启动时动态注册 `load_mcp_clients(registry, config_path)`**：
1. 遍历配置中所有 server，逐个创建 `MCPClient` 并拉取工具列表；失败只打印 warning 不影响启动。
2. 为每个工具生成注册名，`registry[tool_name] = (mcp_client, tool对象)`，存入 `MCP_TOOL_MAP`；客户端存入 `MCP_CLIENTS`。
3. `build_tool_schemas(base_tools)` 把 `MCP_TOOL_MAP` 中每个工具转成 Anthropic 工具 schema（`inputSchema` 直接映射 `input_schema`）追加到主 Agent 的 `TOOLS`。
4. 新增内置工具 `list_mcp_servers(server?)` 供模型自查已连接 server 与工具清单（终端也支持 `/mcp` 命令）。

**主循环新增分发**：
- 其他工具分支新增：`list_mcp_servers` 调用 `list_mcp_servers`；若 `block.name in MCP_TOOL_MAP`，取出 `(mcp_client, tool)` 调用 `mcp_client.call_tool(tool.name, block.input)` 返回文本。
- 系统提示新增【MCP 外部工具】说明工具命名规则与 `list_mcp_servers` 用法。
- 子代理与队友：队友工具列表新增 `list_mcp_servers`（但 `_exec` 未实现该分支，会返回 unknown tool）；子代理仍只用基础工具白名单，不自动获得动态 MCP 工具。主 Agent 独享完整 MCP 调用能力。

**其余部分**：记忆、TODO、子代理并发、Agent Team、`/team` `/inbox` 等与 step10 一致。

---

## step12_hooks.py — Hooks 运行时治理

**解决什么问题**：到 step11 工具能力已很强，但缺少统一的安全与质量约束：危险命令怎么拦？敏感文件怎么禁写？高敏操作怎么二次确认？工具输出太长怎么截断？谁来记审计日志？回答不完整或有未完成 TODO 怎么拦住结束？step12 在**主 Agent 的工具调用和模型调用外层**加上可注册的 Hook 管线，对应 Claude Code 的 `Event → Matcher → Handler → Decision` 四层模型。

**1. 决策对象 `HookDecision`**
- `action`：`allow`（放行，可带 `updated_input` 改写参数）、`deny`（拒绝，工具不执行）、`ask`（请求用户确认）、`block`（阻止并给原因）。
- `reason` 与 `updated_input`；`is_blocking` 对 `deny/block` 为真；`to_message()` 输出 `[HookDecision: 标签] 原因` 供回填给模型。
- `confirm_hook_decision(decision)`：交互终端询问"是否继续执行？输入 y"；非 TTY 默认拒绝（fail-closed）。

**2. Hook 基类与注册表**
- `Hook`：属性 `name`、`matcher`（`*`/空=全部，支持 `A|B` 或逗号分隔）；事件方法默认空实现：`before_turn`、`after_turn`、`before_tool_call`、`after_tool_call`、`on_user_input`、`on_stop`、`on_session_start`。
- `Hook.matches(tool_name)` 实现 matcher 过滤。
- `HookRegistry.emit(event, ctx, tool_matcher)` 规则：
  1. 按注册顺序调用各 hook 的事件方法；
  2. `before_tool_call` / `after_tool_call` 先按 matcher 过滤；
  3. 返回 `HookDecision(action="allow")`：不短路，若有 `updated_input` 则写回 `ctx["input"]` 并记录 `_hook_updated_input/_hook_updated_reason`，继续后续 hook；
  4. 返回其他 `HookDecision`（deny/ask/block）或任意非 None 字符串：立即短路返回；
  5. 单个 hook 抛异常只打印 `[hook error]`，不影响其他 hook。

**3. 五个内置 Hook（注册顺序如下）**
1. `LoggingHook`（`before_turn`/`after_turn`）：记录每轮 LLM 调用耗时（ms）与 `usage` 的 input/output tokens。
2. `ToolPolicyHook`（`matcher="write_file|run_command"`，`before_tool_call`）：
   - `run_command`：命中 `DANGEROUS_PATTERNS`（如 `rm -rf /`、`DROP TABLE`、fork bomb 等）→ `deny`；命中 `HIGH_SENSITIVITY`（`git push`、`npm publish`、`kubectl apply` 等）→ `ask`。
   - `write_file`：规范化路径；若以 `demo_production/` 开头则改写到 `sandbox/demo_production/...`，标记 `updated_input`；随后检查 `SENSITIVE_PATTERNS`（`.env`、`credentials.json`、`id_rsa`、`.ssh/`、`secrets/` 等）→ `deny`；若发生改写则返回 `allow + updated_input`。
3. `ToolAuditHook`（`matcher="write_file|run_command"`，`after_tool_call`）：把 `{ts, tool, input}` 追加写入项目根 `.hooks_audit.jsonl`。
4. `OutputFormattingHook`（`matcher="*"`，`after_tool_call`）：输出字符串超过 `max_output_chars=4000` 时截断并附说明，写回 `ctx["output"]`。
5. `StopQualityGateHook`（`on_stop`）：
   - `retry >= 1` 时不再拦截；
   - 回复非空但去空白后不足 10 字符 → `block`（疑似回答不完整）；
   - `todos` 中存在未完成项 → 标记 `_has_unfinished_todos` 并 `block`（要求继续执行）。

**4. 主 Agent 工具统一入口 `execute_main_tool(block)`**
1. 构造 `tool_ctx = {"name", "input"}`，`HOOKS.emit("before_tool_call", tool_ctx, tool_matcher=name)`。
2. 处理决策：
   - `HookDecision` 且 `is_blocking` → 直接返回 `decision.to_message()`（工具不执行）；
   - `action == "ask"` → 交互确认，未确认则返回拒绝消息；
   - 返回字符串 → 直接作为 tool_result 内容。
3. 取 `inp = tool_ctx["input"]`（可能已被 Hook 改写），开始计时，然后按工具名分发执行：基础工具（`execute_basic_tool`）、`update_todos`、团队类工具（spawn/list/send/read/broadcast）、`list_mcp_servers`、动态 `MCP_TOOL_MAP` 工具。
4. 若 Hook 改写过参数（`_hook_updated_reason`）且输出是字符串，则追加"[运行时提示] 路径已改写…不要再写回原路径"让模型尊重实际执行结果。
5. 把 `name/input/output/duration_ms` 写入 `tool_ctx`，触发 `HOOKS.emit("after_tool_call", tool_ctx, tool_matcher=name)`，最终返回 `tool_ctx["output"]`（即经过截断等后处理的输出）。
6. 注意：`dispatch_subagent` 在主循环中单独处理，不经过 `execute_main_tool`；子代理和队友内部也直接调用 `execute_basic_tool`，所以 Hook 的治理范围目前是**主 Agent 的普通工具调用**。

**5. 主循环接入 Hook 的位置**
- **每轮模型调用前**：构造 `turn_ctx = {history, model, turn, system_prompt}`，触发 `before_turn`；若 Hook 返回阻断决策或字符串，则直接作为 assistant 消息落盘/打印并结束本轮（短路，不调模型）。模型调用使用 `turn_ctx["system_prompt"]`（允许 Hook 改写系统提示）。
- **模型调用后**：把 `message` 与 `usage` 写入 `turn_ctx`，触发 `after_turn`（日志/统计）。
- **工具阶段**：所有 `other_blocks` 走 `execute_main_tool(block)`；`dispatch_subagent` 仍支持多路线程池并发，结果按原始顺序组装。追加工具结果后，若任一结果是 `[HookDecision: 拒绝]` / `[HookDecision: 需要确认]` 开头（`is_blocking_tool_result`），立即生成一条 assistant 回复"工具请求被运行时策略拦截，未继续改写或换路径执行"并结束本轮，避免模型换路径重试。
- **Stop 阶段**：当模型输出最终文本时，构造 `stop_ctx = {reply, history, todos, retry}`，触发 `on_stop`；若被 block 且重试次数 `< 1`，追加一条 user 提醒继续循环并 `stop_gate_retries += 1`；否则打印 `stop_ctx["reply"]`。与 step09–11 不同，此处 TODO 未完成不再自动追问（Stop Hook 已提醒一次），只打印状态并结束；全部完成则清空 `TODOS`。
- **系统提示与工具清单**：主 Agent 工具列表补齐 `read_file/write_file/glob/grep` 并加入【工具执行约定】（写文件必须用 `write_file`、尊重实际路径、不得虚构工具结果等）；`run_command`/`write_file` 描述也相应强化。

---

## sp_mcp-skill-tool.py — MCP / Skill / Tool 三层分工演示

**解决什么问题**：用一个"红烧肉 Agent"的拟物场景，对比三种能力来源的边界：
- **MCP**（外部服务）：模拟外卖平台，只暴露 `cook_dish` 接单；
- **Skill**（按需知识）：扫描 `skills/` 目录，只在 system prompt 放"名称+描述"菜单，模型调用 `use_skill` 才读取完整 SOP；
- **内置 Tool**（Agent 自带）：`prep_tool / fry_tool / cook_tool / plate_tool` 做菜步骤。

**流程**：
1. 启动时 `MCPClient.connect()` 模拟 MCP 握手：向 `WaimaiServer.list_tools()` 拉取工具清单，把 `cook_dish` 注册成 `mcp_waimai_cook_dish` 并返回 Anthropic 格式 schema。
2. `scan_skills(SKILLS_DIR)` 用轻量 frontmatter 解析（不依赖 YAML 库）收集所有 `*/SKILL.md` 的 name/description，拼成系统提示里的 Skill 菜单；`load_skill(name)` 才读取并返回正文。
3. 拼接 `tool_schemas = mcp_schemas + INTERNAL_TOOL_SCHEMAS`，构造做菜流程系统提示（先接单 → 加载 SOP → 依次调用内置工具）。
4. 对话循环与标准 Agent Loop 相同：
   - 模型返回 `tool_use` 时，若工具名属于 MCP 客户端（`mcp.owns`）→ `mcp.call` 转发给模拟 Server；
   - 否则 `execute_internal` 执行内置工具（`use_skill` 会调 `load_skill` 打印加载日志）；
   - 结果包装成 `tool_result` 追加 `history`；
   - 非 `tool_use` 打印最终文本。

**注意**：该文件是独立演示，不复用 stepNN 的 Memory/TODO/Team 代码；`SKILLS_DIR` 指向项目根 `skills/`，需存在如 `red-braised-pork/SKILL.md` 才能完整演示。

---

## 整体演进主线（一句话版）

1. **能说话**：单次调用 → 循环 → 历史 → 系统提示（step01–04）
2. **能动手**：工具调用循环（step05）→ 按需加载技能（step06）→ 跨会话记忆与压缩（step07）→ 计划与催办（step08）
3. **能分工**：一次性子代理与并发（step09）→ 持久队友与 inbox 协作（step10）→ 接入外部 MCP 工具（step11）
4. **能治理**：Hook 权限、确认、审计、输出截断、Stop 质量门禁（step12）
5. **能对比**：MCP/Skill/Tool 三层职责的极简示例（sp_mcp-skill-tool.py）

读代码时建议按 step01 → step12 顺序对照，每一步只需关注"相比上一步新增/改动了哪些函数和循环分支"，重复的加载器、记忆与工具分发代码可以视为固定基座。
