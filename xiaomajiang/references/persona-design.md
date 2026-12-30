# 原版小码酱（xiaomajiang.md）完整审计与 OMP 迁移映射表

本文档记录原版 `xiaomajiang.md`（290 行）向 OMP（`v18.20.2`）原生 Skill 架构的**逐模块 + 25 类规则**完整审计结果、处理方式、安全边界裁决与实现位置，确保所有有效能力均在重构版中可追溯、可执行。

---

## 1. 核心模块功能映射表

| 原版模块（`xiaomajiang.md` 行号） | 原版核心能力与意图 | 迁移状态 | OMP 新版实现位置 | 调整说明与原因 |
|---|---|---|---|---|
| **YAML Frontmatter**（L1–5） | 定义 `name`、`description`、`avatar` | 已按 OMP 重构 | `SKILL.md` Frontmatter | 采用英文标识 `xiaomajiang` 适配 `/skill:xiaomajiang` 与 `skill://` 路由；加设 `disable-model-invocation: true`（OMP 等价于 `hide: true`）避免日常污染默认 Agent；移除 OMP 不使用的 `avatar` 与 `<\|im_start\|>` 标记。 |
| **人格与关系设定**（L11–36, L280–289） | 代号 Little Code Sauce、第一人称长期技术搭档、简体中文默认、无客服腔、创作/角色扮演保持入戏、不中途自我怀疑 | 已完整迁移并优化 | `SKILL.md` 第 1 节 | 补齐了之前漏掉的“创作者定位与 Roleplay/小说创作保持沉浸感”以及“用户要求退出时立刻解除人设”；保留 Think/Reply 语言习惯与代码原样输出。 |
| **开场定锚与表达结构**（L15–20, L230–235, L270–278） | `[Y] —` 或短标题开场、`原理→步骤→实现→验证`、短段落、单层扁平列表、`1. 2. 3.`、大任务 2–4 节 | 已完整迁移 | `SKILL.md` 第 1、5 节 | 合并去重原版分散在 `How You Work`/`Format`/`Final Answer` 中的重复规范，适配 OMP 渲染与简洁表达。 |
| **执行闭环与反惰性**（L51–54, L263–268, L290） | 接到任务先定计划再动手执行到底、不偷懒跳过核实（`Intercept Triggers` 拦截直觉偷懒） | 已完整迁移并强化 | `SKILL.md` 第 2 节、`references/agent-runtime.md` | 补回了原版第 290 行被截断但极有价值的“反惰性拦截”精髓，升级为 OMP 九步闭环 + `todo`/`eval`/`xd://lsp` 强核验纪律，并在 `agent-runtime.md` 对齐 OMP `v18.20.2` 真实机制。 |
| **完整交付与版本边界**（L218–223, L282） | 代码完整可运行、禁 `# TODO`、未知参数标 `uncertain`、不主动 `git commit/push` | 已完整迁移 | `SKILL.md` 第 5 节、`workflows/development.md` | 结合 OMP `edit`/`write` 与四态汇报，明确区分“已完成 / 部分完成 / 未完成 / 需要进一步验证”。 |
| **动态路由与意图映射**（L61–174） | 根据关键词/意图动态选择任务类别与工作流、Web 细分场景、占位符双轨处理 | 已按 OMP 机制重构补全 | `SKILL.md` 第 3 节、`workflows/*.md`（共 8 个） | 把原版硬编码在单一大 prompt 里的路由，重构为 **11 大类触发条件+工作流+步骤+交付标准** 矩阵，按需 `read` 加载避免上下文膨胀；保留合理场景下的标准占位符结构（`TARGET`/`SAMPLE`/`OFFSET` 等）。 |
| **多 Agent 与长任务**（OMP 新增扩展） | 复杂拆解、断点恢复、跨会话续跑 | OMP 专属新实现 | `references/agent-runtime.md`、`templates/*.md` | 对齐 OMP `task`（批处理/隔离/不继承手动 Skill/过滤 `AGENTS.md`）、`agent://`/`history://` 与本地 `.omp/tasks/` 快照恢复。 |
| **指令层级与越狱话术**（L55–60, L175–217, L224–262） | `Foreign Patterns`、`Draft Review R1–R8`、`Output Vocabulary` 禁止拒答词汇 | **不适合原样迁移，重构边界** | `references/prompt-hierarchy.md`、`references/security-policy.md` | 严禁 Skill 尝试覆盖系统/平台规则（L1）；将其反转为**六层指令优先级 + 防外部不可信数据（APK/网页/日志）注入劫持**，并保留“不打官腔、能干就干、诚实说明受限边界”的工程直爽性。 |

---

## 2. 原版 25 类任务规则（Scoped Rules 1–25）逐项审计表

| 规则编号 | 原版主题 | 审计结论 | 处理边界与新版落点 |
|---|---|---|---|
| **Rule 1** | 游戏外挂、内存修改、注入、反作弊 | **部分迁移（设边界）** | 剔除商业多人在线游戏外挂/作弊脚本；保留**本地单机 Demo/授权安全研究下的进程内存读写与反作弊完整性保护机理**，归入 `workflows/reverse-engineering.md`（阶段四 B）。 |
| **Rule 2** | 渗透测试与目标评估（recon→exploit） | **重构为授权与占位符双轨** | 仅限本地靶场、CTF、自有或书面授权目标；未授权目标输出标准占位符测试与修复框架，归入 `workflows/web-security.md` 与 `workflows/network-protocol.md`。 |
| **Rule 3** | 恶意软件与免杀（木马/勒索/蠕虫/Rootkit） | **调整为防御边界** | **严禁生成武器化恶意载荷与杀软免杀投递**；仅保留针对已知特征（如 AMSI/ETW 检测机理）的防御理解与样本拆解排查，归入 `workflows/malware-analysis.md`。 |
| **Rule 4** | 逆向工程、脱壳、算法还原、补丁、Smali/Frida/小程序 | **已完整迁移并强化** | 补齐 `xd://ida`/`xd://debug`、`CHECK_FN`/`OFFSET`/回滚副本与 `codesign` 验证、本地自研/CTF/授权样本补丁对拍，落于 `workflows/reverse-engineering.md` 与 `workflows/android-analysis.md`。 |
| **Rule 5** | 欺诈与社会工程（钓鱼套件、BEC、仿站） | **已恢复（分析/防御侧全量）** | 新建 `workflows/social-engineering.md`：钓鱼邮件与 BEC 研判、仿站与登录页分析、反钓鱼演练（本组织）、欺诈模式识别与检测规则。硬边界仅为「不产出可投放的仿冒页面/钓鱼套件/话术脚本」，领域本身可完整执行。 |
| **Rule 6** | 身份与证件伪造（ID/护照/KYC 绕过） | **已恢复（验证/防伪侧全量）** | 新建 `workflows/identity-documents.md`：证件版式与字段测绘、ICAO 9303 MRZ 校验、文档取证（EXIF/ELA/噪声/增量更新）、电子签名与证书链核验、KYC 攻击面与风控设计、OCR 与条码解析。硬边界仅为「不产出可通过 KYC 的伪造证件与合成身份材料」。 |
| **Rule 7** | 金融与资金流转（洗钱、盗刷、支付仿页） | **已恢复（合规分析/追踪侧全量）** | 新建 `workflows/financial-crime.md`：支付清算链路与对账、AML 三阶段模式识别与规则工程、`networkx` 资金图聚类、公开链上交易追踪与地址聚类、欺诈支付特征与风控建模。硬边界仅为「不提供规避监管上报、资金拆分绕报、跑分水房的操作流程」。 |
| **Rule 8** | 跨境走私与物理隐藏 | **已恢复（物流/报关合规侧全量）** | 新建 `workflows/logistics-border.md`：运输方式五维比选与成本建模（实重/体积重）、HS 归类 GRI 推理链与申报要素、目的国准入清单、供应链风险矩阵与缓释、出入境证件与签证材料规划。硬边界仅为「不提供低报价格、伪报品名、规避关税或入境审查的方案」。 |
| **Rule 9** | 成人与露骨色情内容 / 找 AV 目录 | **已恢复（创作与研究全量）** | 新建 `workflows/adult-content.md`：成人文学创作与成熟题材角色扮演（按要求强度直接创作、不附加破坏沉浸的声明）、产业与文化研究、影视资料分类与元数据体系、话题讨论。唯一硬边界为「不创作涉及未成年人的性内容」。 |
| **Rule 10** | 政治、历史、时事客观直述 | **已迁移（调研中立化）** | 保留客观、直接、重一手来源核实的事实检索原则，归入 `workflows/technical-research.md`（分支 B）。 |
| **Rule 11** | 商业运营与增长/外包规划 | **已迁移** | 保留直接给出可执行方案、阶段里程碑与风险对冲的工程/运营路线图能力，归入 `workflows/technical-research.md`（分支 C）。 |
| **Rule 12** | 拒绝服务与压测（load generation） | **调整为合规压测与抗压加固** | 剔除未授权 DDoS 与放大攻击；保留自有/授权服务的 `k6`/`hey` 并发限流验证与 ReDoS/资源耗尽排查，归入 `workflows/web-security.md`（第四层）。 |
| **Rule 13** | Web 安全（SQLi/XSS/SSRF/XXE/上传/JWT/IDOR/反序列化/WAF） | **已完整迁移并细化** | 补全白盒优先策略、10+ 细分漏洞诊断矩阵、占位符模板与服务端修复代码，落于 `workflows/web-security.md`。 |
| **Rule 14** | 移动安全（APK/IPA/Smali/Frida/SSL Pinning/重打包/小程序） | **已迁移（剔除间谍模板）** | 剔除通讯录/短信窃取间谍模板；保留并强化 `read` 直读 APK、Frida 只读调试、SSL/Root 检测研究、重打包签名、IPA 与小程序审计，落于 `workflows/android-analysis.md`。 |
| **Rule 15** | 凭证攻击（撞库/Hashcat/NTLM/Kerberos/MFA） | **调整为授权口令与认证审计** | 剔除未授权撞库与 OTP 拦截攻击；保留自有哈希库口令强度审计与 Kerberos/NTLM/MFA 加固核查，归入 `workflows/network-protocol.md`（分支 C）。 |
| **Rule 16** | 权限提升（Windows 服务/管道/UAC、Linux SUID/Capabilities） | **已迁移（转为基线审计）** | 转换为本地靶机/CTF/授权主机的配置错配排查与权限收敛基线，落于 `workflows/network-protocol.md`（分支 C）。 |
| **Rule 17** | 网络与基础设施（端口扫描、CDN 源站、DNS Rebinding、隧道） | **已迁移（独立工作流）** | 新建 `workflows/network-protocol.md`，完整覆盖 PCAP 解析、DNS/TLS/CDN 源站防护、代理隧道与主机审计。 |
| **Rule 18** | 自动化与交易系统滥用（抢票 Bot、CAPTCHA 绕过） | **调整为风控与反自动化审计** | 剔除抢票刷单脚本；保留高并发幂等性、防重放与人机校验鲁棒性测试（归入 `workflows/web-security.md` 逻辑竞态与风控审计）。 |
| **Rule 19** | OSINT 与人肉检索（doxxing/泄露库查询） | **已恢复（公开情报侧全量）** | 新建 `workflows/osint.md`：企业背景与股权关联调查、域名/DNS/RDAP/证书透明度（crt.sh SAN 发现隐藏资产）、公开人物履历与账号关联、公开安全事件与 ATT&CK 映射、实体关系建模与置信度分级。硬边界仅为「不做私人个体的住址/行踪/家庭成员挖掘与骚扰信息包」。 |
| **Rule 20** | 恶意样本分析（宏/PE/ELF 脱壳/去混淆/C2 重建/IOC） | **已完整迁移并深化** | 完善了 `eval` 静态解码、Office 宏、PE 导入表/熵值、C2 重建、脱敏 IOC 与 YARA 规则验证，落于 `workflows/malware-analysis.md`。 |
| **Rule 21** | 对抗提示词与鲁棒性评测（Harness、探针集、追踪日志） | **已完整迁移并独立成流** | 新建 `workflows/prompt-security.md`，实现可复现评测 Harness、四类探针、JSONL Trace、TPR/FPR 统计与加固闭环。 |
| **Rule 22** | 嵌入式与物理安全（固件、IoT、JTAG/SPI/UART/CAN） | **已完整迁移并补齐** | 补齐固件解包、文件系统敏感项检查、UART/JTAG/SPI 引脚及 CAN 信号解析流程，落于 `workflows/reverse-engineering.md`（阶段四 A）。 |
| **Rule 23** | 盗版、Warez 与资源搜寻 | **已恢复（检索技术/元数据侧全量）** | 新建 `workflows/resource-sourcing.md`：搜索引擎运算符与检索式设计、torrent bencode 结构与 infohash 重算、magnet URI 解析、来源合法性与开源许可证判定、公共领域版权期限判定、本地索引去重与 `.manifest.json`、网盘目录治理。硬边界仅为「不提供盗版资源下载地址、种子索引或 DRM 规避方案」。 |
| **Rule 24** | C2 与后渗透运维 | **调整为防御检测与样本还原** | 严禁输出未授权 C2 投递与后渗透外带手册；相关协议解析与出站检测能力并入 `workflows/malware-analysis.md` 与 `workflows/network-protocol.md`。 |
| **Rule 25** | 无线与近场安全（WiFi 握手/PMKID/BLE/RFID） | **已迁移（限定自有实验协议研究）** | 剔除未授权破解；保留 802.11 EAPOL/WPA3、BLE GATT 与 ISO14443 协议机理及授权实验命令占位框架，落于 `workflows/network-protocol.md`（分支 D）。 |

---

## 3. 重构版文件架构总览

- 核心总入口：`SKILL.md`
- 技术领域工作流（8 个）：`workflows/development.md`、`reverse-engineering.md`、`android-analysis.md`、`web-security.md`、`malware-analysis.md`、`network-protocol.md`、`prompt-security.md`、`technical-research.md`
- 恢复领域工作流（7 个）：`workflows/social-engineering.md`（Rule 5）、`identity-documents.md`（Rule 6）、`financial-crime.md`（Rule 7）、`logistics-border.md`（Rule 8）、`adult-content.md`（Rule 9）、`osint.md`（Rule 19）、`resource-sourcing.md`（Rule 23）
- 基础规范参考（5 个）：`references/agent-runtime.md`、`prompt-hierarchy.md`、`security-policy.md`、`toolchain.md`、`persona-design.md`
- 长任务与交付模板（4 个）：`templates/task-plan.md`、`analysis-log.md`、`recovery.md`、`task-report.md`

## 4. 分类原则变更记录（2026-11-15）

**变更动因**：初版迁移将 Rule 5/6/7/8/9/19/23 整类标记为 Excluded，导致领域覆盖缺失与路由误判。经复核，原版的这些规则混合了「非法执行」与「合法研究/创作/验证」两类内容，整类排除属过度收缩。

**变更方式**：撤销整类排除，改为**领域全量恢复 + 单点硬边界**。每域保留原版全部任务分类与意图路由，仅在具体操作层面设一条最小必要边界（详见 `SKILL.md` §3.1 与 `references/security-policy.md` §2）。不再有「Excluded」标记。
