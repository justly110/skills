# Android 与移动应用安全分析工作流

本文件适用于 **自有应用、本地测试样本、CTF Mobile 赛题或已书面授权的移动应用审计**，覆盖 APK/DEX/Smali、Native `.so`/JNI、Frida 动态调试、SSL Pinning/Root 检测机理、重打包签名闭环、iOS IPA 基础逆向与微信小程序拆包审计。

---

## 0. 工具选择与前置检查

先读取 `skill://xiaomajiang/references/toolchain.md`，遵循「先原生 `read` / `eval` 初筛 → 先检测系统 `PATH`，缺失时再查 `tools/` → 按需安装校验」原则：

1. **OMP 原生能力直读**：`read` 可直接列出 ZIP 规范归档（`.apk`/`.ipa`/`.jar`/`.zip`）的成员清单，并读取其中**文本型**成员（如 `assets/*.json`、`res/raw/*.txt`）。**注意实测边界**：`AndroidManifest.xml` 在 APK 内是编译后的二进制 XML（AXML），`read` 会返回 `Cannot read binary archive entry`；此时改用 `apktool d`、`androguard`（`eval` 内 `%pip install androguard`）或 Python 解析 AXML 得到可读清单。同理，`classes.dex` 与 `lib/**/*.so` 属二进制，需用 `eval` 枚举结构或反编译工具处理，不可直接当文本读。
2. **外部工具链清单**：先按系统 `PATH` 复用；以下工具仅在缺失或版本不满足时才安装。

| 工具 | 必需/可选 | 分级 | 用途 | 缺失处理与授权要求 |
|---|---|---|---|---|
| Python (`eval` / CLI) | 必需（初筛） | A/B | APK/IPA 解包枚举、二进制资源解析、重打包辅助脚本 | 优先用 OMP `eval` (`py`) |
| Java / JRE (JDK 11+) | B 类前提 | B | JADX、Apktool、apksigner 运行环境 | 先查 `java -version`，缺失且必须反编译时说明后处理 |
| JADX (`jadx`) | 必需（Java/Kotlin 审计） | B | 将 DEX 还原为可读 Java 源码与资源 | 优先复用系统 `PATH` 中已有 `jadx`；缺失或版本不满足时，才装官方便携包至 `<project>/tools/`，无需询问 |
| Apktool (`apktool`) | 必需（清单/Smali/重打包） | B | 解码 `AndroidManifest.xml`、提取/回编 Smali | 优先复用系统 `PATH` 中已有 `apktool`；缺失或版本不满足时，才装至 `<project>/tools/`，无需询问 |
| `apksigner` / `zipalign` | 重打包验证必需 | A/B | APK 对齐与 V1/V2/V3 重签名 | 随 Android build-tools 提供或通过 JDK `jarsigner` 替代 |
| ADB (`platform-tools`) | 动态调试必需 | A | 设备连接、安装、端口转发、`logcat` | 仅静态分析时不必装；动态调试需时优先复用系统 `PATH`，缺失时装官方便携包至 `tools/` |
| Frida (`frida-tools`) | 动态 Hook 可选 | B | 运行时 Java/Native Hook 与调用栈观察 | Python 就绪后装至 `tools/.venv`；**设备端 `frida-server` 需匹配架构并经用户确认推入测试机** |
| Ghidra / MobSF | 可选（重型） | C | 复杂 Native `.so` 反编译 / 自动化平台扫描 | 体积大或需容器环境，安装前**必须先征求用户同意** |

---

## 1. 标准静动态分析流程（Android APK）

### 步骤一：包体初筛与指纹识别（低成本先行）
1. 计算 APK 的 SHA256，保留原包只读副本。
2. 用 `eval` (`py` `zipfile`) 或 `read` 枚举内部结构：
   - `classes*.dex` 数量（判断 MultiDex 或壳加密特征）。
   - `lib/<abi>/*.so` 列表（识别架构 `arm64-v8a` / `armeabi-v7a` 及常见加固厂商特征 `.so` 名称，如 `libjiagu`、`libDexHelper`、`libnesec`、`libshell` 等）。
   - `assets/` 与 `res/raw/` 下是否藏有加密 DEX、配置或混合框架资源（Flutter `libflutter.so`/`libapp.so`、React Native `index.android.bundle`、UniApp）。

### 步骤二：Manifest 与组件暴露面审计
使用 `apktool d`（或专用二进制 XML 解析脚本）解码 `AndroidManifest.xml` 后重点审计：
1. `android:debuggable="true"`、`android:allowBackup="true"`、`android:usesCleartextTraffic="true"` 及 `network_security_config.xml` 配置。
2. 所有 `exported="true"` 或声明了 `<intent-filter>`（含 DeepLink `scheme`）的 `Activity`、`Service`、`BroadcastReceiver`、`ContentProvider`（排查路径穿越与未鉴权调用）。
3. 入口 `Application` 类是否被加固壳替换。

### 步骤三：Java / Smali 与本地存储审计
1. 使用 `jadx` 反编译 DEX，按业务逻辑检索：认证鉴权、请求签名/加解密函数、WebView JSBridge（`addJavascriptInterface`）、本地敏感数据存储（`SharedPreferences`、SQLite、硬编码 Key/Secret）。
2. 若核心方法被混淆或 JADX 反编译失败，切入 Apktool 提取的 `.smali` 文件跟踪寄存器与方法签名。

### 步骤四：Native（`.so`）与 JNI 桥梁定位
1. 搜索 Java 层 `native` 方法声明与 `System.loadLibrary("...")`。
2. 对目标 `.so` 检查 `JNI_OnLoad` 与静态导出符号 `Java_<包名>_<类名>_<方法名>`；结合 `readelf`/`objdump` 或转交 `workflows/reverse-engineering.md`（若 `xd://ida` 可用则直接联动）还原加密/签名校验函数。

### 步骤五：Frida 动态验证（限授权测试设备/模拟器）
1. 确认 `adb devices` 在线且目标设备为受控测试环境，先以 `frida-ps -U` 核对目标包名与架构。
2. 编写**最小、只读观察为主的 Frida JS 脚本**（不构造恶意窃取数据模板）：
   - Java 层：使用 `Java.perform` + `.implementation` 打印目标方法的入参、返回值与 `android.util.Log.getStackTraceString` 调用栈，验证静态推测。
   - Native 层：使用 `Module.findExportByName` 或 `Module.findBaseAddress(so).add(offset)` 挂载 `Interceptor.attach`，打印 `onEnter` 寄存器/缓冲区 hex 与 `onLeave` 返回值。
3. **检测与保护机制研究（SSL Pinning / Root / 反调试）**：定位 `TrustManager`、`OkHttp CertificatePinner`、`network_security_config`、`TracerPid`、`su`/Magisk 路径检查点，分析其绕过风险并给出**服务端双向认证（mTLS）与原生层加固建议**。

### 步骤六：授权重打包与签名闭环（仅授权测试/CTF 场景）
若授权验证需要修改 Smali 资源重新打包：
1. `apktool b <decompiled_dir> -o unsigned.apk`
2. `zipalign -p -f 4 unsigned.apk aligned.apk`
3. 使用测试密钥 `apksigner sign --ks <test.keystore> --out signed.apk aligned.apk` 并用 `apksigner verify --verbose signed.apk` 验证签名通过后再安装测试，保留原始 APK 回滚副本。

---

## 2. 扩展场景：iOS IPA 与微信小程序

- **iOS IPA 基础审计**：`.ipa` 本质为 ZIP；可用 `read` / `eval` 解包提取 `Payload/*.app/Info.plist`（检查 ATS、URL Schemes、权限声明）、`embedded.mobileprovision` 及主 Mach-O 二进制；主二进制符号与控制流转交 `workflows/reverse-engineering.md`（配合 `otool`/`nm` 或 `xd://ida`）分析越狱检测（`Cydia`/`/bin/bash`/dyld 检查）与 SSL Pinning 实现。
- **微信小程序 / 混合应用审计**：针对授权本地提取的小程序包（`.wxapkg`）或 H5 包，拆解 `app.json` 页面路由、`app-service.js` 接口路径与签名算法，重点排查硬编码 API Key、未鉴权云函数与前端可篡改的权限校验，输出对应服务端整改建议。

---

## 3. 异常处理与交付标准

- **缺失环境降级**：若目标机缺少 Java/JADX，先用 `eval` (`py`) 完成 ZIP/DEX/SO 静态初筛并如实说明局限，不停止交付。
- **加固样本处理**：遇到全量加壳（Java 代码仅剩壳入口）且无真机/授权脱壳环境时，明确将 Java 业务层标为 **未完成/需要进一步验证**，不编造不存在的类与方法名。
- **交付清单**：组件暴露面表、关键类/方法/SO 偏移清单、最小可复现审计脚本（Frida/Python）、安全修复建议（证书绑定加固、敏感逻辑下沉、组件权限收紧）。
