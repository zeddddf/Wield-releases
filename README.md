# Wield — Windows 文件管理器

本仓库是 Wield 的**发布分发仓库**：安装包（GitHub Releases）与自动更新清单
（`updates/<channel>.json`）。源代码在私有主仓库，不在此处。

## 下载安装

到 [Releases](https://github.com/zeddddf/Wield-releases/releases/latest) 下载
`Wield-<版本>-x64.msi`，双击安装（需要管理员权限，安装到 Program Files）。

1. **先装运行库**：需要 Microsoft Visual C++ 2015-2022 x64 运行库
   （[vc_redist.x64.exe 官方下载](https://aka.ms/vs/17/release/vc_redist.x64.exe)）。
2. **看到"Windows 已保护你的电脑"**：点击 **更多信息** → **仍要运行**。
   这是 SmartScreen 对新发布者的信誉机制，持续签名发布后会自动消失。
3. **校验完整性**（可选）：Release 页面附有安装包的 SHA-256，可用
   `certutil -hashfile Wield-x.y.z-x64.msi SHA256` 比对。

## 自动更新

应用内置更新检查（设置 → 更新）：启动后按渠道（stable/beta/dev）拉取
`updates/<channel>.json`，比对新构建号后下载并校验 SHA-256 与 Authenticode
签名，由独立 Helper 进程静默安装。

## 相关仓库

- 源代码与 issue 跟踪：`zeddddf/Wield`（私有）
