# STATUS — 当前状态与进度记录

- **更新时间**：2026-12-28
- **当前最新发布版本**：`v1.7.2`（Build `209`）
- **仓库状态**：Public Fork（`https://github.com/AlaricReed0/QuickRecorder`），默认分支 `main`，更新源独立分支 `appcast`

## 1. 已完成里程碑
- [x] Fork 上游 `lihaoyun6/QuickRecorder` 并建立本地工作区 `/Users/lhq/AI-Workspace/03_Workbench/QuickRecorder`
- [x] 生成 10 年期固定自签名证书（`QuickRecorder Self-Signed`）与 Sparkle EdDSA 密钥对并注入 GitHub Secrets
- [x] 完成 `v1.7.0` 首个 GitHub Actions `.dmg` 云端编译与 `appcast` 分支初始化
- [x] 完成 `v1.7.1`：修复多屏窗口错位（主面板、悬浮控制器 `minX`、子窗口、偏好设置），默认开启自动检查更新，CI 改用原生 `hdiutil` 打包
- [x] 完成 `v1.7.2`：默认开启菜单栏图标，清理 `main` 分支根目录遗留的旧 `appcast.xml`
- [x] 补齐并同步维护 `README.md`、`PRD.md`、`STATUS.md`、`CHANGELOG.md`、`DEV_NOTES.md`

## 2. 待实机验收 / 后续规划
- [ ] **真机闭环验收**：在已安装 `v1.7.0` 的本机上点击“检查程序更新...”升级到 `v1.7.2`，确认免二次授权与多屏跟随效果
- [ ] **后续可选优化**：评估是否内置一套不冲突的默认全局快捷键；工具完全稳定成熟后按计划迁移归档至 `04_Tools/`
