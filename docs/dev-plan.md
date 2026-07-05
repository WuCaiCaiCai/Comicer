# Comicer 开发计划

> 全程 opencode + DeepSeek 开发 · Windows 11 · WinUI 3 · .NET 9
> 设计决策依据 `design-system/MASTER.md`

---

## 目录

1. [项目概览](#1-项目概览)
2. [环境搭建清单](#2-环境搭建清单)
3. [GitHub 开源配置](#3-github-开源配置)
4. [opencode + DeepSeek 开发工作流](#4-opencode--deepseek-开发工作流)
5. [Phase 0: 环境 + 项目骨架](#5-phase-0-环境--项目骨架)
6. [Phase 1: MVP 核心可读](#6-phase-1-mvp-核心可读)
7. [Phase 2: 双页 + 性能](#7-phase-2-双页--性能)
8. [Phase 3: 书架与管理](#8-phase-3-书架与管理)
9. [Phase 4: 打磨与开源](#9-phase-4-打磨与开源)
10. [WinUI 3 避坑指南](#10-winui-3-避坑指南)
11. [开源注意事项](#11-开源注意事项)
12. [AGENTS.md](#12-agentsmd)

---

## 1. 项目概览

Comicer 是一个 Windows 桌面漫画阅读器，基于 WinUI 3 + .NET 9 构建。

### 设计决策速查

| 维度 | 决策 |
|------|------|
| 风格 | 影院暗黑 (Cinema Dark) |
| 强调色 | 暖铜 `#F97316` |
| 字体 | UI 层 Segoe UI Variable 原生，标题字体用户可替换 |
| 图标 | 混合：导航 Segoe Fluent Icons，阅读器 SVG |
| 书架密度 | 三种（宽松/标准/紧凑），默认宽松 |
| 阅读背景 | 纸黑 `#0A0A0C`，全局夜间模式 |
| 控制栏 | 极简浮条 40px，3 秒淡出 |
| 双页中缝 | 书脊体积感（渐变阴影 + 高光） |
| 翻页动画 | 默认 3D Curl，可选无动画 |
| 系列详情 | 左侧列表 + 右侧封面预览 |
| 阅读方向 | 默认横向 (RTL 日漫) |
| 进度条 | 极简进度线 + 拖拽缩略图 |
| 动效级别 | 标准（缩放、fade、微放大悬停） |
| 设置页 | 沉浸卡片式 |
| 空状态 | 氛围插画引导 |

### 解决方案结构

```
Comicer.sln
├── src/
│   ├── Comicer.Core/                 # .NET 9 类库
│   │   ├── Models/                    # ComicBook, ComicPage, Series, BookShelf
│   │   ├── Services/                  # ILibraryScanner, IProgressTracker, IFavoritesManager
│   │   ├── ArchiveReaders/            # IArchiveReader, ZipReader, EpubReader
│   │   ├── ImagePipeline/             # ImageDecoder, ThumbnailCache, MemoryCache
│   │   └── Storage/                   # LibraryDbContext, Repositories
│   │
│   ├── Comicer.App/                   # WinUI 3 桌面应用 (packaged)
│   │   ├── Views/                     # LibraryPage, SeriesDetailPage, ReaderPage, SettingsPage
│   │   ├── ViewModels/                # 对应 ViewModel (CommunityToolkit.Mvvm)
│   │   ├── Controls/                  # BookCoverCard, PageScrubber, ComicReaderCanvas
│   │   ├── Converters/                # BoolToVisibility, ProgressToWidth
│   │   └── Services/                  # WindowManager, KeyboardAcceleratorService, ThemeService
│   │
│   └── Comicer.Rendering/             # Win2D 渲染引擎
│       ├── PageRenderer/              # VirtualizedPageRenderer
│       ├── DoublePageLayout/          # SpreadDetector, SpineRenderer
│       ├── ZoomPanController/         # ZoomPanManipulationHandler
│       └── TileCache/                 # TileCacheManager
│
├── tests/
│   ├── Comicer.Core.Tests/
│   └── Comicer.Rendering.Tests/
│
├── assets/                            # 图标, 资源
├── design-system/
│   └── MASTER.md                      # 设计规范 (已完成)
├── docs/
│   ├── design-spec.md                 # 开发设计文档 (已完成)
│   └── dev-plan.md                    # 本文件
├── .github/
│   └── workflows/
│       └── build.yml                  # CI
├── .gitignore
├── README.md                          # 已完成
├── LICENSE
└── AGENTS.md
```

### 依赖清单

| 包 | 版本 | 用途 |
|----|------|------|
| `Microsoft.WindowsAppSDK` | 1.6+ | WinUI 3 运行时 |
| `Microsoft.Graphics.Win2D` | 1.3+ | Direct2D GPU 渲染 |
| `CommunityToolkit.Mvvm` | 8.4+ | MVVM 源生成器 |
| `CommunityToolkit.WinUI` | 8.2+ | 附加控件 |
| `Microsoft.Extensions.DependencyInjection` | 9.0 | DI 容器 |
| `Microsoft.Data.Sqlite` | 9.0 | SQLite |
| `SharpCompress` | 0.38+ | 压缩包解析 |
| `SkiaSharp` | 3.0+ | 图片解码 |
| `xunit` | 2.9+ | 单元测试 |
| `Moq` | 4.20+ | Mock 框架 |

---

## 2. 环境搭建清单

### 2.1 安装 .NET 9 SDK

```powershell
winget install Microsoft.DotNet.SDK.9
```

验证：

```powershell
dotnet --version        # 应显示 9.0.2xx
dotnet --list-sdks      # 应列出 9.0.x
```

### 2.2 安装 Visual Studio 2022

```powershell
winget install Microsoft.VisualStudio.2022.Community
```

安装时确保勾选：
- **.NET 桌面开发** (.NET desktop development)
- 单个组件: **Windows 10 SDK (10.0.20348.0)** 或更新

### 2.3 验证模板可用

```powershell
dotnet new list | findstr winui
# 应输出 winui 相关模板
```

### 2.4 环境 check 脚本

开发前运行以下命令确认就绪：

```powershell
Write-Host "=== SDK ===" -ForegroundColor Cyan
dotnet --version
Write-Host "=== Windows SDK ===" -ForegroundColor Cyan
Get-Item "C:\Program Files (x86)\Windows Kits\10\bin\*\x64\signtool.exe" | Select-Object -ExpandProperty FullName
Write-Host "=== Git ===" -ForegroundColor Cyan
git --version
Write-Host "=== VS ===" -ForegroundColor Cyan
& "C:\Program Files (x86)\Microsoft Visual Studio\Installer\vswhere.exe" -latest -format json | ConvertFrom-Json | Select-Object displayName, catalog_productLineVersion
```

---

## 3. GitHub 开源配置

### 3.1 首次推送

```powershell
cd E:\Programs\Comicer
git init
git add .
git commit -m "chore: initial project setup with design specs"
git remote add origin https://github.com/<用户名>/Comicer.git
git push -u origin main
```

### 3.2 .gitignore

创建 `E:\Programs\Comicer\.gitignore`：

```gitignore
# IDE
.vs/
*.user
*.suo
*.sln.docstates
[Dd]ebug/
[Rr]elease/
x64/
x86/
[Ww][Ii][Nn]32/
[Aa]rm64/
[Bb]in/
[Oo]bj/
[Bb]uild/
*.nupkg
*.appx
*.msix
*.appxbundle
*.msixbundle

# Local data
AppData/

# Windows App SDK
*.appinstaller
*.cer

# opencode local config
.opencode/

# OS
Thumbs.db
Desktop.ini

# dotnet
*.userprefs
*.DotSettings.user
```

### 3.3 LICENSE

MIT 协议，文件名 `LICENSE`：

```
MIT License

Copyright (c) 2026 <作者名>

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
```

### 3.4 GitHub CI

`.github/workflows/build.yml`：

```yaml
name: Build

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '9.0.x'
      - run: dotnet restore
      - run: dotnet build --configuration Release --no-restore
      - run: dotnet test --configuration Release --no-restore
```

---

## 4. opencode + DeepSeek 开发工作流

### 4.1 会话模板

每次和 opencode 对话的推荐格式：

```
任务: [具体功能名称]
参考: design-system/MASTER.md 第 X 节
邻接文件: src/.../Foo.cs (已实现)
约束: .NET 9, WinUI 3, CommunityToolkit.Mvvm
产出: 列出需要创建/修改的文件
```

### 4.2 开发节奏

```
每轮循环:
  1. 你告诉 opencode 具体任务 (一次一个)
  2. opencode 读取相关设计规范 + 邻接文件
  3. opencode 生成代码文件
  4. 你检查 diff 并确认
  5. dotnet build 验证
  6. 通过 → 继续下一个任务
  7. 失败 → 告知 opencode 错误信息，修复
```

### 4.3 何时加载 UI-UX-Pro-Max 技能

遇到以下场景时，先加载技能做设计决策，再写代码：

```
你: 设置页的"字体选择器"UI 怎么做？

opencode:
  1. 加载 skill ui-ux-pro-max
  2. 搜索 typography domain: "font picker settings"
  3. 返回最佳实践
  4. 和你确认实现方向
  5. 生成 SettingsPage 代码
```

### 4.4 关键原则

| 原则 | 说明 |
|------|------|
| 一次一个任务 | 不要同时让 opencode 写多个不相关文件 |
| 先接口后实现 | 先 `IArchiveReader` 接口，再 `ZipArchiveReader` |
| 每步编译 | 每生成一个模块就 `dotnet build` |
| Review diff | 每次 commit 前检查生成代码 |
| 保持 AGENTS.md 更新 | 遇到新命令或重复问题就记录 |

---

## 5. Phase 0: 环境 + 项目骨架

> **目标**: 编译通过的空 WinUI 3 窗口，深色主题生效
> **预估**: 1 天

### 5.1 任务列表

```
P0.1 ── 创建 Comicer.sln 和三个项目
         opencode: dotnet new sln → classlib → winui → rendering → sln add
         产出: Comicer.sln
              src/Comicer.Core/Comicer.Core.csproj
              src/Comicer.App/Comicer.App.csproj
              src/Comicer.Rendering/Comicer.Rendering.csproj

P0.2 ── 配置项目引用关系
         Comicer.App → Comicer.Core + Comicer.Rendering
         Comicer.Rendering → Comicer.Core
         dotnet add reference

P0.3 ── 引入 NuGet 包
         Comicer.Core: SharpCompress, Microsoft.Data.Sqlite, SkiaSharp
         Comicer.App: CommunityToolkit.Mvvm, CommunityToolkit.WinUI, Win2D
         Comicer.Rendering: Win2D

P0.4 ── 创建资源字典结构
         Styles/Colors.xaml         (MASTER §1 色板)
         Styles/Typography.xaml     (MASTER §2 字体样式)
         Styles/Spacing.xaml        (MASTER §4 间距)
         Styles/Merged.xaml         (聚合)
         App.xaml 引用 Merged.xaml

P0.5 ── 配置深色主题 + Mica 背景
         App.xaml: RequestedTheme=Dark
         MainWindow: MicaBackdrop + 深色 BgDeep (#020203)

P0.6 ── 创建空页面占位
         Views/LibraryPage.xaml
         Views/SeriesDetailPage.xaml
         Views/ReaderPage.xaml
         Views/SettingsPage.xaml
         NavigationView 导航 + 页面路由

P0.7 ── 验证编译
         dotnet build --configuration Release
```

### 5.2 编译检查点

```
每次以下操作后运行 dotnet build：
  □ P0.1 sln + 项目创建
  □ P0.3 NuGet 恢复
  □ P0.4 资源字典
  □ P0.6 NavigationView
  □ P0.7 最终验证
```

---

## 6. Phase 1: MVP 核心可读

> **目标**: 能打开 .cbz 文件、显示书架封面、翻页阅读
> **预估**: 2 周

### 6.1 任务列表

```
P1.1 ── Core 数据模型
  文件: src/Comicer.Core/Models/ComicBook.cs
        src/Comicer.Core/Models/ComicPage.cs
        src/Comicer.Core/Models/ComicSeries.cs
  字段: ComicBook { Id, Title, CoverPath, FilePath, PageCount, SeriesId }
        ComicPage { Index, Width, Height, IsSpread }
        ComicSeries { Id, Title, CoverPath, BookCount }

P1.2 ── 压缩包接口 + ZIP 实现
  文件: src/Comicer.Core/ArchiveReaders/IArchiveReader.cs
        src/Comicer.Core/ArchiveReaders/ZipArchiveReader.cs
  方法: PageCount, GetPageStream(index), GetPageBytes(index)

P1.3 ── 图片解码管道
  文件: src/Comicer.Core/ImagePipeline/IImagePipeline.cs
        src/Comicer.Core/ImagePipeline/ImagePipeline.cs
  功能: 异步解码 Stream → CanvasBitmap
        三级缓存 (内存 LRU → 磁盘缩略图 → 原始文件)

P1.4 ── 单页渲染画布
  文件: src/Comicer.Rendering/PageRenderer/PageRenderer.cs
        src/Comicer.Rendering/ZoomPanController/ZoomPanManipulationHandler.cs
        src/Comicer.App/Controls/ComicReaderCanvas.cs
  功能: 继承 CanvasAnimatedControl
        单页居中渲染 + 缩放平移 (Win2D Transform)

P1.5 ── 阅读器页面 (核心)
  文件: src/Comicer.App/ViewModels/ReaderViewModel.cs
        src/Comicer.App/Views/ReaderPage.xaml
  功能: 打开 .cbz → 解码第一页 → 点击翻页
        左右点击热区 (上一页/下一页)
        页码显示 (42/187)

P1.6 ── 书架页面 (基础)
  文件: src/Comicer.App/ViewModels/LibraryViewModel.cs
        src/Comicer.App/Views/LibraryPage.xaml
        src/Comicer.App/Controls/BookCoverCard.cs
  功能: 手动选择目录 → 扫描 .cbz 文件 → 封面网格
        卡片: 封面缩略图 + 标题 + 进度条 + 未读角标
        右键菜单: 添加收藏, 标记已读

P1.7 ── 目录扫描服务
  文件: src/Comicer.Core/Services/ILibraryScanner.cs
        src/Comicer.Core/Services/LibraryScanner.cs
  功能: 递归扫描目录，匹配 .cbz/.zip
        提取封面 (第一页缩略图)

P1.8 ── 阅读进度 (基础)
  文件: src/Comicer.Core/Services/ProgressTracker.cs
  功能: 记录当前页 → 重启恢复阅读位置

P1.9 ── Phase 1 自测清单
  □ 编译通过，无警告
  □ 点击书架卡片打开 .cbz
  □ 翻页正常 (左/右 1/3 点击)
  □ 缩放/平移 (Ctrl+滚轮 / 拖拽)
  □ 阅读进度保存
  □ 暗黑主题生效
  □ 空 .cbz 文件不崩溃
```

---

## 7. Phase 2: 双页 + 性能

> **目标**: 双页模式、跨页检测、流畅动画、大图分块加载
> **预估**: 2 周

### 7.1 任务列表

```
P2.1 ── 双页布局引擎
  文件: src/Comicer.Rendering/DoublePageLayout/DoublePageLayout.cs
        src/Comicer.Rendering/DoublePageLayout/SpreadDetector.cs
  功能: 自适应单/双页模式
        跨页检测: 宽高比 > 1.3 → 全宽渲染
        用户可强制切换

P2.2 ── 书脊中缝渲染
  文件: src/Comicer.Rendering/DoublePageLayout/SpineRenderer.cs
  功能: 左侧 2px 阴影渐变
        右侧 2px 阴影渐变
        中央 1px 高光线
        详见 MASTER §6.3

P2.3 ── 翻页动画
  文件: src/Comicer.Rendering/PageRenderer/PageCurlEffect.cs
        src/Comicer.Rendering/Shaders/pagecurl.hlsl
  功能: 3D 卷页效果 (300ms)
        低配设备自动降级到平移
        用户可选无动画

P2.4 ── 虚拟化渲染
  文件: src/Comicer.Rendering/PageRenderer/VirtualizedPageRenderer.cs
  功能: 只渲染可视区域 + 预加载前后各 N 页
        ViewModel 可配置 N (默认 3)

P2.5 ── 分块加载
  文件: src/Comicer.Rendering/TileCache/TileCacheManager.cs
  功能: 超大图 (>4096px) 按 512×512 瓦片加载
        可视区优先加载，滚动动态更新

P2.6 ── 控制栏交互系统
  文件: 更新 ReaderPage.xaml
  功能: 顶部/底部半透明浮条 (40px)
        3 秒自动淡出 (200ms fade)
        鼠标移入顶部/底部 80px 区域显示
        中间 1/3 点击切换显隐

P2.7 ── PageScrubber 控件
  文件: src/Comicer.App/Controls/PageScrubber.cs
  功能: 进度条 (4px) + 拖拽缩略图浮窗
        平时显示细线进度
        拖拽时弹出缩略图预览 (120px)

P2.8 ── Phase 2 自测清单
  □ 双页模式自动切换 (宽 > 1008px)
  □ 跨页图全宽渲染
  □ 中缝阴影视觉效果
  □ 翻页动画流畅 (60fps)
  □ 控制栏 3 秒自动隐藏
  □ 超大图 (4K+) 无卡顿
  □ 缩略图拖拽预览
```

---

## 8. Phase 3: 书架与管理

> **目标**: SQLite 持久化、系列详情、收藏、EPUB
> **预估**: 2 周

### 8.1 任务列表

```
P3.1 ── SQLite 数据层
  文件: src/Comicer.Core/Storage/LibraryDbContext.cs
        src/Comicer.Core/Storage/BookRepository.cs
        src/Comicer.Core/Storage/SeriesRepository.cs
  功能: 数据库迁移 (Code-First)
        CRUD: 漫画、系列、进度、收藏

P3.2 ── 自动扫描 + 增量更新
  文件: src/Comicer.Core/Services/ComicLibraryService.cs
  功能: 启动时扫描配置目录
        FileSystemWatcher 实时监测
        只处理新增/修改的文件

P3.3 ── 系列详情页
  文件: src/Comicer.App/Views/SeriesDetailPage.xaml
        src/Comicer.App/ViewModels/SeriesDetailViewModel.cs
  功能: 左侧 30% 列表 (卷/话)
        右侧 70% 预览 (封面大图 + 系列信息)
        自然排序 (第2话 → 第10话)

P3.4 ── 收藏功能
  文件: src/Comicer.Core/Services/FavoritesManager.cs
        src/Comicer.App/Views/FavoritesPage.xaml (或 LibraryPage 筛选)
  功能: 加入/移出收藏
        收藏夹页面 (复用书架网格)

P3.5 ── EPUB 支持
  文件: src/Comicer.Core/ArchiveReaders/EpubArchiveReader.cs
  功能: OPF 解析 → 提取图片流
        基本阅读 (Phase 3 仅基础)

P3.6 ── 右键菜单
  功能: 标记已读/未读
        打开文件位置
        从库中移除
        封面重新提取

P3.7 ── 拖入导入
  功能: 拖入 .cbz/.zip/.epub 到书架区
        拖入时虚线边框反馈
        自动复制到默认目录

P3.8 ── Phase 3 自测清单
  □ SQLite 创建/读取正常
  □ 目录扫描增量更新
  □ 系列详情页正确展示
  □ 收藏添加/取消/筛选
  □ EPUB 基本可读
  □ 右键菜单完整
  □ 拖入导入工作
```

---

## 9. Phase 4: 打磨与开源

> **目标**: 设置页、字体选择、密度切换、性能优化、开源准备
> **预估**: 1 周

### 9.1 任务列表

```
P4.1 ── 设置页面
  文件: src/Comicer.App/Views/SettingsPage.xaml
        src/Comicer.App/ViewModels/SettingsViewModel.cs
        src/Comicer.App/Services/SettingsService.cs
  功能: 目录管理 (添加/删除/自动扫描开关)
        外观 (阅读背景、书架密度、自定义字体)
        阅读 (默认模式、阅读方向、翻页动画)
        性能 (预加载页数、缓存上限、GPU 加速)

P4.2 ── 字体选择器
  功能: 扫描系统字体
        扫描 %LOCALAPPDATA%\Comicer\fonts\ 下的 .ttf/.otf
        实时预览
        保存用户选择

P4.3 ── 书架密度切换
  功能: 三种密度 (宽松/标准/紧凑)
        在书架顶栏切换
        保存密度偏好

P4.4 ── 空状态 + 首次启动
  文件: 更新 LibraryPage.xaml
  功能: 无漫画时显示氛围插画
        "添加漫画目录" 引导按钮
        首次启动细节

P4.5 ── 快捷键系统
  文件: src/Comicer.App/Services/KeyboardAcceleratorService.cs
  功能: ←/→ 翻页, Esc 退出, Ctrl+滚轮 缩放
        F11 全屏, Ctrl+S 书签
        可自定义 (Phase 4 预留)

P4.6 ── 键盘/屏幕阅读器无障碍
  功能: Tab 导航, 焦点可见 (4px Accent 环)
        图标 UIA Name, 控件的 AutomationProperties
        检测系统"减少动画"设置

P4.7 ── 多语言预留
  功能: 字符串抽取到 .resw 文件
        简体中文 + 英文

P4.8 ── 性能优化
  功能: Win2D 资源泄漏检查
        内存分析工具 (dotnet-counters)
        大文件加载速度 (1000+ 页)
        GPU 加速开关验证

P4.9 ── 开源准备
  文件: README.md 完善 (已存在)
        LICENSE (MIT)
        .github/workflows/build.yml
        CONTRIBUTING.md
        CITATION.cff (可选)

P4.10 ── Phase 4 自测清单
  □ 设置页所有开关/选择器生效
  □ 字体切换后标题正确渲染
  □ 书架三档密度切换
  □ 空状态插画 + 引导
  □ 热键翻页/退出
  □ 中英文界面可切换
  □ 连续阅读 1000+ 页不崩溃
  □ CPU/GPU 占用合理
  □ GitHub CI 通过
```

---

## 10. WinUI 3 避坑指南

### 已知问题与对策

| 问题 | 表现 | 对策 |
|------|------|------|
| x:Bind 不支持设计时 | VS 设计器不显示数据 | 运行时 ViewModel 赋值即可，不影响功能 |
| NavigationView 导航闪烁 | 切换页面时短暂空白 | 用 `Frame` 容器 + `ContentFrame.Navigate` |
| CanvasAnimatedControl 与 XAML 重叠 | 控件覆盖或闪烁 | Canvas 做底层，XAML overlay 做顶层 |
| FileOpenPicker 需要窗口句柄 | 调用时异常 | `IInitializeWithWindow` WinRT.Interop 初始化 |
| Mica 背景 Win10 不支持 | 回退到纯色 | 在 App.xaml 做版本检测 |
| Win2D 资源泄漏 | GPU 内存持续增长 | CanvasBitmap 使用 `using` 或 `Dispose` |
| 高 DPI 缩放 | 界面模糊或错位 | 启用 `IsHighContrastAdjustment` + DPI 感知声明 |
| 打包 MSIX 文件关联 | 双击 .cbz 不打开 | Package.appxmanifest 注册文件类型 |

### 性能优化优先级

```
高优先级 (影响体验):
  1. 分块加载 (512×512 tile)
  2. 虚拟化渲染 (只渲染可视区)
  3. 三级缓存 (内存 → 磁盘 → 原始)
  4. 异步解码 (不阻塞 UI 线程)

中优先级 (影响流畅度):
  5. LRU 缓存淘汰策略
  6. 缩略图预生成 (后台线程)
  7. GPU 加速开关 (低配设备降级)

低优先级 (锦上添花):
  8. 动画 60fps 保证
  9. 内存池复用
  10. DirectStorage 预览
```

---

## 11. 开源注意事项

### 11.1 提交规范

```
chore: 项目初始化、配置变更
feat: 新功能
fix: 修复缺陷
refactor: 重构
perf: 性能优化
docs: 文档更新
style: 代码格式 (非逻辑改动)
```

示例：
```
feat: 实现双页模式中缝渲染
fix: 大图解码导致 OOM
docs: 更新 README 安装步骤
```

### 11.2 分支策略

```
main        ── 稳定版本，保护分支
develop     ── 日常开发
feature/*   ── 功能分支 (如 feature/double-page)
fix/*       ── 修复分支
```

### 11.3 代码审查清单 (每次 PR)

```
[ ] dotnet build --configuration Release 通过
[ ] dotnet test 通过
[ ] 无 NuGet 包版本冲突
[ ] 新依赖有 MIT / Apache-2.0 许可
[ ] 无硬编码路径
[ ] 无日志/注释泄露敏感信息
[ ] 设计规范与 design-system/MASTER.md 一致
```

### 11.4 Release 流程

```
1. develop → main 合并
2. git tag v1.0.0
3. GitHub Release 发布
4. GitHub Actions 构建 MSIX 包
5. 上传 Release Assets (Comicer_x.x.x.msix)
6. 更新 README 版本号
```

---

## 12. AGENTS.md

在项目根目录创建 `AGENTS.md`，告知 opencode 项目特定的行为规则：

```markdown
# Comicer AGENTS.md — opencode 行为指引

## 构建命令
- 编译全部: `dotnet build`
- 运行: `dotnet run --project src/Comicer.App`
- 测试: `dotnet test`
- 清理: `dotnet clean`

## 代码规范
- 使用文件范围命名空间 (file-scoped namespace)
- 使用 CommunityToolkit.Mvvm 源生成器: `[ObservableProperty]`, `[RelayCommand]`
- 所有 XAML 样式资源在 `Styles/` 文件夹内
- 不生成注释
- 图片渲染优先使用 Win2D，不使用 Image 控件
- 异步方法使用 Async 后缀
- 接口定义在 Core 库，实现在 App 库
- ViewModel 不直接引用 WinUI 类型

## 项目依赖
- Comicer.Core: 纯 .NET 类库，无 WinUI 依赖
- Comicer.App: WinUI 3 Views + ViewModels
- Comicer.Rendering: Win2D 渲染引擎

## 设计参考
- 配色/字体/间距: 见 design-system/MASTER.md
- 页面布局规范: 见 docs/design-spec.md
- 开发阶段计划: 见 docs/dev-plan.md
```
