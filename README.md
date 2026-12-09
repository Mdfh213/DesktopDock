# DesktopDock · 桌面侧边栏

[![Version](https://img.shields.io/badge/version-1.8.0-blue.svg)](#)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0078D4.svg)](#)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Size](https://img.shields.io/badge/size-69%20KB-lightgrey.svg)](#)
[![Dependencies](https://img.shields.io/badge/dependencies-none-success.svg)](#)
[![Build](https://img.shields.io/badge/build-csc.exe%20only-orange.svg)](#重新编译)
[![Generated with](https://img.shields.io/badge/generated%20with-DeepSeek%20Harness-6D5EF8.svg)](#)

轻量、简约的桌面侧边栏启动器。把图标收进屏幕左右两侧的抽屉里，鼠标贴边滑出，双击图标就启动。

> **为游戏党与性能党而生。** 桌面干净，游戏不打扰。

**单文件 · 零依赖 · 约 69 KB · 免安装 · 只用系统自带的 `csc.exe` 就能编译**

> 本项目由 **DeepSeek Harness（DSH）** 辅助生成并持续迭代：代码、文档与版本发布均由 DSH 会话完成，使用者负责提出需求与验收。

> **更新日志：[CHANGELOG.md](CHANGELOG.md)**

> **面向使用者的完整说明：[使用说明.md](使用说明.md)**（安装、图标操作、滚动、托盘菜单、常见问题）
> 本文档偏开发者视角：功能、架构、配置字段、已知限制。

---

## 预览

<p align="center">
  <img src="docs/images/panel.png" width="220" alt="侧边栏面板" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/images/tray-menu.png" width="200" alt="托盘右键菜单" />
</p>

> 左：侧边栏面板　·　右：托盘右键菜单

## 功能

| 功能 | 说明 |
|---|---|
| **边缘唤出** | 鼠标顶到屏幕**最左/最右那一列物理像素**即可唤出侧边栏（右上角 44px 为死区，避免点关闭按钮时误触），移开自动收起 |
| **全屏自动挂起** | 检测到全屏应用（游戏/视频）时自动隐藏自身，全屏结束后自动恢复 |
| **截图时保持显示** | 截图工具在前台时不会被当成全屏应用，侧边栏反而保持展开，方便一起截进去 |
| **手机式分组** | 拖到另一个图标上**长按 0.8 秒**松手，即合并成"文件夹格子"，双击进入 |
| **插入式排序** | 拖到另一个图标上松手（不长按）＝**插入**到该位置，后面的图标顺移；拖动时右侧显示虚线插入位 |
| **双击打开** | 单击只选中，**双击**图标才启动程序（避免误触），分组同样双击进入 |
| **图标与分组可混排** | 顶层是一个统一顺序表：把**分组**拖到任意图标上即可互换位置，图标↔图标、图标↔分组、分组↔分组都支持 |
| **拖拽时自动滚动** | 拖动图标时鼠标贴住上/下边缘，面板会自动滚动，方便拖到看不见的位置 |
| **滚动** | 三种方式：滚轮 / 鼠标贴住面板上边缘或下边缘自动滚 / 点右上 ▲、右下 ▼ 翻页 |
| **添加文件/文件夹/系统位置** | 「+ 添加」支持多选快捷方式、文件夹，以及此电脑 / 控制面板 / 回收站 / 用户文件夹 / 网络 |
| **托盘常驻** | 图标大小、启用的边缘、重扫桌面、开机自启、查看日志、退出 |
| **内存自动回收** | 全屏/游戏挂起时、以及面板闲置 90 秒后，释放图标缓存并把工作集还给系统 |
| **悬停微动效** | 鼠标移过图标时轻微放大 6% 并淡入底色，110ms 缓动 |
| **单侧启用** | 可只启用左侧或右侧的热区（托盘右键 → 启用的边缘） |
| **高 DPI 适配** | 按系统缩放自动放大，分辨率/缩放变化后自动重排 |

## 下载与使用

### 方式一：直接下载可执行文件（推荐）

**[⬇ 下载 DesktopDock.exe](release/DesktopDock.exe)** · 约 69 KB · Windows 10 / 11 自带运行时，无需安装任何东西

也可以下载打包好的 **[DesktopDock-v1.8.0.zip](release/DesktopDock-v1.8.0.zip)**（exe + 使用说明 + 使用必读，解压即用）

在 Gitee / GitHub 页面点开 `release` 文件夹 → 点 `DesktopDock.exe` → 右上角「下载」即可（GitHub 是下载原始文件按钮）。

1. 放到一个单独的文件夹里（`config.json` 和 `dock.log` 会生成在旁边）
2. 双击运行，托盘出现图标即是启动成功
3. 鼠标顶到屏幕最左侧或最右侧边缘 → 面板滑出；双击图标启动程序

### 方式二：下载源码自己编译

1. 页面右上「克隆/下载」→「下载 ZIP」（或 `git clone <仓库地址>`）
2. 解压后双击 `build.bat` —— 只用系统自带的 `csc.exe`，**不需要安装 .NET SDK**
3. 产物在 `dist\DesktopDock.exe`，双击即可

> 两种方式都只需要 Windows 自带的 .NET Framework 4.x（Win10/11 默认就有）。

## 使用

1. 双击 `DesktopDock.exe`
2. 首次运行会自动扫描桌面（用户桌面 + 公共桌面）里所有 `.lnk` / `.url` / `.exe`，生成 `config.json`
3. 鼠标顶到屏幕左边缘 → 侧边栏滑出 → 双击图标即可启动程序
4. **排序 / 合并图标**：按住图标拖到目标位置**直接松手 = 插入**（其余图标顺移，拖动时显示虚线插入位）；按住**停留约 0.8 秒**（target 出现蓝色高亮边框）再松手 = 合并为新分组；拖到已有分组格子上同样要停留 0.8 秒才加入，直接松手只是按顺序插入到它旁边
5. **右键格子**：打开 / 打开所在位置 / 重命名 / 移出分组 / 删除；分组格子还有重命名、解散

## 配置（`config.json`，与 exe 同目录）

```jsonc
{
  "PanelWidth": 328,          // 面板宽度（默认 328，随图标大小自动变化）
  "CellSize": 84,             // 格子大小（默认 84，图标大小 = 格子的 56%）
  "Gap": 12,                  // 格子间距
  "Edge": "both",             // 启用哪一侧热区：both / left / right

  // 顶层顺序：图标与分组混排，可拖动调整
  // "i:<Id>" = 普通图标，"g:<分组名>" = 分组格子
  "Order": ["i:k000", "g:开发工具", "i:k001"],

  "Items": [
    { "Id": "k000", "Name": "微信", "Path": "C:\\Users\\Public\\Desktop\\微信.lnk", "Group": "" },
    { "Id": "k001", "Name": "Edge", "Path": "C:\\...\\Microsoft Edge.lnk", "Group": "开发工具" },
    { "Id": "k002", "Name": "此电脑", "Path": "shell:MyComputerFolder", "Group": "" }
  ]
}
```

- `Group` 为空表示顶层；相同 `Group` 的名字会自动合并成一个分组格子
- `Id` 是拖拽排序用的稳定标识，**不要手改或删除**
- `Path` 支持三种：文件/快捷方式、文件夹、`shell:` 命名空间（此电脑、控制面板等）
- 旧字段 `HideDesktopIcons` 已废弃（隐藏桌面图标功能已移除），留着也不会生效

改完配置后在托盘菜单点「重新加载配置」即可，无需重启。

## 开机自启

托盘菜单 → 勾选「开机自启」（写入 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`，不需要管理员权限）。

## 重新编译

双击 `build.bat` 即可（只用 Windows 自带的 `csc.exe`，无需安装 .NET SDK）。

## 架构

```
src/
  Program.cs      入口、DPI 适配、单实例、--selftest 自检
  Native.cs       Win32 调用、桌面图标控制、全屏检测
  Config.cs       配置模型、JSON 读写、桌面扫描
  Ui.cs           缩放/配色/圆角/图标缓存
  EdgeZone.cs     边缘触发热区窗口
  DockPanel.cs    滑出面板 + 格子画布（绘制/命中/拖拽合并/右键菜单）
  DockManager.cs  托盘、定时器、全屏挂起、多屏编排
```

## 已知限制 / 注意

- **不要移动或重命名程序文件夹**：开机自启记录的是 exe 的绝对路径，挪动后会静默失效（从新位置启动一次、重新勾选即可）。
- 全屏检测采用「前台窗口矩形覆盖整个显示器」的判定，最大化窗口（露出任务栏）不算全屏；截图工具的选框层会被识别并让路。
- 顶层顺序存在 `config.json` 的 `Order` 字段里，图标用 `Id` 引用；手改配置时不要删 `Id`，否则该项会被当成新项目追加到末尾。
- 关机/强杀进程不会执行退出清理，但程序不写注册表（除开机自启）、不在系统目录留文件，直接删文件夹即可卸载。

## 日志

出错信息写入 `dock.log`（与 exe 同目录，超过 512 KB 自动轮转为 `dock.log.1`）。
