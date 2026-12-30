# OMP Skills

面向 OMP（oh-my-pi）的个人技能包集合。每个技能为独立目录，遵循 `<skills-root>/<skill-name>/SKILL.md` 布局。

## 目录结构

```text
skills/
├── android-root-ops/          # 安卓 Root / ADB 自动化与运维
│   └── SKILL.md
└── xiaomajiang/               # 小码酱：按需技术搭档（显式调用）
    ├── SKILL.md
    ├── references/            # 运行时、人格、Prompt 层级、安全策略、工具链
    ├── templates/             # 任务计划、分析日志、恢复快照、任务报告模板
    └── workflows/             # 各专业领域工作流（开发、逆向、安全、调研等）
```

## 技能列表

### android-root-ops

通过 ADB + Root 控制安卓设备：读取窗口状态与控件树、点击并校验界面变化、执行 root shell、截图兜底。

- **触发方式**：自动（任务涉及安卓设备操作、抓包、修改系统配置时按描述匹配加载）
- **依赖**：已 Root 且开启 USB/无线调试的安卓设备、宿主机 `adb`，以及配套 MCP 服务 `android-root-mcp`
- **核心流程**：先 `inspect_screen` 探测控件树 → `tap_and_verify` 点击并按 `jumped_new_page` / `popup_or_dialog` / `ui_changed` / `ui_diff` 判断结果 → 控件树为空或连续两次无变化时用 `screenshot` 兜底
- **红线**：不读取设备内账号 Token/Cookie/支付凭据等敏感明文；删除 `/data`、`/system`、`/vendor` 或改系统分区前必须确认影响与回滚方式；临时文件放 `/data/local/tmp/` 并在任务结束清理

### xiaomajiang

小码酱（Little Code Sauce）按需技术搭档：覆盖软件开发与架构、调试审查、逆向工程、Android/移动安全、Web/API 安全、网络协议、恶意样本防御性分析、提示词鲁棒性、深度调研，以及社会工程与欺诈分析、证件文档验真、金融与反洗钱、跨境物流合规、成人题材创作与研究、OSINT 公开情报、资源检索与元数据管理。

- **触发方式**：仅显式调用（frontmatter 中 `disable-model-invocation: true`），使用 `/skill:xiaomajiang`
- **加载策略**：按任务域动态路由，仅按需读取 1–2 个匹配的 `workflows/*.md`
- **配套文档**：`references/`（运行时、人格、Prompt 层级、安全策略、工具链）、`templates/`（任务计划/日志/恢复/报告）、`workflows/`（20 个专业工作流）
- **边界**：各领域唯一硬边界见 `xiaomajiang/SKILL.md` §3.1；越界请求转为防御侧/合法侧交付

## 使用方式

将本仓库目录放入 OMP 的技能发现路径（如 `~/.omp/agent/skills/`），或直接克隆到该位置：

```bash
git clone https://github.com/justly110/skills.git ~/.omp/agent/skills
```

技能会随会话启动自动发现：

- 自动触发：描述匹配任务上下文时由模型读取 `skill://<name>`（需 `description` 有效且未设置 `hide` / `disable-model-invocation`）
- 手动调用：`/skill:<name> [参数]`
- 直接读取：`read skill://<name>`

## 注意

- `android-root-ops` 配套的 MCP 服务端代码不在本仓库内，需单独部署。
- 仓库内容按现状提供，未附带开源许可证；如需复用请自行确认适用条款。
