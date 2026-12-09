# 极简及其有效的agent记忆接续实现方案
> 实现思路：编写全局规则注入模型提示词，实现自动/手动接续文档，新开对话模型优先读接续

## 目录说明

- [GLOBAL_RULES.md](./GLOBAL_RULES.md): 全局 rule Agent 的核心行为准则与架构约束。
- [HANDOFF.md](./HANDOFF.md): 工作流 /handoff 的核心逻辑与执行流程。

## 如何使用

以 Antigravity IDE 为例，配置步骤如下：
1. **全局规则**：将 `GLOBAL_RULES.md` 的内容复制并保存至IDE的全局规则/设置中。
2. **工作流文件**：将 `HANDOFF.md` 的内容复制并保存至IDE的工作流配置中(根目录的 `.agent/handoff.md`)。
3. **记忆同步**：在对话结束前执行 `/handoff` 指令。
4. 新开对话时，AI 将自动通过 `.agent/handoff.md` 实现记忆对齐。

### 2. 跨会话记忆恢复
![跨会话记忆演示](./assets/memory_sync.png)
> 开启新对话后，Agent 通过扫描 `.agent/handoff.md` 实现上下文对齐。
