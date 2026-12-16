# Pi 环境适配说明（`env=pi`）

当 `env` 指定为 `pi` 时，每个会话启动后读取本文档一次。本文档定义 `pstack` 在 **Pi Coding Agent (`pi`)** 环境中执行工程任务、委派子智能体（直接通过 Pi 或经 `hc` 编排外部 CLI/模板）、读取工作区会话与配置模型的完整规范。设 `<pstack-dir>` 为包含根 [`SKILL.md`](../SKILL.md) 的绝对路径。

---

## 1. 工具映射与运行约束

| `pstack` 概念 | Pi 等价能力 |
| --- | --- |
| 读写 / 编辑文件 | `read`、`write`、`edit`（删除文件使用 `bash` `rm`） |
| 执行命令与搜索 | `bash`（默认启用 `read`、`bash`、`edit`、`write`；启用了 `grep`/`find`/`ls` 时可直接使用） |
| 任务清单（Checklist） | Pi 无内置 todo 工具，在回复中维护 Markdown 核对表，或对跨多阶段长任务维护临时 `todo.md`（不随代码误提交） |
| 固定选项提问 | 若已加载 `ask_user_question` 扩展工具则调用之；无 UI 或子智能体场景直接用纯文本编号选项提问 |
| 定时唤醒 / 循环 | 若已加载定时/循环扩展则使用之；在 Herdr 终端中优先通过 `hc run --bg` + `hc wait` 实现事件驱动等待，严禁 `sleep` 轮询 |
| 应用与 UI 驱动 | 通过 `bash` 直接运行 CLI/测试；涉及浏览器用 `ego-browser`；涉及 Herdr 界面用 `herdr-app check` / `herdr-app shot` |

---

## 2. 模型目录、角色配置与推理等级

1. **动态探测模型**：执行 `pi --list-models` 查看当前账号与网关下全部 `<provider>` / `<model>`、上下文长度、是否支持 `thinking` 与 `images`。
2. **配置文件查找顺序**：
   - 项目级覆盖：`.pstack/pi.md`
   - 用户级默认：`~/.config/pstack/pi.md`
3. **运行器格式**：
   - Pi 模型：`<provider>/<model-id>@<thinking>`（如 `magpie/auto/claude-opus-5-5@high`、`openai-codex/gpt-6.3-astra@medium`、`magpie/local/direct-qwen38-flash/Qwen3.8-Flash-Next@medium`）
   - 若在 Herdr 托管终端中（`$HC_TERMINAL_ID` 非空），也可直接委派 `hc` 模板或外部 CLI：`template:<name>`（如 `template:architect`、`template:sage`、`template:elder`、`template:warden`）、`agy:<model>@<effort>`、`codex:<model>@<effort>`
   - `inherit-parent` / `auto`：继承当前 Pi 会话的 provider、model 与 thinking 等级
4. **已知模型注意**：
   - `Qwen3.8-Flash-Next` 在 `thinking=off` 时可能出现末尾截断，建议至少保持 `--thinking medium`。
   - 推理等级遵循 `xhigh` > `high` > `medium` > `low`（不超过 `xhigh`）。

---

## 3. 子智能体委派与并行扇出

Pi 环境下按当前宿主能力二选一（优先检测 `$HC_TERMINAL_ID`）：

### 模式 A：Pi 运行在 Herdr 终端内（`$HC_TERMINAL_ID` 已设置，推荐）
直接复用 [`herdr-app.md`](./herdr-app.md) 的 `hc` 编排能力，用交互式持久终端拉起跨厂商异构子智能体（如 `architect`、`sage`、`elder`、`warden` 或显式 `pi`/`agy`/`codex`）：

```bash
hc run --bg --name <role> --cwd "$PWD" <template> "<brief>"
hc wait --children all
hc read --lines 120 <role>
```

- 每次对本机仓库启动子终端必带 `--cwd <目录>` 以加载沿途 `AGENTS.md`。
- 必检 `first_message.sent`；等待一律单次 `hc wait`，禁止 `sleep` 循环。
- 若子终端运行在只读沙箱（如 `elder` 的 `codex -s read-only`），沙箱可能拒绝 `hc send` 写 core lock，直接用 `hc wait <name>` + `hc read <name>` 读取结论。
- 完成后立即 `hc kill <name> && hc rm <name>` 清理一次性子终端。

### 模式 B：独立 Pi 环境（无 `$HC_TERMINAL_ID`）
- 若已安装 Pi subagent 扩展（如 `pi-subagents`），通过扩展提供的后台子智能体工具派发，只读审查通过 `--exclude-tools edit,write` 或扩展的 `readonly` 参数限制写文件，并发写作者使用独立 Git Worktree 隔离。
- 若为纯 skills-only 环境且无子智能体工具，则按序在独立 Worktree 中完成，并在报告中说明未做跨厂商独立审查（对强制要求独立审查的门禁不静默降级）。

---

## 4. 工作区与技能目录

- **项目级生成技能**：`.agents/skills/<skill-name>/`（或 `.pi/skills/<skill-name>/`）
- **用户级生成技能**：`~/.agents/skills/<skill-name>/`（由本地 `skills` 仓库 / `mskills` 管理的写入对应仓库目录）
- **Worktree 隔离**：并发写入或多候选方案对比前使用独立 Git Worktree；若磁盘空间受限或仓库规则禁止另建 worktree，遵循仓库约束并在汇报中说明。

---

## 5. 工作区会话记录审计（`recall`、`reflect`、`show-me-your-work`、`worktree-cleanup`）

- Pi 会话日志位于 `~/.pi/agent/sessions/--<encoded-cwd>--/`（`$PI_CODING_AGENT_DIR` 优先），其中 `<encoded-cwd>` 为工作目录去掉前导 `/` 并将每个 `/` 替换为 `-`。
- 每条对话为 JSONL：首行为 `session` 头，后续记录带 `id` 与 `parentId`，消息条目为 `type: "message"`（`message.role` 为 `user`/`assistant`/`toolResult`）。因文件可能包含分支，须从末条沿 `parentId` 回溯有效主链。
- 严禁跨项目扫描其他工作区的会话目录。
- 随附脚本 `<pstack-dir>/scripts/worktree-audit.mjs` 与 `<pstack-dir>/scripts/reflect/find-transcript.mjs` 原生支持读取 Pi、Claude Code 与 Codex 的会话记录。
