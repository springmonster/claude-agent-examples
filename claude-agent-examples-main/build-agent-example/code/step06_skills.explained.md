# `step06_skills.py` 详细解释

> **文档导航**：[step01](./step01_single_call.explained.md) · [step02](./step02_loop_no_memory.explained.md) · [step03](./step03_history.explained.md) · [step04](./step04_system_prompt.explained.md) · [step05](./step05_tool_use.explained.md) · [step06](./step06_skills.explained.md) · [step07](./step07_memory_system.explained.md) · [step08](./step08_plan_todolist.explained.md) · [step09](./step09_subagent.explained.md) · [step10](./step10_agent_team.explained.md) · [step11](./step11_mcp.explained.md) · [step12](./step12_hooks.explained.md)

## 一句话定位

在 step05 的 Agent 工具循环基础上加入**技能系统（Skills）+ 网页抓取**：启动时扫描项目 `skills/` 目录下的 `SKILL.md`，把技能菜单写进系统提示词；模型遇到相关专题时可先调用 `load_skill` 加载完整技能正文，再结合 `web_fetch` / `run_command` 完成任务。

---

## 1. 这个文件解决了什么问题

step05 只有 `run_command` 一个工具，且系统提示词只有固定人设。实际使用中，我们希望：

- Agent 了解领域知识（例如菜谱、天气、搜索、GitHub 操作），但不需要把所有知识常驻在系统提示词里；
- 平时只给模型看"技能名称 + 简短描述"的菜单，按需加载对应技能正文，节省上下文；
- 技能以文件形式组织（`skills/<name>/SKILL.md`），可增删扩展；
- 同时给 Agent 增加 `web_fetch` 抓取网页能力，让它能查询实时信息；
- 把 `run_command` 一并保留，形成三工具 Agent。

示例项目根目录的 `skills/` 中能看到：`red-braised-pork`、`summarize`、`clawhub`、`skill-creator`、`github`、`ddg-web-search-1.0.0`、`weather` 等技能目录（每个包含 `SKILL.md`）。

---

## 2. 与 step05 的差异

| 能力 | step05 | step06 |
|------|--------|--------|
| 系统提示词 | 固定人设 | 人设 + "遇到不熟悉专题先 load_skill" + 技能菜单 |
| 技能发现 | ❌ | `SkillLoader` 递归扫描 `skills/**/SKILL.md` |
| 技能加载工具 | ❌ | `load_skill`，正文用 `<skill name="...">` 包裹返回 |
| 网页抓取工具 | ❌ | `web_fetch`（urllib + HTML 正文提取） |
| 工具总数 | 1（run_command） | 3（run_command、web_fetch、load_skill） |
| 主循环 | 内联硬编码工具分发 | 按 `block.name` 分发三个工具，未知工具返回错误 |
| 工具调用历史 | 原始 content blocks | 同 step05 |
| 记忆/持久化/压缩 | ❌ | ❌ |

---

## 3. 代码结构总览

```mermaid
flowchart TD
    subgraph Startup["启动阶段（模块导入时执行）"]
        A["load_dotenv / 初始化 anthropic 客户端 / 读取 MODEL"] --> B["ROOT = Path(__file__).resolve().parents[2]<br/>SKILLS_DIR = ROOT / 'skills'"]
        B --> C["SkillLoader(SKILLS_DIR)<br/>扫描 skills/**/SKILL.md + 解析 frontmatter"]
        C --> D["SKILL_LOADER.get_descriptions() 生成技能菜单"]
        D --> E["SYSTEM_PROMPT f-string 注入技能菜单"]
        E --> F["定义 TOOLS: run_command / web_fetch / load_skill"]
    end
    F --> G["进入主循环"]
```

文件可分成五个部分：

1. 环境与客户端初始化；
2. `SkillLoader` 类：技能扫描、frontmatter 解析、菜单生成、正文读取；
3. `_TextExtractor` + `web_fetch()`：网页抓取与正文提取；
4. 配置：`SYSTEM_PROMPT`、`TOOLS`（三个工具 schema）；
5. 主循环：外层用户多轮 + 内层工具调用循环与分发。

---

## 4. `SkillLoader` 详解

### 4.1 目录约定与加载时机

```python
ROOT = Path(__file__).resolve().parents[2]
SKILLS_DIR = ROOT / "skills"
```

- 文件位于 `claude-agent-examples-main/build-agent-example/code/step06_skills.py`；
- `parents[0]` = `code/`，`parents[1]` = `build-agent-example/`，`parents[2]` = 项目根目录 `claude-agent-examples-main/`；
- 技能目录固定为项目根 `skills/`。

`SKILL_LOADER = SkillLoader(SKILLS_DIR)` 在模块导入、进入 `while True` 之前创建，即**启动时一次性扫描**全部技能。

### 4.2 `_load_all()`

- 如果 `SKILLS_DIR` 不存在直接返回（技能字典为空）；
- `self.skills_dir.rglob("SKILL.md")` 递归查找所有 `SKILL.md`，`sorted(...)` 保证顺序稳定；
- 对每个文件：
  - 读取全文；
  - `_parse_frontmatter(text)` 拆成 `meta, body`；
  - `name = meta.get("name", f.parent.name)`：frontmatter 没写 `name` 时用所在目录名作为技能名；
  - 保存 `{"meta": meta, "body": body, "path": str(f)}` 到 `self.skills[name]`。

### 4.3 `_parse_frontmatter(text)`

- 正则：`r"^---\n(.*?)\n---\n(.*)"`，`re.DOTALL`；
- 匹配不到直接返回 `({}, text)`，即整个文件当正文、没有元数据；
- 匹配到后用 `yaml.safe_load` 解析 frontmatter，出现 `yaml.YAMLError` 则 `meta={}`；
- 返回 `(meta, body.strip())`。

`SKILL.md` 的典型格式：

```markdown
---
name: weather
description: 查询天气的步骤说明
tags: weather,api
---
# Weather Skill
...
```

### 4.4 `get_descriptions()`

- 没有技能时返回 `"(no skills available)"`；
- 每个技能输出：

```text
  - {name}: {description} [{tags}]
```

其中 `description` 缺失为 `"No description"`，`tags` 为空则省略方括号。

### 4.5 `get_content(name)`

- 未找到：返回错误字符串并列出可用技能名；
- 找到：返回

```xml
<skill name="技能名">
技能正文 Markdown
</skill>
```

用 XML 标签包裹是为了让模型把加载内容识别为"技能资料"而不是用户消息。

---

## 5. `_TextExtractor` 与 `web_fetch`

### 5.1 `web_fetch(url, extract_mode="text", max_chars=8000)`

1. 用 `urllib.request.Request` 设置 `User-Agent: Mozilla/5.0`；
2. `urlopen(req, timeout=10)` 读取字节流，按 UTF-8 解码（`errors="replace"` 容错）；
3. 抓取失败返回 `Error fetching {url}: {e}` 字符串（不抛异常）；
4. `extract_mode == "text"`：用 `_TextExtractor` 解析 HTML 提取正文；
   否则（如 `raw`）：保留原始 HTML；
5. 截断到 `[:max_chars]`（默认 8000）后返回。

### 5.2 `_TextExtractor(HTMLParser)`

- `_parts` 收集文本片段，`_skip` 标记是否处于 `script/style` 内；
- `handle_starttag`：遇到 `script` 或 `style` 开始跳过；
- `handle_endtag`：结束跳过标签后，对块级标签（`p`、`br`、`div`、`li`、`tr`、`h1`~`h4`）追加换行符；
- `handle_data`：非跳过状态时收集文本；
- `get_text()`：拼接片段，把 3 个以上连续换行压缩为两个，并 `strip()` 首尾空白。

### 5.3 流程图

```mermaid
flowchart TD
    A["web_fetch(url, extract_mode, max_chars)"] --> B["构造 Request 带 Mozilla UA"]
    B --> C["urlopen(timeout=10)"]
    C --> D{"抓取成功 ?"}
    D -->|"否"| E["返回 Error fetching 字符串"]
    D -->|"是"| F["bytes.decode('utf-8', errors='replace')"]
    F --> G{"extract_mode == 'text' ?"}
    G -->|"是"| H["_TextExtractor.feed(raw)"]
    H --> I["跳过 script/style<br/>块级标签处换行<br/>合并多余空行"]
    G -->|"否"| J["保留原始 HTML"]
    I --> K["按 max_chars 截断"]
    J --> K
    K --> L["返回文本"]
```

---

## 6. 系统提示词与工具定义

### 6.1 `SYSTEM_PROMPT`

用 f-string 拼接：

- 复用 step04 的太监总管人设；
- 新增指令："遇到不熟悉的专题时，请先调用 load_skill 工具加载对应的知识，再给出回答。"；
- 末尾注入"当前可用技能：" + `SKILL_LOADER.get_descriptions()`。

**注意**：`SYSTEM_PROMPT` 是模块加载时一次性生成字符串。运行中新增/修改技能文件不会影响当前进程的提示词菜单，需要重启脚本才会重新扫描。

### 6.2 `TOOLS` 三个 schema

| 工具 | 参数 | 说明 |
|------|------|------|
| `run_command` | `command`（必填） | 执行 shell 命令返回输出 |
| `web_fetch` | `url`（必填）、`extract_mode`（text/raw，默认 text）、`max_chars`（默认 8000） | 抓取网页文本或原始 HTML |
| `load_skill` | `skill_name`（必填，必须是系统提示列出的可用技能之一） | 加载技能正文 |

每个 schema 都包含 `type: object`、`properties`、`required`，与 step05 的结构一致。

---

## 7. 主循环流程

外层 `history` 管理与 step05 相同，内层是完整工具循环：

```python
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
        if block.type != "tool_use":
            continue

        if block.name == "web_fetch":
            ...
        elif block.name == "run_command":
            ...
        elif block.name == "load_skill":
            ...
        else:
            content = f"Error: Unknown tool '{block.name}'"

        tool_results.append({
            "type": "tool_result",
            "tool_use_id": block.id,
            "content": content
        })

    history.append({"role": "user", "content": tool_results})
```

各工具分支细节：

- `web_fetch`：读 `url`，可选 `extract_mode`（默认 `"text"`）和 `max_chars`（默认 8000）；打印 `[网页获取]: url`；调用 `web_fetch()` 得到 `content`；
- `run_command`：读 `command`；打印 `[执行命令]`；`subprocess.run(shell=True, capture_output=True, text=True)`；输出取 `stdout or stderr`；打印 `[命令输出]`；作为 `content`；
- `load_skill`：读 `skill_name`；打印 `[加载技能]`；调用 `SKILL_LOADER.get_content(skill_name)`；
- 其他工具名：返回未知工具错误字符串；
- 最终所有 `tool_results` 按顺序集合成一条 `user` 消息追加到 `history`，继续内层循环，直到模型输出非 tool_use 的最终回答。

### 7.1 主流程图

```mermaid
flowchart TD
    A["启动: SkillLoader 扫描技能<br/>生成 SYSTEM_PROMPT + TOOLS"] --> B["history = []"]
    B --> C["外层: input('你: ') 读取用户输入"]
    C --> D["history.append(user 消息)"]
    D --> E["内层: messages.create<br/>system / tools / messages=history"]
    E --> F["history.append(assistant 原始 content blocks)"]
    F --> G{"stop_reason != 'tool_use' ?"}
    G -->|"是"| H["reply = 第一个 text block"]
    H --> I["打印 [Agent回答]"]
    I --> J["break 内层，等待下一次用户输入"]
    J --> C
    G -->|"否"| K["遍历 content 中 type=tool_use 的 blocks"]
    K --> L{"工具名"}
    L -->|"web_fetch"| M["解析 url/extract_mode/max_chars<br/>web_fetch(...)"]
    L -->|"run_command"| N["subprocess.run(command, shell=True)<br/>stdout or stderr"]
    L -->|"load_skill"| O["SKILL_LOADER.get_content(skill_name)<br/>返回 <skill> 包裹内容"]
    L -->|"其他"| P["Error: Unknown tool"]
    M --> Q["追加 tool_result block"]
    N --> Q
    O --> Q
    P --> Q
    Q --> R["history.append(user 消息 content=tool_results)"]
    R --> E
```

### 7.2 技能按需加载时序

```mermaid
sequenceDiagram
    participant U as 用户
    participant P as 主程序
    participant API as Messages API
    participant L as SkillLoader
    participant W as web_fetch / subprocess
    U->>P: 用天气技能帮我查北京天气
    P->>API: system 含技能菜单 + tools=[run_command,web_fetch,load_skill]<br/>messages=[user]
    API-->>P: ToolUse(load_skill, skill_name=weather)
    P->>L: get_content("weather")
    L-->>P: <skill name="weather">正文</skill>
    P->>P: history += assistant(tool_use) 与 user(tool_result)
    P->>API: 带技能正文再次请求
    API-->>P: ToolUse(web_fetch, url=...)
    P->>W: web_fetch(url)
    W-->>P: 网页文本
    P->>P: history += tool_result
    P->>API: 再次请求
    API-->>P: 最终文本回答
    P->>U: 打印回答
```

---

## 8. 关键点与边界

1. **技能是"渐进披露"**：系统提示词只放名称、描述、标签，正文按需通过 `load_skill` 加载；减少常驻 token。
2. **技能扫描只在启动时进行**：运行中新增技能不会出现，需重启；同名技能目录可能会覆盖（按 name 存入 dict）。
3. **frontmatter 解析很简化**：只识别文件开头 `---\n...\n---\n`；YAML 解析失败时 `meta={}`；缺失 `name` 用目录名。
4. **`web_fetch` 安全与质量边界**：无域名白名单（可访问任意 URL，存在 SSRF 风险）；只按 UTF-8 解码，非 UTF-8 页面可能乱码；HTML 正文提取较朴素；异常返回错误字符串而不是抛出；无重定向限制说明。
5. **`run_command` 风险**：仍是 `shell=True` 直接执行模型生成命令，无审批/沙箱/超时/截断。
6. **未知工具处理**：返回错误字符串作为 tool_result，模型可据此调整；不会崩溃。
7. **`max_tokens=1000`**：技能正文较长或网页摘要较长时，最终回答可能被截断。
8. **`next(...)` 无默认值**：模型最终响应缺少 text block 时抛 `StopIteration`。
9. **`max_chars` 默认 8000 但可被模型传入更大值**：schema 没限制上限；长网页可能撑大上下文。
10. **无持久化/无压缩**：`history` 随工具结果不断增加，退出丢失；`SYSTEM_PROMPT` 不会动态反映历史变化。
11. **环境依赖**：除了 `anthropic`、`python-dotenv`，还使用 `PyYAML`（`import yaml`）和标准库 `urllib`、`html.parser`、`pathlib`。`ANTHROPIC_API_KEY`、`ANTHROPIC_BASE_URL`、`ANTHROPIC_MODEL` 必填。

---

## 9. 运行前置与命令

- `.env`：`ANTHROPIC_API_KEY`、`ANTHROPIC_BASE_URL`、`ANTHROPIC_MODEL`；
- 依赖：`anthropic`、`python-dotenv`、`pyyaml`；
- 项目根目录（`claude-agent-examples-main/`）存在 `skills/` 及各技能的 `SKILL.md`；
- 建议项目根目录运行，便于 `Path` 解析和技能路径正确：

```bash
python build-agent-example/code/step06_skills.py
```

---

## 10. 源码行号锚点

| 行号 | 内容 |
|------|------|
| 1–9 | 导入 `re`、`subprocess`、`urllib.request`、`yaml`、`HTMLParser`、`Path` 等 |
| 11–19 | `.env`、client、`MODEL`；`ROOT = Path(__file__).resolve().parents[2]`、`SKILLS_DIR` |
| 21–65 | `SkillLoader` 类及全局实例 `SKILL_LOADER` |
| 22–25 | `__init__`：初始化 skills 字典并调用 `_load_all()` |
| 27–34 | `_load_all`：`skills_dir.rglob("SKILL.md")` 排序扫描；`name` 默认用父目录名；按 name 写入字典 |
| 36–44 | `_parse_frontmatter`：正则 `^---\n(.*?)\n---\n(.*)`（DOTALL）拆分 YAML frontmatter 与正文 |
| 46–57 | `get_descriptions`：生成 `  - name: desc [tags]` 菜单；空技能返回 `(no skills available)` |
| 59–63 | `get_content`：未知技能返回错误文本；已知技能包裹 `<skill name="...">` |
| 67–88 | `_TextExtractor`：`HTMLParser` 子类，跳过 `script/style`，块级标签换行，合并多余空行 |
| 90–105 | `web_fetch`：urllib 请求、10s 超时、UTF-8 replace 解码、text/raw 模式、`text[:max_chars]` |
| 107–117 | `SYSTEM_PROMPT` f-string：人设 + `load_skill` 提示 + `SKILL_LOADER.get_descriptions()` 技能菜单 |
| 119–158 | `TOOLS`：`run_command`、`web_fetch`、`load_skill` 三个 schema |
| 160 | `history = []` |
| 162–165 | 外层循环读取用户输入并追加 user 消息 |
| 167–174 | 内层调用 API（`system`、`tools`、`messages`） |
| 176 | 追加 assistant 原始 `message.content` |
| 178–181 | `stop_reason != "tool_use"` 时取文本回答并 `break` |
| 183–215 | 遍历 tool_use block，按 `block.name` 分发 `web_fetch` / `run_command` / `load_skill` / 未知工具错误 |
| 217 | 把 `tool_results` 作为一条 user 消息追加进 history |

## 11. 输入/输出示例

`skills/weather/SKILL.md` 示例：

```markdown
---
name: weather
description: 查询天气
tags: [天气, 生活]
---
# 天气查询

回答天气问题前，先调用 web_fetch 获取天气页面。
```

`SKILL_LOADER.get_descriptions()` 返回类似：

```text
  - weather: 查询天气 [ ['天气', '生活'] ]
```

`load_skill` 工具返回内容形态：

```text
<skill name="weather">
# 天气查询

回答天气问题前，先调用 web_fetch 获取天气页面。
</skill>
```

`web_fetch` 调用与返回示例：

```json
{"url": "https://example.com", "extract_mode": "text", "max_chars": 8000}
```

返回处理后的纯文本（超过 8000 字符时截断）；请求失败时返回字符串 `Error fetching <url>: <异常>`，由模型在下一轮看到。

## 端到端数据流示例：输入 → 中间产物 → 输出

**场景**：用户问"查一下北京的天气并总结"。

| 阶段 | 中间产物/输出 | 示例 |
|------|---------------|------|
| 启动阶段（中间产物） | `SKILL_LOADER` 缓存技能；`get_descriptions()` 菜单；`SYSTEM_PROMPT` 拼接结果 | 菜单行形如 `- weather: 查询天气 [['天气','生活']]`；system 保留人设 + 技能说明 + 调用规则 |
| 输入 | 用户消息 | `你: 查一下北京的天气并总结` |
| 第 1 次请求 | `system` + `tools=[run_command, web_fetch, load_skill]` + `messages` | — |
| 第 1 次响应 | 模型决定先加载技能：`tool_use` | `{"name":"load_skill","input":{"name":"weather"}}` |
| 工具执行（中间产物） | `SkillLoader.get_content("weather")` | 返回 `<skill name="weather">\n# 天气查询\n...\n</skill>`，作为 tool_result 追加到 `history` |
| 第 2 次请求 | 携带 load_skill 结果继续 | — |
| 第 2 次响应 | 模型调用抓取工具：`tool_use` | `{"name":"web_fetch","input":{"url":"https://...","extract_mode":"text","max_chars":8000}}` |
| 工具执行（中间产物） | `web_fetch()` 内部：urllib 取 HTML → `_TextExtractor` 提取正文 → 按 `max_chars` 截断 | 返回一段纯文本（如 `"北京今天晴，12~20℃……"`），作为 tool_result 追加到 `history` |
| 第 3 次请求/响应 | 模型综合技能说明和网页文本 | 最终中文回答，`stop_reason="end_turn"` |
| 最终 `history`（中间产物） | 6 条消息（内存） | `[user, assistant(tool_use load_skill), user(tool_result), assistant(tool_use web_fetch), user(tool_result), assistant(final text)]` |
| 最终输出 | 终端打印 | `[Agent回答]: 奉天承运皇帝诏曰：启禀皇上……` |
| 持久化产物 | 无 | 技能文件只读；不写任何文件 |

**完整轨迹**：

```text
输入: 你: 查一下北京的天气并总结
中间 system: 人设 + 技能菜单（含 weather）+ 调用规则
中间 模型响应1: tool_use load_skill(name=weather)
中间 工具结果1: <skill name="weather"># 天气查询 ...</skill>
中间 模型响应2: tool_use web_fetch(url=..., extract_mode=text, max_chars=8000)
中间 工具结果2: "北京今天晴，12~20℃……"（网页提取文本，最多 8000 字符）
中间 模型响应3: 最终文本
输出: [Agent回答]: 奉天承运皇帝诏曰：启禀皇上……
```

若模型认为无需加载技能，也可能直接调用 `web_fetch`；技能菜单只是运行时注入的能力提示，是否调用由模型决定。

## 12. 静态复核结论

- `SYSTEM_PROMPT` 只在启动时计算一次（第 107 行 f-string），运行期间新增/修改 `SKILL.md` 不会热更新；`SKILL_LOADER` 是启动时扫描的全局对象。
- frontmatter 正则要求开头严格为 `---\n`，正文分隔为 `\n---\n`；如果文件使用 CRLF、分隔符格式不标准或缺少闭合分隔线，`_parse_frontmatter` 会把整篇文本当作正文、meta 为 `{}`。YAML 解析错误也会回退为空 meta。
- 同名技能在 `self.skills[name]` 中后加载的会覆盖先前的（按排序顺序）；未写 `name` 时使用父目录名。
- `load_skill` 未知技能返回错误字符串，不抛异常；`web_fetch` 无 URL 白名单或协议限制（存在 SSRF/内网访问风险），`extract_mode` 只要不是 `text` 就返回原始 HTML，`max_chars` 参数由模型传入但未校验上限。
- `_TextExtractor` 只按 `script/style` 标签跳过文本，块级标签列表有限（`p/br/div/li/tr/h1-h4`）；`get_text()` 用正则把 3 个及以上换行合并为 2 个并去掉首尾空白。
- 第 171 行进入主循环传的是启动时固定的 `SYSTEM_PROMPT`；工具分发与 step05 一样没有最大轮数、无权限确认、`run_command` 仍为 `shell=True`。
- 第 179 行 `next(...)` 无默认值，终态响应缺 text block 时可能抛 `StopIteration`；外层 `input()` 无 EOF/中断处理。

## 13. 小结

step06 在工具 Agent 之上引入"技能系统"：

- `SkillLoader` 启动时扫描 `skills/**/SKILL.md`，解析 YAML frontmatter，生成技能菜单注入系统提示词；
- 模型可按需调用 `load_skill` 获取技能正文，避免把全部知识塞进上下文；
- 新增 `web_fetch` 网页抓取工具，与 `run_command`、`load_skill` 一起构成三工具循环；
- 保留了 step05 的完整 tool_use / tool_result 历史结构和停止条件。

后续 step07 会在此基础上加入分层记忆与历史压缩；step08 起加入 TodoList 与更多工具。

> 说明：本文基于源码静态分析编写，未实际运行脚本验证所有依赖与技能文件内容。
