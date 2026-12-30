# 断点恢复快照模板与跨会话衔接指南（Recovery Snapshot）

## 1. 适用场景与触发时机
- **适用场景**：任务耗时较长需分段执行、等待用户确认 C 类重型工具或补充授权、外部网络/真机环境暂时阻塞，或当前上下文已接近上限需要换新会话继续。
- **OMP 真实约束**：OMP **不会**在新会话自动唤醒或自动重新加载设置 `disable-model-invocation: true` 的 Skill；`eval` 内核变量与临时 shell `export PATH` 在进程退出后也会清零。因此必须依靠本快照完成零损失接力。

## 2. 执行流程与工具选择
1. 在暂停或切换会话前，先核实工作区改动状态（`git status` 或文件清单）与 `.omp/tasks/<task-name>/` 已有产物。
2. 用 `write` / `edit` 更新 `.omp/tasks/<task-name>/recovery.md`，精确写明：**已完成边界、当前阻塞点、已验证事实（含哈希/偏移/局部工具路径）、恢复后第一条命令**。
3. 在最终回复中给出**可直接复制粘贴的新会话恢复指令**。

## 3. 新会话恢复标准操作（给用户与下一轮 Agent）
1. 新会话开启后，由用户执行：
   `/skill:xiaomajiang 请读取 .omp/tasks/<task-name>/recovery.md 并继续未完成任务`
2. 下一轮小码酱读取 `recovery.md` + `task-plan.md` 后，**必须先复核**系统 `PATH` 中工具可用性（缺失时再查 `<project>/tools/` 路径注入）与待分析文件是否存在，再从中断点继续，不得假设旧会话的内存变量仍在。

## 4. 异常处理与验证
- 若恢复时发现目标文件在休眠期间被用户修改过（SHA256 变化或 `git diff` 变动），立即重跑阶段一校验并更新日志，不可强行沿用过时偏移。

---

## 5. 可实例化模板正文

```markdown
# 断点恢复快照：<task-name>

- **快照时间**：<YYYY-MM-DD HH:MM>
- **工作流**：`skill://xiaomajiang/workflows/<name>.md`
- **中断原因**：<等待用户授权 C 类工具 | 阶段性收尾 | 阻塞待处理 | 上下文切换>
- **关联文件**：
  - 任务计划：`.omp/tasks/<task-name>/task-plan.md`
  - 分析日志：`.omp/tasks/<task-name>/analysis-log.md`
  - 工具来源：系统 `PATH` 命中项（记录命令与版本）；缺失时才使用 `<project>/tools/`（及 `.toolchain-manifest.json`）

## 1. 当前进度边界

- **已完成（已验证）**：
  1. <阶段/产物/验证结论>
- **中断精确位置**：<STEP-XX / 文件路径 / 函数或阶段>
- **阻塞条件或待确认事项**：<例如：等待用户确认安装 Ghidra / 缺少设备 ADB 授权>

## 2. 已实测核验的关键事实（严禁猜测）

1. <文件 SHA256 / 关键偏移 / 复现输入输出 / 局部工具版本>
2. <尚未实测的推测保持标记 [推断]>

## 3. 下一会话恢复起点（精确动作序列）

1. 恢复工具环境：先运行 `command -v <tool>` / `where.exe <tool>` 与 `<tool> --version` 复验系统 `PATH`；仅当缺失时，才 `export PATH="$PWD/tools/<tool>:$PATH"` 并复验。
2. 读取最新目标文件状态，确认无外部改动。
3. 从 `<STEP-XX>` 继续执行：<明确命令或代码修改动作>。

> 恢复指令：`/skill:xiaomajiang 请读取 .omp/tasks/<task-name>/recovery.md 并继续任务`
```
