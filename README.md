# Wield — A complete, native Windows file manager / 完整默认的 Windows 文件管理器

**Wield** 是一款 Windows 原生文件管理器：C++20/23 + Win32/Shell + 自研 Direct2D/DirectComposition 无窗口 UI，目标是**完整替代资源管理器的日常默认工具**——不是 demo，不是精简版。

A native Windows file manager built with C++20/23, Win32/Shell and a custom windowless Direct2D UI. Built to be a full daily replacement for Explorer — not a demo.

| 网格视图（缩略图/瀑布流） | 详情视图（自然排序） |
|---|---|
| ![Wield grid view](screenshots/grid-view.png) | ![Wield details view](screenshots/details-view.png) |

## 核心特性 / Highlights

- **多页签 + 自研停靠布局**：页签拆分、多窗格 DockTree 布局引擎，拖拽即分屏
- **四种视图**：详情 / 网格 / 列表 / 瀑布流，自然排序（数字感知）与灵活分组
- **彩色缩略图 + 瀑布流**：自适应宽高比，首帧即真实比例，无重排跳动
- **内置预览**：图片 / 文本 / 归档，独立预览宿主进程，崩溃不连坐
- **企业级文件操作链**：Command → Policy → Operation Plan → Task → Audit → Recovery，
  全部操作可审计、可撤销/重做、可从崩溃中恢复
- **实用工具集**：回收站管理、归档浏览/解压、重复文件查找、批量重命名、
  NTFS ADS 读写、文件分割/合并、驱动器格式化/弹出
- **快搜**：FastX 独立索引进程，大目录秒开
- **Agent API + CLI**：48 个可审计命令，AI 选中集可解释、可预览、可取消
- **自动更新**：SHA-256 + Authenticode 双校验，独立 Helper 静默安装
- **中文/英文** 双语言界面

## 下载安装 / Download

到 [Releases](https://github.com/zeddddf/Wield-releases/releases/latest) 下载
`Wield-<版本>-x64.msi`：

1. **先装运行库**：需要 Microsoft Visual C++ 2015-2022 x64 运行库
   （[vc_redist.x64.exe 官方下载](https://aka.ms/vs/17/release/vc_redist.x64.exe)）。
2. **看到"Windows 已保护你的电脑"**：点击 **更多信息** → **仍要运行**。
   这是 SmartScreen 对新发布者的信誉机制，持续发布后会自动消失。
3. **校验完整性**（可选）：Release 页面附有安装包的 SHA-256，可用
   `certutil -hashfile Wield-x.y.z-x64.msi SHA256` 比对。
4. **自动更新**：装好后无需手动下载——应用内置更新检查（设置 → 更新）。

## 系统要求 / Requirements

Windows 10 / 11 x64 · VC++ 2015-2022 x64 运行库 · 安装需管理员权限（Program Files）

## 相关仓库 / Related

- 源代码与 issue：[zeddddf/Wield](https://github.com/zeddddf/Wield)（私有）
- 更新清单与安装包：本仓库 `updates/<channel>.json` + Releases

---

*Keywords: windows file manager, file explorer alternative, dual pane, tabs, thumbnails, masonry view, C++20, Direct2D, 文件管理器, 资源管理器替代*
