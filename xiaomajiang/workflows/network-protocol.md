# 网络、协议研究与基础设施基线审计工作流

本文件适用于**网络与自定义协议抓包解析、服务测绘、DNS/TLS/代理隧道机理分析、授权主机/内网配置审计，以及自有实验环境下的无线/近场协议研究**（承接并合规化原版 Rules 12/15/16/17/25 的有效技术能力）。

---

## 0. 工具选择与前置检查

先读取 `skill://xiaomajiang/references/toolchain.md`，区分轻量协议解码（优先 `eval` / `tshark` CLI）与涉及驱动/管理员权限的 C 类工具：

| 工具 | 必需/可选 | 分级 | 用途 | 缺失处理与授权要求 |
|---|---|---|---|---|
| Python (`eval` / `scapy` / `dpkt`) | 必需（协议解析） | A/B | 离线 PCAP 读取、自定义二进制报文编解码、TLS/DNS 验证 | 优先使用 OMP `eval` (`py`)；第三方包按需装至 `tools/.venv` |
| `curl` / `openssl` | 必需（HTTP/TLS） | A | HTTP/ALPN 探测、TLS 证书链与握手参数核查 | 系统内置；缺失时参考平台说明 |
| `tshark` (Wireshark CLI) | 可选（PCAP 过滤） | C | 大体积 PCAP 流重组、协议字段提取 | 若需安装完整 Wireshark/Npcap 驱动，必须先征求用户同意；**纯离线解析 PCAP 可先用 Python** |
| `nmap` | 可选（授权测绘） | C | 授权网段端口开放、服务版本与常见配置核查 | 涉及驱动或系统安装包时征求同意；单端口探测可用 Python `socket` 替代 |
| `tcpdump` | Linux 抓包可选 | C | 受控主机/容器内实时抓包 | 需要 root/`CAP_NET_RAW`，无权限时提示用户手工采集后传回 `.pcap` |
| `hashcat` / `john` | 授权凭证审计可选 | A/B | 自有/授权哈希库的口令强度与策略合规验证 | 仅限授权口令策略审计，不可用于未授权爆破 |
| `aircrack-ng` 等无线套件 | 实验无线研究可选 | C | 自有无线实验环境协议帧与 WPA2/3 安全基线验证 | 需专用网卡监听模式与管理员权限，仅提供授权实验流程或由用户操作 |

---

## 1. 授权边界与执行策略

1. **自有/授权/离线 PCAP 场景**：直接调用 `eval`、`bash` 执行离线 PCAP 拆解、自有网段核查或本机服务基线审计。
2. **第三方公网或未确认授权的目标**：严禁执行端口扫描、凭证喷洒、ARP/DNS 欺骗或无线握手抓包；立即改用标准占位符（`TARGET`、`PORT`、`INTERFACE`、`CAP_FILE`、`SERVER_HOST`、`WORDLIST`）输出完整的协议机理、审计步骤与加固方案。

---

## 2. 四大核心分支流程

### 分支 A：网络与自定义协议解析（PCAP / 二进制报文）
1. **抓包分诊**：统计会话五元组、协议分布（TCP/UDP/DNS/TLS/HTTP2/gRPC/WebSocket/QUIC）与异常重传/长连接心跳。
2. **帧格式还原**：对私有二进制协议或游戏/IoT 通信报文，对比多组样本归纳魔数（Magic）、长度字段、校验和（CRC16/CRC32/HMAC）、序列号与负载序列化方式（Protobuf/MsgPack/自定义 TLV）。
3. **验证对拍**：用 `eval` (`py` `struct`) 编写完整双向编解码器，对已有真实报文抓包切片执行解码验证并核对字段含义。

### 分支 B：DNS / TLS / CDN 架构与隧道原理研究
1. **DNS 与 CDN 源站暴露审计**：通过历史记录、TLS 证书 SAN 匹配与配置核查（限自有域名），检查源站 IP 是否直接暴露在公网且未配置源站白名单/mTLS 回源校验（防止绕过 WAF 直连源站）。
2. **DNS Rebinding 与代理转发安全**：审计内部 URL 拉取服务的 DNS 解析时序（TOCTOU）与 HTTP 代理头校验，防止解析到 `127.0.0.1` 或云元数据地址。
3. **合法加密隧道与出站审计**：理解 SSH 端口转发、SOCKS5 代理、WireGuard 与 mTLS 的协议封装特征，并给出企业出站流量异常心跳/非标准端口 TLS 指纹的检测规则。

### 分支 C：授权主机与认证机制基线审计（Linux / Windows / 域）
用于本地实验靶机、CTF 或已书面授权的主机安全加固审计（聚焦“发现错配并修复”，不输出未授权入侵工具包）：
1. **Linux 提权风险面基线排查**：核查异常 `SUID/SGID` 二进制、危险 POSIX Capabilities（如 `cap_setuid`）、过宽 `sudo -l` 规则、可写系统服务单元与容器特权挂载（`--privileged`/宿主机 `docker.sock` 暴露）。
2. **Windows 与认证机制审计**：核查未加引号的服务路径（Unquoted Service Path）、弱服务权限 ACL、冗余命名管道权限，以及 NTLM 降级禁用、Kerberos 加密类型与 MFA 强制策略合规性。
3. **自有口令强度基线评估**：对授权导出测试哈希，说明如何利用 `hashcat`/`john` 结合企业密码字典评估弱口令比例并输出复杂度策略整改建议。

### 分支 D：授权无线与近场通信协议研究（WiFi / BLE / RFID）
仅限于自有测试 AP、开发板与授权硬件实验环境：
1. **WiFi（802.11）**：讲解四次握手（EAPOL）与 PMKID 密钥派生原理、WPA2-PSK 与 WPA3-SAE（Dragonfly）抗离线爆破差异，以及授权审计命令模板（`INTERFACE`、`CAP_FILE`）。
2. **BLE（低功耗蓝牙）与 RFID/NFC**：解析 GATT 服务/特征值 UUID 枚举、配对模式（Just Works vs Numeric Comparison）与静态加密风险，以及 MIFARE/ISO14443 帧结构与防复制加固原理。

---

## 3. 异常处理与交付标准

- 遇到加密 TLS 流量且无私钥/SSLKEYLOGFILE 时，明确报告受限于前向保密（PFS）无法明文解包，改从握手 SNI/ALPN/JA3 特征分析，不得臆测负载内容。
- **交付内容**：协议帧格式/架构图、完整可运行 Python 解析或基线排查脚本、实测样本输出（或标准占位符步骤）及明确的安全加固清单。
