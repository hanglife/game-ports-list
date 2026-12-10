# Apple Native Game Ports

个人技术文档站：Switch 原生移植、nxnative 实操、iOS 安装与统一游戏库、AI 幻觉防控。

## 文档入口

部署后网站：https://hanglife.github.io/game-ports-list/

- [01 · Switch 原生移植技术全景](01-switch-native-ports.html)
- [02 · nxnative 落地使用指南](02-nxnative-usage-guide.html)
- [03 · iOS 安装与统一游戏库](03-ios-game-library-installation.html)
- [04 · AI 幻觉原因与防错实现](04-hallucination-control.html)

## 配套规则

- [AI-VERIFICATION-PROTOCOL.md](AI-VERIFICATION-PROTOCOL.md)：身份、资源、权限、引用、写入与验证规范。
- [CODEX-GUARDRAILS.md](CODEX-GUARDRAILS.md)：可复用的 Codex / AI 防幻觉指令。

## 上游资源

- https://github.com/seedds/nxnative
- https://heyflorin.github.io/nx-game-list/
- https://github.com/LNPANDY/NX2Apple
- https://s2arm.com/

只使用自己合法取得的游戏文件和密钥；本文档不分发商业游戏 ROM 或密钥。项目状态和系统要求以对应上游仓库最新 README、release 和具体游戏记录为准。


## GitHub Pages 部署状态

仓库 Pages Source 已设置为 GitHub Actions。后续 push 到 main 自动部署。

## 首次启用 GitHub Pages（只需一次）

GitHub App 当前连接没有 Pages 管理权限，不能替仓库打开 Pages。请在仓库 Settings → Pages → Build and deployment → Source 选择 **GitHub Actions**。完成一次后，后续 push 到 main 会自动构建并部署。
