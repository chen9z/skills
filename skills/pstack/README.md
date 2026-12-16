# pstack（单一整合技能版 · 基于 pstack-claude v0.9.188）

参照 [`ninehills/skills/pstack`](https://github.com/ninehills/skills/tree/main/pstack) 的单一整合技能架构，基于 [`michael-denyer/pstack-claude`](https://github.com/michael-denyer/pstack-claude)（`v0.9.188`）整合打包的通用多环境工程与验证技能。

全库原本拆分的 70 个独立技能整合为**单一 `pstack` 技能**（仅保留根 [`SKILL.md`](./SKILL.md) 一个技能注册入口），统一通过 `/pstack ...` 路由调用，默认禁用隐式自动触发（`disable-model-invocation: true` + [`agents/openai.yaml`](./agents/openai.yaml)），并通过 [`env/`](./env/README.md) 按宿主运行环境加载对应的智能体编排与模型配置规范。

## 安装与调用

本目录位于本地 skills 仓库 `skills/pstack/`，经 `mskills` 同步至 `~/.agents/skills/pstack` 与 `~/.claude/skills/pstack` 后，各 Agent 仅注册一个技能：`pstack`。

### 常用调用示例

- **配置当前环境的 Harness、模型与推理预算**：
  ```text
  /pstack setup
  /pstack env=herdr-app setup
  /pstack env=pi setup
  ```
- **执行严谨工程任务（默认进入 Poteto Mode，自动匹配 22 个 Playbooks）**：
  ```text
  /pstack env=herdr-app 修复某缺陷，先复现再修复并给出运行证据
  /pstack env=pi 为存储层新增批量写入接口并完成端到端验证
  ```
  未显式指定 `env=<name>` 时，`Step 0` 会先列出 `env/` 下可用环境（`herdr-app`、`pi`、`antigravity`、`codex`、`claude-code`、`zeron` 及 `generic`），确认后加载对应适配文档。
- **调用内置专项工作流（44 项）或工程原则（24 项）**：
  ```text
  /pstack help
  /pstack how 任务取消链路如何工作？
  /pstack why 这个配置开关当初为何这样设计？
  /pstack architect 先敲定跨模块边界与数据结构
  /pstack arena 并行生成多套方案并跨模型交叉评审融合
  /pstack swarm 对多个子模块并行执行检查并汇总报告
  /pstack interrogate 对当前分支 diff 执行多模型对抗审查
  /pstack thermos 并行运行安全性/正确性与代码质量双路深度审计
  /pstack deslop
  /pstack no-comments
  /pstack babysit
  /pstack fix-ci
  /pstack statechart ...
  ```

## 目录结构

```text
pstack/
├── SKILL.md                      # 唯一技能入口：/pstack 命令路由、Step 0 环境加载、Poteto Mode 核心规范
├── README.md                     # 中文使用与结构说明
├── LICENSE / NOTICE.md           # 上游 MIT 许可证及第三方归属声明
├── agents/
│   └── openai.yaml               # 禁用隐式自动触发配置
├── env/                          # 运行环境适配说明（中文）
│   ├── README.md                 # 环境加载规范、generic 通用基线与新增适配契约
│   ├── herdr-app.md              # Herdr（hc + herdr-app）多终端 Agent 与原生模板编排规范
│   ├── pi.md                     # Pi Coding Agent 工具映射、会话审计与 hc 协同规范
│   ├── antigravity.md            # Google Antigravity 子智能体与工作流编排规范
│   ├── codex.md                  # OpenAI Codex CLI / Desktop 适配规范
│   ├── claude-code.md            # Anthropic Claude Code 适配规范
│   └── zeron.md                  # Zeron 多 Harness 编排规范
├── playbooks/                    # Poteto Mode 的 22 个任务执行剧本（来自 pstack-claude v0.9.188）
├── workflows/                    # 44 个按需加载的专项工作流模块（含 thermos、deslop、babysit、fix-ci 等）
├── principles/                   # 24 个按需加载的工程原则模块
├── references/                   # 子智能体契约、审查代理模板、合并安全与参考文档
└── scripts/                      # watch-pr / ship-pr、worktree-audit.mjs、resume.mjs、reflect、log-decision.sh、statechart
```
