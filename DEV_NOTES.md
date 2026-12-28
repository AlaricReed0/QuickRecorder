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
