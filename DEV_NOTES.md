# QuickRecorder 二开维护笔记（方案 A2）

## 1. 仓库与身份信息
- **GitHub 仓库**：`https://github.com/AlaricReed0/QuickRecorder`
- **本地工作目录**：`/Users/lhq/AI-Workspace/03_Workbench/QuickRecorder`
- **Bundle Identifier**：`com.AlaricReed0.QuickRecorder`
- **Sparkle 更新源 (`SUFeedURL`)**：`https://raw.githubusercontent.com/AlaricReed0/QuickRecorder/appcast/appcast.xml`
- **Sparkle 公钥 (`SUPublicEDKey`)**：`dyZlhc+xpCsc6CKg51xQmiz32Fty+WkIqvAxSRDHxOI=`
- **固定自签名证书 CN**：`QuickRecorder Self-Signed`（10 年有效期，私钥 `.p12` 已安全保存在会话 scratch 目录并注入 GitHub Secrets）

## 2. GitHub Secrets 清单
- `BUILD_CERTIFICATE_BASE64`：自签名 `.p12` 证书 Base64
- `P12_PASSWORD`：`.p12` 导出密码
- `CERT_CN`：`QuickRecorder Self-Signed`
- `SPARKLE_PRIVATE_KEY`：Sparkle EdDSA 私钥

## 3. 日常“边用边改”发版流程
1. 在 VS Code 中修改代码并提交到 `main`：
   ```bash
   git add .
   git commit -m "feat: 你的修改说明"
   git push origin main
   ```
2. 打新 Tag 触发自动编译与发布（例如 `v1.7.1`）：
   ```bash
   git tag v1.7.1
   git push origin v1.7.1
   ```
   *(若本地 `git push` 遇网络波动，也可在 GitHub 网页端 Actions -> Build & Release DMG -> Run workflow 手动输入版本号触发。)*

## 4. 首次安装与更新说明
- **首次安装**：从 GitHub Releases 下载 `.dmg` 并拖入 `/Applications`。若系统拦截未公证应用，可在 **系统设置 → 隐私与安全性** 点击 **仍要打开**，或在终端执行：
  ```bash
  xattr -cr /Applications/QuickRecorder.app
  ```
- **免二次授权**：后续版本均由同一张 `QuickRecorder Self-Signed` 证书签名且 Bundle ID 保持 `com.AlaricReed0.QuickRecorder` 不变，Sparkle 自动更新后无需重新勾选屏幕录制权限。

## 5. 实战经验教训（踩坑记录）
1. **GitHub Actions macOS 节点选型**：`macos-14` 已退役；`macos-15` / `macos-15-intel` / `macos-latest`（`macos-26` arm64）在高峰期易排队 15 分钟超时；实测 **`macos-26-intel`** 配合 `ARCHS="arm64 x86_64" ONLY_ACTIVE_ARCH=NO` 通用二进制编译最稳、出包快。
2. **原生 `hdiutil` 替代 `brew install create-dmg`**：免去 1–2 分钟 Homebrew 安装耗时，并规避 Intel 平台 Homebrew 弃用告警。
3. **Sparkle `generate_appcast` 传参**：EdDSA 私钥应通过标准输入传入（`echo "$SPARKLE_PRIVATE_KEY" | generate_appcast --ed-key-file -`）；首次 `appcast` 分支不存在时，避免生成 0 字节 `appcast.xml` 导致 `NSXMLParserErrorDomain Code=4`。
4. **macOS 多屏窗口定位**：`NSWindow(0,0)` + `center()` 会落回主屏，必须用 `SCContext.getScreenWithMouse()` 定位当前屏；跨屏坐标计算务必加上 `screen.frame.minX`。
5. **网络波动时用 `gh api` 替代 `git push`**：`github.com:443` 超时时，通过 `gh api` 推送文件更稳定。
6. **私钥本地备份**：GitHub Secrets 只写不可读回，`.p12` 与 EdDSA 私钥已备份至本机 `~/.secrets/quickrecorder/`。

