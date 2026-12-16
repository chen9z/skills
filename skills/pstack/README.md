# pstack（Herdr 单一整合技能版 · 基于 pstack-claude v0.9.188）

参照 [`ninehills/skills/pstack`](https://github.com/ninehills/skills/tree/main/pstack) 的单一整合技能架构，基于 [`michael-denyer/pstack-claude`](https://github.com/michael-denyer/pstack-claude)（`v0.9.188`）打包，并专为 **Herdr 终端环境（`pi` / `agy` / `codex`）** 定制精简。

全库原本拆分的 70 个独立技能整合为**单一 `pstack` 技能**（仅保留根 [`SKILL.md`](./SKILL.md) 一个技能注册入口），默认禁用隐式自动触发（`disable-model-invocation: true` + [`agents/openai.yaml`](./agents/openai.yaml)），且**直接锁定 Herdr 环境，不再在启动时询问 `env`**。

## 调用方式

经 `mskills` 同步至 `~/.agents/skills/pstack` 和 `~/.claude/skills/pstack` 后，在 Herdr 的 `pi`（`/skill:pstack ...`）、`agy`（`/pstack ...`）或 `codex`（`$pstack ...`）中直接调用：

- **调整角色与模型/模板映射**（默认已预置在 [`models.md`](./models.md)，可随仓库同步）：
  ```text
  /pstack setup
  ```
- **执行严谨工程任务（默认进入 Poteto Mode，自动匹配 22 个 Playbooks）**：
  ```text
  /pstack 修复某缺陷，先复现再修复并给出运行证据
  /pstack 为存储层新增批量写入接口并完成端到端验证
  ```
- **调用专项工作流（44 项）或工程原则（24 项）**：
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
├── SKILL.md                      # 唯一技能入口：命令路由、Poteto Mode 核心规范
├── models.md                     # 默认角色 → 模板/模型映射表（随 skills 仓库同步）
├── README.md                     # 中文使用与结构说明
├── LICENSE / NOTICE.md           # 上游 MIT 许可证及第三方归属声明
├── agents/
│   └── openai.yaml               # 禁用隐式自动触发配置
├── env/
│   └── herdr-app.md              # Herdr 唯一运行规范（hc 编排 + pi / agy / codex + 本地模板）
├── playbooks/                    # Poteto Mode 的 22 个任务执行剧本
├── workflows/                    # 44 个按需加载的专项工作流模块
├── principles/                   # 24 个按需加载的工程原则模块
├── references/                   # 子智能体契约、审查代理模板、合并安全与参考文档
└── scripts/                      # watch-pr / ship-pr、worktree-audit.mjs、resume.mjs、reflect、log-decision.sh、statechart
```
