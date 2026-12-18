# Herdr 终端运行规范（`pi` / `agy` / `codex`）

本文件是个人 skills 在 **Herdr**（`hc` 持久终端编排）环境下调度跨模型/跨模板子智能体的唯一运行规范。主会话为 **Commander**，开发与日常操作留在主会话单 CLI 中直接完成，需要独立视角（双轨审查、对抗质疑、注释审查、大改动影响面交叉核验）时，通过 `hc run --bg` 派发跨厂商子终端。

---

## 1. 核心铁律

1. **禁止用宿主内置 `invoke_subagent` 替代 `hc`**：本目录规范下需要子代理的工作流（`deliver`、`interrogate`、`no-comments`、`blast-radius`），一律通过 `hc run --bg` 派发持久交互子终端，以获得真正的跨模型/跨模板独立视角。
2. **前置身份校验**：派发前核对 `$HC_TERMINAL_ID` 并用 `hc ls` 确认不与已有终端重名。
3. **单层委派约束**：被拉起的子终端**未经显式授权严禁再拉起下级子终端**。
4. **持久交互启动（禁用 `-p` / `--print` / `codex exec`）**：所有子终端必须以持久交互模式启动，保持可观察、可 `hc read` 排查。
5. **低频通信原则**：
   - Commander 首条任务一次性给全目标、范围、约束、报告路径与回报地址（`$HC_TERMINAL_ID`）。
   - 子终端仅在完成或阻塞时用 `hc send <Commander地址>` 上报一次（长报告写 `/tmp/*.md` 并附路径），不发“收到”或中途播报。
   - Commander 查进度只用 `hc get` / `hc read`，不发催问；收到汇报若无新指令，不回复“收到”。
6. **禁止 `sleep` 轮询**：并行派发后，通过单次 `hc wait` 等待返回，不在 Shell 循环中反复 wait。
7. **终端清理铁律**：一次性子终端验收完成后立即 `hc kill <t> && hc rm <t>`；只允许清理自己启动的子终端。

---

## 2. 角色映射与模板

角色映射查找顺序：项目级 `.pstack/models.md` -> 同级 [`models.md`](models.md)。

实时查看本机已注册模板：`hc templates`（常见角色：`elder` 深度只读安全/正确性审查、`sage` 独立第二路只读架构/代码质量审查、`verifier` 验证与注释审查、`architect` 架构设计、`coder` 编码实现）。

启动命令规范：

| 规格 | `hc run --bg` 命令 | 关键约束 |
| --- | --- | --- |
| `template:<name>` | `hc run --bg --json --name <role> --cwd "$PWD" <name> "<brief>"` | 优先复用已有模板；首条任务必传回报地址 `$HC_TERMINAL_ID` |
| `pi` | `hc run --bg --json --name <role> --cwd <dir> -- pi --approve [--provider <p>] [--model <id>] [--thinking <lvl>] "<brief>"` | 禁用 `-p` |
| `agy` | `hc run --bg --json --name <role> --cwd <dir> -- agy --dangerously-skip-permissions --model <id> --settings "{\"trustedWorkspaces\":[\"<dir>\"]}" -i "<brief>"` | 初始任务用 `-i`；禁用 `-p` |
| `codex` | `hc run --bg --json --name <role> --cwd <dir> -- codex --no-daemon --dangerously-bypass-hook-trust --dangerously-bypass-approvals-and-sandbox -m <id> -c model_reasoning_effort="<lvl>" -c features.memories=false -c check_for_update_on_startup=false "<brief>"` | 必加 `--no-daemon`；禁用 `codex exec` |

---

## 3. 派发与首条任务模板

每次派发后必检 JSON 返回中的 `first_message.sent`；若为 `false`，先 `hc read <t> --lines 30` 排查弹窗，禁止盲目重发。

首条任务第一行必须指向本目录的 `worker.md` 与 `herdr.md`（替换为实际绝对路径）：

```text
Read <herdr-dir>/worker.md and <herdr-dir>/herdr.md before anything else.
目标：<一句话结果>
范围：<允许读写的目录/文件；只读任务写明严格只读、禁止修改任何文件>
规范：<指向具体 rubric 文件，例如 review-correctness.md / review-quality.md / comment-sicko.md>
约束：遵守沿途 AGENTS.md；未经授权不得启动子 Agent
汇报要求：将完整报告写入 /tmp/<report>.md，并仅在完成或阻塞时用 hc send <Commander地址> "<PASS/BLOCKED + 核心结论 + 报告路径>" 上报一次
```

不确定 `hc` 子命令参数时，直接查 `hc --skill` 或 `hc <subcmd> --help`，禁止猜测拼凑参数。
