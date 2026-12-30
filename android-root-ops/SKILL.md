---
name: android-root-ops
description: 当需要通过 ADB 和 Root 权限控制安卓手机、操作第三方 App 界面、修改系统配置、读写 /data 目录或进行 tcpdump/mitmdump 抓包分析时触发。
---

# Android Root 自动化与运维标准流程

## 1. 界面自动化（GUI 操作）
1. **探测状态**：操作界面第一步必须调用 `inspect_screen`，通过 `ui_elements` 获取可点击控件的中心点坐标 `pos` 及当前 `top_activity`。
2. **精准交互**：使用 `tap_and_verify(x, y)` 点击目标坐标，按 `jumped_new_page`（Activity 切换）、`popup_or_dialog`（焦点窗口变化）、`ui_changed`（控件树增删，`ui_diff` 给出 added/removed，`ui_stable` 表示是否等到稳定）逐级判断跳转或弹窗；单 Activity 应用（Compose/Fragment/WebView）页内切换以 `ui_changed` 为准，`ui_stable=false` 表示页面仍在加载/动画，需再调 `inspect_screen` 确认。
3. **输入与滑动**：输入英文/数字或滑动返回直接调用 `root_shell` 执行 `input text` / `input swipe` / `input keyevent 4`。
4. **视觉兜底**：仅在 `inspect_screen` 返回控件树为空（如自绘页面/WebView）或连续两次点击无状态变化时，才调用 `screenshot`。

## 2. 系统配置与文件运维
1. **修改前备份**：使用 `root_shell` 修改 `/data` 或系统配置前，必须先执行 `cp <源文件> <源文件>.bak`。
2. **状态校验**：修改网络或系统设置后，优先通过 `dumpsys`、`settings get` 或 `iptables -L -n` 校验实际生效状态，无需截图。

## 3. 网络抓包与流量分析
1. **限时长后台抓包**：使用 `root_shell` 执行 `timeout 10 tcpdump -i any -w /data/local/tmp/cap.pcap` 控制抓包时长，严禁死循环挂起。
2. **防上下文爆炸**：禁止直接 `cat` 原始 `.pcap` 文件；抓包完成后通过 `adb pull` 拉取到本地或使用过滤脚本提取摘要后再进行分析。
