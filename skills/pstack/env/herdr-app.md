# Herdr 终端运行环境规范（`pi` / `agy` / `codex`）

本文件是 `pstack` 在 **Herdr**（`hc` / `herdr-core` 持久终端编排 + `herdr-app` 窗口控制）环境下的唯一运行适配规范。你平时会在 Herdr 终端中以 **`pi`**（或 `agy` / `codex`）作为 **Commander（主控 Agent）**，并通过 `hc` 跨厂商调度 `pi`、`agy`、`codex` 及本地 `hc` 模板完成设计、编码、并行审查与验证。设 `<pstack-dir>` 为包含根 [`SKILL.md`](../SKILL.md) 的绝对路径。

---

## 0. 上游工作流术语映射（Herdr 优先级最高）

`workflows/` 与 `playbooks/` 中保留了部分上游 Claude Code 术语，在 Herdr 环境下**一律按本表转换，严禁照字面调用其他工具或透传占位符模型名**：

| 上游工作流写法 | Herdr 实际执行方式 |
| --- | --- |
| `Agent` tool（含 `run_in_background: true`） | 一律使用 `hc run --bg` 派发持久子终端（不得用宿主内置 `invoke_subagent` 绕过 `hc` 模板与跨厂商调度） |
| `pstack-models.md` | 读取项目级 `.pstack/models.md` → 回退技能内置 `<pstack-dir>/models.md` |
| `subagent_type: "general-purpose"` | 按 `models.md` 对应角色选择 `template:<name>` 或 CLI 规格启动子终端 |
| `subagent_type: "/pstack <role>"`（如 `thermo-nuclear-review-subagent`、`comment-sicko`） | 按 `models.md` 对应角色启动子终端，并在首条任务中指示其先读取 `<pstack-dir>/references/<role>.md` |
| `opus` / `fable` / `sonnet` / `haiku` 占位符 | 仅作上游默认能力档位参考，严禁直接传入 CLI；必须按 `models.md` 或本机真实模型目录映射 |
| 汇报状态词差异（`PASS` / `FAIL` / `BLOCKED` / `ISSUES`） | 汇总时按等价语义归类：`PASS` 为通过，`FAIL` / `BLOCKED` / `ISSUES` 均视为存在待处理阻塞或缺陷项 |

---

## 1. 工具职责与实时手册

不确定具体子命令或参数时，以本机实时内置手册为准，禁止猜测拼凑参数：

```bash
hc --skill            # hc 持久终端生命周期：启动、发消息、等待、读屏、跨机与清理
herdr-app --skill     # herdr-app 窗口界面：Space / Tab / Pane、Mod 校验与窗口帧截图
herdr-app commands    # herdr-app 全部内置动作与参数定义
hc <subcmd> --help    # 核对 hc 具体子命令参数
```

- **`hc`**：负责持久终端与子智能体的创建、首条任务投递、消息通信、按事件等待、读屏、远端主机执行/文件编辑与销毁。
- **`herdr-app`**：仅用于窗口界面操作、Mod 校验（`herdr-app check`）和窗口帧截图（`herdr-app shot`）。严禁裸跑 `herdr-app`，严禁擅自停止或重启用户的 Herdr 应用与 `hc server`。

### 会话身份与通信纪律
1. **前置身份校验**：开始编排前核对环境变量 `$HC_TERMINAL_ID` 并执行 `hc get "$HC_TERMINAL_ID"` 确认自身地址与当前目录。
2. **单层委派约束**：接收 `/pstack` 的主会话为 **Commander**；被拉起的子智能体在指定工作目录内完成任务，**未经显式授权严禁再拉起下级子智能体**。
3. **低频通信原则**：
   - Commander 下发任务时一次性给全目标、目录/文件范围、约束、验收标准及回报地址（`$HC_TERMINAL_ID`）。
   - 子智能体**仅在任务完成或阻塞时**上报一次（长报告写文件并附绝对路径）；严禁发“收到”或中途播报。
   - Commander 查进度只用 `hc get` / `hc read`，不发催问；收到汇报若无新指令，**不要回复“收到”**。

---

## 2. 本机可用的 CLI、模板与模型配置

### 动态探测（供 `/pstack setup` 使用）
1. `hc templates`：查看 `~/.config/herdr-core/templates/*.md` 已注册的角色模板（以实时 `hc templates` 输出为准，不得调用未列出的模板名）：
   - **`architect`**：架构师（`agy` Gemini 4 Neon High）— 方案设计、权衡与定稿
   - **`elder`**：老法师（`codex` GPT-6.3 Astra XHigh）— 深度只读审核（安全/正确性/阻塞性 bug，支持 `interrogate` 独立 worktree 复现）
   - **`sage`**：贤者（`agy` Gemini 4 Neon High）— 独立第二路只读审核（架构一致性/需求对齐/可维护性，支持 `interrogate` 独立 worktree 复现）
   - **`verifier`**：验证者（`pi` friday deepseek-v4.1-flash）— 端到端（E2E）实测验证、命令/接口实跑与回归排查
   - **`worker`**：执行者（`pi` 默认模型）— 可写编码实现、重构与 `swarm` 并行切片改动
2. 探测各 CLI 模型目录：`pi --list-models`、`agy models`、`~/.codex/config.toml` / `~/.codex/models_cache.json`。
3. `hc machine ls`：查看已配置的远端主机（如 `workmachine`、`ubuntu`、`nuc`）。

### 持久交互启动规范（严禁一次性 print/exec 模式）
所有成员 Agent 均通过 `hc run --bg` 以**持久交互模式**启动，保持可观察、可 `hc attach` 接管、可多轮 `hc send` 复审；**严禁使用 `-p` / `--print` / `codex exec`**。

| 运行器 | `hc run --bg` 启动命令规范 | 关键约束 |
| --- | --- | --- |
| `template:<name>` | `hc run --bg --name <role> --cwd "$PWD" <name> "<brief>"` | 优先复用已有模板（`architect`、`elder`、`sage`、`verifier`、`worker`）；最长等待 60 秒就绪；首条任务必传回报地址 `$HC_TERMINAL_ID` |
| `pi` | `hc run --bg --name <role> --cwd <dir> -- pi --approve [--provider <p>] [--model <id>] [--thinking <lvl>] "<brief>"` | 禁用 `-p`；未指定 provider/model 时使用 `~/.pi/agent/settings.json` 默认配置 |
| `agy` | `hc run --bg --name <role> --cwd <dir> -- agy --dangerously-skip-permissions --model <id> --settings "{\"trustedWorkspaces\":[\"<dir>\"]}" -i "<brief>"` | 初始任务用 `-i`；常用父目录已写入 `~/.gemini/antigravity-cli/settings.json` 的 `trustedWorkspaces`，新 worktree 若遇信任弹窗（`first_message.sent: false`）先 `hc read` 核实再用 `hc keys <t> enter` 或显式传 `--settings`；禁用 `-p` |
| `codex` | `hc run --bg --name <role> --cwd <dir> -- codex --no-daemon --dangerously-bypass-hook-trust --dangerously-bypass-approvals-and-sandbox -m <id> -c model_reasoning_effort="<lvl>" -c features.memories=false -c check_for_update_on_startup=false "<brief>"` | **必加 `--no-daemon`**、禁更新提示与 hook 信任弹窗；禁用 `codex exec` |

### 角色配置文件
- **查找顺序**：项目级 `.pstack/models.md` → 技能内置 [`../models.md`](../models.md)（`<pstack-dir>/models.md`，随 skills 仓库同步，也是 `/pstack setup` 默认更新路径）。
- **语法**：`template:<name>`、`<cli>:<model>@<effort>[on=<machine>]` 或 `inherit-parent` / `auto`。
- **推荐默认映射示例**（贴合本机 `pi` Opus 5.5 + `agy` Neon + `codex` Astra）：
  ```markdown
  # pstack model configuration (Herdr: pi / agy / codex)
  # defaults: 4
  # budget: medium (high)
  feature, refactoring: inherit-parent
  bug-fix: inherit-parent
  perf-issue: inherit-parent
  hillclimb: inherit-parent
  judgment and prose: template:architect
  arena runners: pi:magpie/auto/claude-opus-5-5@high, agy:gemini-4-neon-high@high, codex:gpt-6.3-astra@medium
  arena cross-judge pool: template:elder, template:sage
  swarm workers: template:worker
  interrogate reviewers: template:sage, template:elder
  thermos reviewers: template:elder, template:sage
  no-comments reviewer: template:verifier
  ```

---

## 3. 子智能体派发、工作树与等待清理

1. **派发前巡检**：用 `hc ls` 确认不与已有终端重名。对本机仓库启动子终端必带 `--cwd <目录>` 以加载沿途 `AGENTS.md`。
2. **首条任务格式与 `first_message.sent` 校验**：
   ```text
   Read <pstack-dir>/references/worker.md and <pstack-dir>/env/herdr-app.md before anything else.
   目标：<一句话结果>
   范围：<允许读写的目录/文件；只读任务写明禁止修改任何文件>
   约束：遵守沿途 AGENTS.md；未经授权不得启动子 Agent；<Playbook 代码委托追加读取 <pstack-dir>/references/delegate.md 与 <pstack-dir>/SKILL.md>
   验收：<可执行标准与验证命令>
   汇报要求：仅在完成或阻塞时用 hc send <Commander地址> "<结论与证据>" 上报一次（只读沙箱直接输出最终结论即可）
   ```
   - 必检 `first_message.sent`；若为 `false`，先 `hc read <t> --lines 30` 排查弹窗，禁止盲目重发。
3. **并行扇出与按事件等待（严禁 `sleep` 轮询）**：
   - 并行执行多条 `hc run --bg`，再通过**单次** `hc wait --children all`（或竞速用 `--children any`）等待返回。
   - 单次工具调用只运行一条 `hc wait`，禁止在 Shell 循环中重复 wait。返回后用 `hc read --lines 120 <t>` 读取完整输出。
4. **Worktree 与磁盘意识**：
   - 多成员并发写入或 `arena` 多候选对比时使用独立 Git Worktree；若磁盘空间偏紧或仓库规矩禁止另建 worktree，改用独立分支或在汇报中说明。
   - 跨机任务用 `hc run --bg --on <machine>`、`hc exec --on <machine>` 与 `hc file read|write|edit --on <machine>`。
5. **终端清理铁律**：
   - 一次性子终端验收完成后立即 `hc kill <t> && hc rm <t>`；只允许清理自己启动的子终端。

---

## 4. 宿主工具映射与工作区会话审计

### 宿主清单与提问工具
- **`agy`**：用 `update_steps` 维护步骤清单，`ask_question` 做结构化多选提问。
- **`pi`**：无内置 todo 工具时在回复中维护 Markdown 核对表（长任务可用临时 `todo.md`，不误提交）；若加载了 `ask_user_question` 则使用，否则用编号文本提问。
- **`codex`**：用 `update_plan` / `request_user_input`（不可用时退回 Markdown 清单与编号提问）。

### 工作区会话审计（`recall` / `reflect` / `show-me-your-work` / `worktree-cleanup`）
仅限读取当前项目作用域下的记录，严禁跨项目扫描：
1. **Herdr 终端屏幕**：`hc ls --all` 按 `cwd` / `foreground.cwd` 过滤本仓库终端，用 `hc read <t> --lines 120` 读取。
2. **Pi 会话**：`~/.pi/agent/sessions/--<encoded-cwd>--/`（`<cwd>` 去掉前导 `/` 且 `/` 替换为 `-`），JSONL 按 `parentId` 回溯有效主链；可用 `<pstack-dir>/scripts/reflect/find-transcript.mjs` 与 `<pstack-dir>/scripts/worktree-audit.mjs`。
3. **Antigravity (`agy`) 会话**：`~/.gemini/antigravity-cli/brain/<conversation-id>/.system_generated/logs/transcript.jsonl`（先看 `transcript.jsonl`，截断项再查 `transcript_full.jsonl`）。
4. **Codex 会话**：`~/.codex/sessions/.../rollout-*.jsonl` 或 `~/.codex/state_5.sqlite`。

---

## 5. 慢命令后台化与界面截图验证

- **慢命令后台化**：耗时较长的构建、测试、`gh run watch` 或 `<pstack-dir>/scripts/watch-pr/watch-pr` 放进 `hc run --bg --rm --no-notify` 后台终端并用 `hc wait` 等待，避免阻塞 Commander 接收子终端汇报。
- **窗口与 Mod 视觉核验**：涉及终端 TUI 或 Herdr Mod 改动时，先跑 `herdr-app check <mod目录>` 与 `herdr-app status`，再用 `herdr-app shot /tmp/herdr-verify.png` 截图实看，不得凭猜测宣称视觉正常；浏览器交互验证优先使用 `ego-browser`。
