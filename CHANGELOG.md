# CHANGELOG — 版本历史与变更记录

## v1.7.2 (Build 209) — 2026-12-28
- **Feat**: 默认开启“在菜单栏中显示 QuickRecorder”（`showMenubar = true`），适配多屏顶部菜单栏快速呼出。
- **Chore**: 移除 `main` 分支根目录遗留的上游旧 `appcast.xml`（更新源已完全独立至 `appcast` 分支）。
- **Docs**: 补充并同步 `PRD.md`、`STATUS.md`、`CHANGELOG.md`、`README.md` 与 `DEV_NOTES.md`。

## v1.7.1 (Build 208) — 2026-12-28
- **Fix**: 修复主面板始终弹回主屏的 Bug，改为居中显示在鼠标当前所在屏幕（`SCContext.getScreenWithMouse()`）。
- **Fix**: 修复 `StatusBar.swift` 录制悬浮控制器在拓展屏上漏加 `screen.frame.minX` 导致横坐标跑偏的问题。
- **Fix**: 调整子窗口（`createNewWindow`）优先跟随触发主面板所在屏幕，偏好设置窗口打开时自动移至当前屏幕居中。
- **Feat**: 在 `Info.plist` 中默认启用 `SUEnableAutomaticChecks`（自动检查程序更新）。
- **CI**: 将 `brew install create-dmg` 替换为 macOS 原生 `hdiutil create`，大幅提升云端打包速度并消除 Homebrew Intel 弃用告警。

## v1.7.0 (Build 207) — 2026-12-28
- **Init**: 基于 `lihaoyun6/QuickRecorder` v1.6.9 建立个人分支版本，修改 Bundle ID 为 `com.AlaricReed0.QuickRecorder`。
- **CI/CD**: 搭建方案 A2 GitHub Actions 云端流水线（`macos-26-intel` 通用二进制编译 + 固定自签名证书 + `.dmg` 打包 + Sparkle 独立 `appcast` 分支自动更新）。
