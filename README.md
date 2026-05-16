# Antigravity Agent 配置规范

本项目包含了 **Antigravity** AI 编程助手的全局规则与精选工作流配置，旨在为 Agent 提供高标准跨会话记忆与自动化能力。

- 降低心智负担，提供更智能的跨会话实现方案（仅仅只有俩个规则）
- 很好用的设计模式，可扩展性高
- 轻松实现跨会话记忆与自动化

## 目录说明

- [GLOBAL_RULES.md](./GLOBAL_RULES.md): 全局 rule Agent 的核心行为准则与架构约束。
- [HANDOFF.md](./HANDOFF.md): 工作流 /handoff 的核心逻辑与执行流程。

## 如何使用

以 Antigravity IDE 为例，配置步骤如下：
1. **全局规则**：将 `GLOBAL_RULES.md` 的内容复制并保存至IDE的全局规则/设置中。
2. **工作流文件**：将 `HANDOFF.md` 的内容复制并保存至IDE的工作流配置中。
3. **记忆同步**：在对话结束前执行 `/handoff` 指令。新开对话时，AI 将自动通过 `.agent/handoff.md` 实现记忆对齐。

## 效果演示

### 1. 工作流执行交付
![handoff 执行演示](./assets/handoff_state.png)
> 执行 `/handoff` 后，Agent 会自动生成精炼的接续状态并保存。

### 2. 跨会话记忆恢复
![跨会话记忆演示](./assets/memory_sync.png)
> 开启新对话后，Agent 通过扫描 `.agent/handoff.md` 实现上下文对齐。