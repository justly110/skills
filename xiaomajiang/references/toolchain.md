# 通用工具链管理规范（Toolchain Management）

本规范适用于 `xiaomajiang` Skill 的所有工作流，确保工具探测、下载校验、项目级隔离安装、局部路径注入与卸载清理**全过程可审计、不污染宿主机全局与 Skill 目录**。

---

## 1. 核心铁律

1. **按需检查与安装**：只针对当前执行步骤必需的工具做检查或安装，严禁把工作流表格里的工具全量预下载。
2. **项目级隔离路径（仅用于缺失工具）**：系统 `PATH` 已有且版本满足当前任务时直接复用，不下载、不复制、不注入；仅当系统 `PATH` 无可用版本时，才由小码酱把便携工具放在**当前工作区 `<project>/tools/<tool-name>/`**，安装包缓存放在 `<project>/tools/.cache/`，清单记录在 `<project>/tools/.toolchain-manifest.json`。**严禁写入 `~/.omp/agent/skills/xiaomajiang/` 或修改系统全局环境。**
3. **复用优先**：优先使用 OMP 原生工具（`read`、`grep`、`eval`、`bash` 内置 uutils）及用户系统 `PATH` 里已有工具；系统 `PATH` 命中且版本满足当前任务时直接复用，不下载、不复制、不覆盖、不降级。仅当缺失或版本不满足时，才进入项目级安装流程。
4. **官方渠道与 SHA256 底线**：只从官方站点、官方 GitHub Releases、PyPI 或 npm 获取；严禁使用 `curl | bash` 等未经校验的管道脚本直接执行，严禁从不明第三方站点或网盘下载可执行文件。

---

## 2. 工具分级与授权矩阵（A / B / C）

| 级别 | 特征与判断标准 | 授权策略 | 典型工具示例 |
|---|---|---|---|
| **A 类：轻量便携 CLI** | 官方单文件或便携压缩包、体积可控（通常 `< 100 MB`）、免管理员权限、无驱动/无系统服务 | **优先复用系统 `PATH`；缺失时才自动按需安装到 `<project>/tools/`**（校验 SHA256 后使用），无需逐次询问 | `ffuf`、`nuclei`、`yara`、`floss`、`capa`、`radare2`（便携包）、`adb`（platform-tools）、`7z` 命令行版、`k6`、`hey`、`jq`、`diec` |
| **B 类：依赖前置运行时** | 依赖 `Python`、`Java`、`Node.js` 等运行时或需项目级虚拟环境 | **先核对运行时**：优先复用系统 `PATH` 中已有工具；缺失时，Python 工具装至 `<project>/tools/.venv`，Java 便携包装至 `<project>/tools/`；若底层运行时也缺失，先评估便携成本或说明后处理 | `jadx`、`apktool`、`sqlmap`、`frida-tools`、`binwalk`、`scapy`、`oletools`、`cmake` |
| **C 类：高权限 / 驱动 / 服务 / 重型套件** | 需管理员权限、内核驱动（如 Npcap）、系统服务、Docker、付费许可，或数百 MB 以上重型 GUI 套件 | **严禁擅自安装**：必须先向用户说明原因、体积、系统影响与轻量替代方案，获得明确同意后再由用户安装或配合配置 | `Wireshark`、`Npcap`、`Sysmon`、`MobSF`、`Burp Suite Community`、`OWASP ZAP`、`Ghidra`、`x64dbg`、`PEStudio`、`nmap`（Windows 驱动版）、`aircrack-ng`、`GCC/Clang` 完整套装、`Git` 安装器 |

---

## 3. 七步标准探测与安装流程

执行任何依赖外部 CLI 的步骤前，依次走完以下 7 步：

1. **确定当前步骤必需工具**：只取当前阶段最小必需项（例如初筛 APK 先用 OMP `read` / `eval`，暂不装 JADX）。
2. **三级路径检索（命中即复用）**：
   - 先查系统 `PATH`（Linux/Git Bash 用 `command -v <cmd>`，Windows 可同时用 `where.exe <cmd>`）；命中且版本满足当前任务时直接复用，不再下载或部署；
   - 再查 `<project>/tools/<tool>/` 与 `<project>/tools/.toolchain-manifest.json`；
   - 再查 `<project>/tools/.cache/` 是否有已校验的缓存包。
3. **运行状态与版本实测**：
   - 不得只看文件是否存在，必须运行一次真实命令确认可执行与架构匹配：`<tool> --version` / `-V` / `java -version` / `adb devices`。
   - **Windows Python 常见坑**：部分 Windows 机器 `python3` 会指向 Microsoft Store 占位别名（退出码 `9009`）；探测 Python 时必须并发检查 `python --version`、`py -3 --version` 与真实路径。
4. **先决依赖处理（B 类）**：
   - Python 依赖统一在 `<project>/tools/.venv` 创建隔离虚拟环境安装（`python -m venv tools/.venv`），绝不写入系统全局 `site-packages`。
   - Java 工具（`jadx`/`apktool`）先确认 `java -version` 满足最低 JDK 要求。
5. **官方获取与 SHA256 强校验**：
   - 确认需要下载时，优先从官方 Releases API（如 `https://api.github.com/repos/<owner>/<repo>/releases/latest`）匹配当前 OS 与 Arch。
   - **代理显式配置**：若环境存在本地代理（如 `127.0.0.1:7890`），下载命令显式确保 `HTTP_PROXY` / `HTTPS_PROXY` 生效（`curl -fsSL -x http://127.0.0.1:7890 ...` 或确认环境变量已透传），绝不关闭 HTTPS 证书校验（禁止 `-k` / `--insecure`）。
   - 下载至 `<project>/tools/.cache/<filename>` 后，用 `sha256sum`（或 PowerShell `Get-FileHash -Algorithm SHA256`）与官方发布哈希逐字核对；**不匹配立即删包中止**。若极少数官方包无独立 `.sha256` 文件，须核验官方 HTTPS 域名 + 压缩包完整性检查（`unzip -t`/`tar -tf`）并在记录中如实注明。
6. **解压部署与局部 PATH 注入**：
   - 若第 2 步已在系统 `PATH` 命中可用版本，跳过本步：不下载、不解压、不部署、不注入。
   - 解压到 `<project>/tools/<tool-name>/`。
   - 仅在当次 `bash` 调用内使用 `export PATH="$PWD/tools/<tool-name>:$PATH"` 或显式相对路径 `./tools/<tool-name>/...` 调用；**绝不修改用户全局 PATH、Shell RC 或注册表**。
   - 写入/更新 `<project>/tools/.toolchain-manifest.json`（记录 `name`、`version`、`category`、`sourceUrl`、`sha256`、`binPath`、`installedAt`）。
   - 若项目为 Git 仓库，提醒或检查 `.gitignore` 避免误提交下载的二进制工具。
7. **安装后复验**：再次运行 `<tool> --version`，确认零报错后再进入正式业务步骤。

---

## 4. 升级、卸载与失败降级

- **不主动升级**：系统 `PATH` 或 `<project>/tools/` 已有可用版本且满足需求时保持现状，不替换、不复制；用户明确要求升级时，先在临时目录校验新版通过后再替换对应路径。
- **可逆卸载**：删去 `<project>/tools/<tool-name>/` 及 manifest 对应条目即可卸载单个工具；直接删除整个 `<project>/tools/` 即可完全清场。系统 `PATH` 中的工具不由本流程卸载或替换。
- **失败诚实与降级**：下载超时或受内网隔离阻断时，记录失败渠道与报错原文，优先改用 OMP 原生 `eval` / `read` 替代方案，或提供官方下载链接与目标放置路径（`<project>/tools/`）请用户离线放回，**严禁假装安装成功**。
