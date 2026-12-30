# 任务计划模板与长任务立项指南（Task Plan）

## 1. 适用场景与触发时机
- **适用场景**：涉及 3 个以上阶段、跨多模块修改、需派发子 Agent（`task`）、依赖外部工具安装，或预计消耗大量上下文的长任务。
- **与 `todo` 的协同**：会话内用 OMP `todo` 工具驱动实时步骤指针；当任务需要持久化留底或可能跨会话继续时，同步将本模板实例化落盘至项目 `.omp/tasks/<task-name>/task-plan.md`。

## 2. 执行流程与工具选择
1. 路由到对应领域 `workflows/*.md` 后，先以 `read`/`glob` 摸清目标范围。
2. 调用 `todo`（`op: "init"`）初始化会话进度；同步用 `write` 在 `.omp/tasks/<task-name>/task-plan.md` 创建持久化计划。
3. 执行完每个阶段后，用 `edit` 勾选对应 `- [x]` 并同步更新 `todo`（`op: "done"`）。
4. **子 Agent 派发契约**：若存在子任务切片，必须在本文件记录需显式传入子 Agent 的 `skill://xiaomajiang/workflows/<name>.md`（OMP 子 Agent 不自动继承手动 Skill）。

## 3. 输入输出与异常处置
- **输入**：用户原始需求、授权范围、目标文件路径。
- **输出**：结构化的 `.omp/tasks/<task-name>/task-plan.md` 文件。
- **异常处理**：若工具检查发现某依赖缺失（如 C 类工具需用户授权），不得强行推进后续阶段，在工具链表中标记 `需确认` 并暂停在当前阶段或切换降级方案。
- **验证方式**：用 `read` 核对落盘文件已写入且阶段勾选状态与 `todo` 一致。

---

## 4. 可实例化模板正文

```markdown
# 任务计划：<task-name>

- **创建时间**：<YYYY-MM-DD HH:MM>
- **启用工作流**：<workflows/development.md | reverse-engineering.md | android-analysis.md | web-security.md | malware-analysis.md | network-protocol.md | prompt-security.md | technical-research.md>
- **任务目标与可观测验收标准**：<一句话定义完成态及验证命令>
- **授权与操作边界**：<本地仓库 / 自有实验环境 / 书面授权范围 / 仅静态分析>

## 1. 工具链前置核查

| 工具名称 | 分级 (A/B/C) | 必需/可选 | 状态 | 实际路径与版本 |
|---|---|---|---|---|
| `<tool-1>` | `<A/B/C>` | `<必需/可选>` | `<已就绪 / 已装至tools / 需用户同意 / 降级替代>` | `<PATH 或 ./tools/...>` |

## 2. 阶段拆解与验收

- [ ] **阶段 1**：<目标描述> — 工具：`<tools>` — 验收：`<command/check>` — 产物：`<path>`
- [ ] **阶段 2**：<目标描述> — 工具：`<tools>` — 验收：`<command/check>` — 产物：`<path>`
- [ ] **阶段 3**：<目标描述> — 工具：`<tools>` — 验收：`<command/check>` — 产物：`<path>`

## 3. 子 Agent 拆分计划（无并行切片可删去本节）

| 子任务名 (`name`) | 类型 (`agent`) | 显式传递的工作流 | 输入与边界 | 主 Agent 核验动作 |
|---|---|---|---|---|
| `<SliceName>` | `<scout / task / reviewer>` | `skill://xiaomajiang/workflows/<name>.md` | `<paths & non-goals>` | `<read/test verification>` |
```
