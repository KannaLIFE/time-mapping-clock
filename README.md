# 时间映射时钟 · Time Mapping Clock

🇬🇧 [English](#english) · 🇨🇳 [中文](#中文)

---

## English

A minimal Android clock that maps *now* to your custom schedule time and keeps ticking with real time.

### Features

- Two clocks: **Real time** and **Schedule time** (real time + offset, wrapping every 24 h), refreshed every 200 ms
- **Set Mapping**: treat the current real time as any schedule time you want (e.g. it is 15:30 now and you want it to read 07:00)
- **Reset**: clear the mapping so the schedule time matches real time again
- **Chinese / English** one-tap toggle (button in the top-right corner); your choice is remembered
- Dark glassmorphism UI with gradient digits
- Settings are auto-saved and restored after a restart

### Install

1. Download `TimeMappingClock-v1.1.apk`
2. Open it on your phone to install (allow "Install unknown apps" if prompted)

> The APK is signed with a debug key. For personal installation only.

### Privacy

- **No permissions requested** (no network, no storage, no location)
- **No network access, no data collection** — every setting is stored on the device only

### Changelog

| Version | Notes |
|---|---|
| v1.1 | Added Chinese / English language toggle |
| v1.0 | First release |

### Notes

- This repository hosts the APK only; the source is maintained locally by the author.
- Requires Android 7.0 (API 24) or later.

---

## 中文

一个极简的 Android 时钟：把「现在」映射成你自己的作息时间，并跟随真实时间持续走动。

### 功能

- **真实时间** + **作息时间** 双显示，每 200ms 刷新
- **设置映射**：把当前真实时间对应到你想要的作息时刻（例如现在 15:30，你希望显示 07:00）
- **重置**：清除映射，作息时间与真实时间一致
- **中文 / English 一键切换**（右上角按钮），选择会被记住
- 深色玻璃拟态 + 渐变数字界面
- 设置自动保存，重启 App 后保持

### 安装

1. 下载 `TimeMappingClock-v1.1.apk`
2. 在手机上打开安装（如提示，请允许「安装未知来源应用」）

> APK 使用调试密钥签名，仅供个人安装使用。

### 隐私

- **不申请任何权限**（无网络、无存储、无定位）
- **不联网、不收集任何数据**，所有状态仅保存在本机

### 版本

| 版本 | 说明 |
|---|---|
| v1.1 | 新增中文 / English 语言切换 |
| v1.0 | 首个版本 |

### 说明

- 本仓库仅发布 APK，源码由作者在本地维护
- 需要 Android 7.0（API 24）及以上
