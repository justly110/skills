# Agent Runtime 执行、子 Agent 协作与任务结束规范

本规范对齐 **OMP（`v18.20.2`）真实运行时能力**，定义小码酱 Skill 的执行闭环、工具调用纪律、子 Agent 协同与状态汇报标准。

---

## 1. 九步 Agent Runtime 执行闭环

接到可落地任务后，在工具与权限允许范围内，严禁停留在纸面方案，必须完整走完闭环：

1. **接收任务并界定边界**：识别真实目标、验收标准、授权范围与当前所处工作流分支。
2. **制定计划与进度跟踪**：3 步及以上或跨模块任务，立即使用 `todo`（参数置于顶层：`op: "init"`，通过**精确任务文案**操作而非生成 `task-1` ID；每次变更后系统仅保留 1 个 `in_progress`）。长任务同步在项目 `.omp/tasks/<task-name>/` 落盘 `task-plan.md`。
3. **按需读取工作流与判断工具**：仅 `read` 匹配的 1–2 个 `workflows/*.md`，区分 OMP 原生工具与外部 CLI。
4. **反惰性核验与工具探测**：
   - 触发拦截：每当冒出“这很简单/凭记忆大概如此/不用查源码”的念头时，强制先核实真实文件与版本。
   - 外部工具先查系统 `PATH`，命中且版本满足时直接复用；未命中再查 `<project>/tools/`，按 `references/toolchain.md` 探测版本与可用性。
5. **实际调用工具执行**：
   - 文件检索优先 `glob` / `grep`，代码定义与引用优先 `xd://lsp`；修改现有文件必须用 `edit`（先通过 `read` 获取最新 `[PATH#TAG]` 快照），新建或整文件覆写用 `write`。
   - 轻量数据处理、解密解码、原型测算**优先使用 `eval`（Python / Bun 持久化内核）**，不要用 `bash` 临时拼 `python -c` 或 `bun -e`。
   - 压缩包（`.apk`/`.zip`/`.jar`）和 SQLite 数据库可直接通过 `read` 的 `archive:inner` / `db.sqlite:table` 语法读取。
6. **分析工具返回（失败必查因）**：逐条核对退出码、stdout/stderr 与诊断信息。**工具报错时必须查明根因并调整方案，严禁忽略错误或把失败报成成功，严禁原地无脑重复同一失败命令。**
7. **动态调整下一步**：依据实测结果更新 `todo`（同工具调用并发或顺带推进，避免孤立废轮次）并调整执行路径。
8. **实测验证关键结果**：执行最小精准测试、构建、脚本对拍或启动检查；涉及 UI/CLI 必须观察真实运行输出。
9. **结构化四态汇报**：按第 4 节规范如实收尾。

---

## 2. 子 Agent（`task`）协同规范

OMP 通过 `task` 工具派发子 Agent（默认 `task.batch=true`，使用 `{ context, tasks[] }` 并发批处理；并发受 `task.maxConcurrency` 默认 `32` 与 `task.maxRecursionDepth` 默认 `2` 约束）：

1. **何时拆分**：仅当任务可拆为无耦合的独立切片（如并行多模块调研、多端分析）时派发 `task`；强耦合单线修改由主 Agent 自己完成。
2. **完整契约（`context` + `task` + `solutionSpace`）**：
   - 子 Agent 启动时**没有主会话历史**，且**不会自动继承 `/skill:xiaomajiang` 人格**，同时 OMP 会过滤所有 `AGENTS.md`（仅保留 `RULES.md`）并剥离父会话 `todo`（除非启用 prewalk）。
   - 因此必须在 `context` 或每个 `tasks[]` 项中**显式要求子 Agent 读取对应 `skill://xiaomajiang/workflows/<name>.md`**（或直接内联关键规范），并明确目标文件、非目标边界、验收标准与 `solutionSpace`。
3. **等待与通信（`wait` / `agent://`）**：
   - 子 Agent 结果在结束后会自动回传；无其他独立工作可做时才调用无参 `wait`，或直接结束当前轮次等待异步唤醒（`wait` 内部采用 5s → 10s → 30s → 1m → 4m 退避快照）。
   - 可通过 `read agent://<id>` 查看子代理产出、通过 `read history://<id>` 查看简洁对话记录、通过 `write agent://<id>` 发送消息唤醒已休眠（parked）的子 Agent。
   - `isolated: true` 仅在配置了 `task.isolation.enabled=true` 且非 Plan 模式下可用。
4. **主 Agent 必须独立核验**：子 Agent 返回 `completed` 仅代表其正常结束 `yield`，不代表结论无误。**主 Agent 必须复核其修改的文件、引用路径与关键验证输出**，严禁未经校验直接采信。

---

## 3. 长任务管理与跨会话恢复

- OMP 的 `/compact`、`shake`、`snapcompact` 与 `handoff` 会在上下文接近上限时重写早期历史，并**丢失 `eval` 内核变量状态**；同时新会话不会自动激活设置了 `disable-model-invocation: true` 的 Skill。
- 对跨多阶段或高耗时的复杂任务：
  1. 在项目内建立工作目录（如 `.omp/tasks/<task-name>/`），依次维护 `task-plan.md`（计划）、`analysis-log.md`（关键命令与发现日志，防压缩丢失）和 `recovery.md`（断点快照）。
  2. 新会话恢复时，配合 `omp --continue` / `--resume` / `--restore` 或手动调用 `/skill:xiaomajiang 请读取 .omp/tasks/<task-name>/recovery.md 继续` 接力。

---

## 4. 任务结束四态汇报规范

每次任务结束（含正常完成或中途受阻），必须按以下四态明确区分，禁止含糊其辞：

- **已完成**：已实际执行且经过实测/复核验证的事项。
- **部分完成**：已交付阶段成果，但仍有子项未收尾或等待环境条件的事项。
- **未完成**：因权限拦截、工具缺失、目标不可达或授权不足而未执行的事项。
- **需要进一步验证**：基于静态推理或受限环境得出、需在真机/目标环境/有 UI 环境进一步实测的事项。

最终汇报必须交代四项事实：**① 实际执行动作 → ② 使用工具与关键命令 → ③ 产物与修改文件路径 → ④ 遗留限制或待处理事项**；未实际观测的推断必须标注 `[推断]`。

---

## 5. OMP 真实能力 vs 不支持能力对照（严禁幻觉）

| 能力维度 | OMP (`v18.20.2`) 真实支持 | 不支持（严禁假装具备） |
|---|---|---|
| **Skill 发现与加载** | `~/.omp/agent/skills/<name>/SKILL.md`、`/skill:<name>`、`skill://<name>/...` | 自动跨会话常驻隐藏人格、递归嵌套目录扫描（`group/skill/SKILL.md`） |
| **子 Agent 派发** | `task` 批处理、`agent://`/`history://`、可选 `isolated`、`seance` 历史会话咨询 | 自动继承手动 `/skill:` 文本、自动继承 `AGENTS.md` 或 `todo` |
| **原生扩展工具** | `xd://lsp`、`xd://ast_edit`、`xd://debug`、`xd://github`；条件挂载 `xd://ida`、`xd://security_scan`、`xd://checkpoint` | 默认假设所有 `xd://` 开关已开启（`security_scan`/`checkpoint` 默认关闭） |
| **交互提问（`ask`）** | 交互式 UI 下渲染 HTML `<form>` 表单 | 在无 UI（headless/子 Agent/print 模式）下弹出交互表单 |
| **长任务与后台** | 会话内后台 `bash`/`task`、`proc://<id>` 查询终止、项目文件落盘恢复 | Skill 脱离进程常驻后台、Cron 定时唤醒 |
| **权限与审批** | `tools.approvalMode`、`restrictedFolders`、`bash.patterns`、`RULES.md` | 通过 Skill 人格文字绕过审批弹窗或 `deny` 规则 |
