# Comicer 开发设计文档

> 版本: 1.0 | 日期: 2026-07-05
> 基于 `design-system/MASTER.md` 的设计规范，面向开发实现。

---

## 目录

1. [项目概览](#1-项目概览)
2. [技术栈与依赖](#2-技术栈与依赖)
3. [资源字典结构](#3-资源字典结构)
4. [页面路由与导航](#4-页面路由与导航)
5. [页面实现细则](#5-页面实现细则)
6. [自定义控件](#6-自定义控件)
7. [渲染引擎接口](#7-渲染引擎接口)
8. [数据流与状态管理](#8-数据流与状态管理)
9. [开发顺序与里程碑](#9-开发顺序与里程碑)
10. [测试策略](#10-测试策略)

---

## 1. 项目概览

Comicer 是一个 Windows 桌面漫画阅读器，基于 WinUI 3 + .NET 9 构建。

### 1.1 设计目标

- **沉浸优先**: 影院暗黑主题，控制栏自动隐藏，最小化 UI 干扰
- **高性能**: GPU 加速渲染，虚拟化页面，三级缓存
- **原生感**: Win11 Fluent Design 基础之上，加入漫画阅读器专属质感
- **中日双语友好**: Noto CJK 回退，RTL 阅读方向默认，日漫书名渲染

### 1.2 解决方案结构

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
│   │   ├── Converters/                # BoolToVisibility, ProgressToWidth, etc.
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
└── docs/
    └── design-spec.md                 # 本文件
```

---

## 2. 技术栈与依赖

| 包 | 版本 | 用途 |
|----|------|------|
| `Microsoft.WindowsAppSDK` | 1.6+ | WinUI 3 运行时 |
| `Microsoft.Graphics.Win2D` | 1.3+ | Direct2D GPU 加速渲染 |
| `CommunityToolkit.Mvvm` | 8.4+ | MVVM 源生成器 |
| `CommunityToolkit.WinUI` | 8.2+ | 附加控件（SettingsCard 等） |
| `Microsoft.Extensions.DependencyInjection` | 9.0 | DI 容器 |
| `Microsoft.Data.Sqlite` | 9.0 | SQLite 数据存储 |
| `SharpCompress` | 0.38+ | ZIP/CBZ/RAR/CBR 解压 |
| `SkiaSharp` | 3.0+ | 图片解码（备选 ImageSharp） |

---

## 3. 资源字典结构

所有样式、颜色、字体资源集中管理在 `Comicer.App/Styles/` 下：

```
Styles/
├── Colors.xaml          # 语义色板 (ResourceDictionary)
├── Typography.xaml      # TextBlock/TextBlock styles
├── Spacing.xaml         # Thickness/Margin 资源
├── Animations.xaml      # Storyboard 定义
├── ControlStyles.xaml   # Button, ToggleSwitch, Slider 默认样式覆盖
└── Merged.xaml          # 聚合上述所有字典
```

### 3.1 Colors.xaml 关键资源

```xml
<!-- 基底色 -->
<Color x:Key="ColorBgDeep">#020203</Color>
<Color x:Key="ColorBgBase">#0A0A0C</Color>
<Color x:Key="ColorBgElevated">#0F0F14</Color>
<Color x:Key="ColorBgMuted">#1A1A20</Color>

<!-- 前景色 -->
<Color x:Key="ColorFgPrimary">#EDEDEF</Color>
<Color x:Key="ColorFgSecondary">#8A8F98</Color>
<Color x:Key="ColorFgTertiary">#5C6068</Color>

<!-- 强调色 -->
<Color x:Key="ColorAccent">#F97316</Color>
<Color x:Key="ColorAccentHover">#FB923C</Color>

<!-- 边框 -->
<Color x:Key="ColorBorder">#14FFFFFF</Color>
<Color x:Key="ColorBorderActive">#4DF97316</Color>
<Color x:Key="ColorDivider">#0FFFFFFF</Color>

<!-- Brush 资源 -->
<SolidColorBrush x:Key="AccentBrush" Color="{StaticResource ColorAccent}" />
<SolidColorBrush x:Key="BgBaseBrush" Color="{StaticResource ColorBgBase}" />
<!-- ... -->
```

### 3.2 Typography.xaml 关键资源

```xml
<Style x:Key="BodyTextStyle" TargetType="TextBlock">
    <Setter Property="FontFamily" Value="Segoe UI Variable Text" />
    <Setter Property="FontSize" Value="14" />
    <Setter Property="LineHeight" Value="20" />
    <Setter Property="Foreground" Value="{StaticResource FgPrimaryBrush}" />
</Style>

<Style x:Key="CaptionTextStyle" TargetType="TextBlock">
    <Setter Property="FontFamily" Value="Segoe UI Variable Small" />
    <Setter Property="FontSize" Value="12" />
    <Setter Property="LineHeight" Value="16" />
    <Setter Property="Foreground" Value="{StaticResource FgSecondaryBrush}" />
</Style>
```

---

## 4. 页面路由与导航

### 4.1 NavigationView 结构

```
App.xaml.cs
  └── MainWindow.xaml
       └── NavigationView
            ├── NavigationViewItem: 书架 (LibraryPage)     ← 默认页
            ├── NavigationViewItem: 收藏 (FavoritesPage)
            └── NavigationViewItem: 设置 (SettingsPage)
```

### 4.2 页面导航关系

```
LibraryPage ──(点击系列卡片)──→ SeriesDetailPage
                                   │
                                   └──(点击卷/话)──→ ReaderPage
```

- 阅读器通过 `Frame.Navigate(typeof(ReaderPage), comicBookId)` 进入
- 阅读器内不显示 NavigationView（全屏沉浸）
- Esc / 返回按钮 `Frame.GoBack()` 回到上一页

### 4.3 NavigationView 自适应模式

| 窗口宽度 | DisplayMode | Pane 宽度 |
|----------|-------------|-----------|
| < 640px | Minimal | 48px (浮动) |
| 641–1007px | Compact | 48px |
| ≥ 1008px | Expanded | 256px |

---

## 5. 页面实现细则

### 5.1 LibraryPage (书架)

**ViewModel**: `LibraryViewModel`

```csharp
public partial class LibraryViewModel : ObservableObject
{
    [ObservableProperty] private ObservableCollection<ComicBookTile> _books;
    [ObservableProperty] private string _searchText;
    [ObservableProperty] private LibraryGroupMode _groupMode; // All / BySeries / Favorites
    [ObservableProperty] private LibraryDensity _density;     // Spacious / Standard / Compact
    [ObservableProperty] private bool _isScanning;
    
    [RelayCommand] private async Task RefreshLibrary();
    [RelayCommand] private async Task AddDirectory();
    [RelayCommand] private void NavigateToSeries(ComicBookTile tile);
    [RelayCommand] private void OpenReader(ComicBookTile tile);
}
```

**视图要点**:
- `ItemsWrapGrid` 在 `GridView` 中实现响应式列数
- `ComicBookTile` 自定义控件展示封面缩略图 + 标题 + 进度条 + 未读角标
- 顶栏: 搜索框 (AutoSuggestBox) + 密度切换按钮
- 分组标签: 全部 / 按系列 / 收藏 (Pivot 或 RadioButtons)
- 空状态: 显示氛围插画 + 引导按钮（见 MASTER §6.6）

**列数绑定**:
```csharp
// 监听窗口大小变化，动态计算 ItemsWrapGrid 的 MaximumRowsOrColumns
int GetColumnCount(double windowWidth, LibraryDensity density) => density switch
{
    LibraryDensity.Spacious => windowWidth switch { < 640 => 2, < 1008 => 3, < 1440 => 4, _ => 5 },
    LibraryDensity.Standard => windowWidth switch { < 640 => 2, < 1008 => 4, < 1440 => 5, _ => 6 },
    LibraryDensity.Compact  => windowWidth switch { < 640 => 2, < 1008 => 5, < 1440 => 7, _ => 8 },
};
```

---

### 5.2 SeriesDetailPage (系列详情)

**ViewModel**: `SeriesDetailViewModel`

**布局**: 两栏 Grid
- 左侧 (`30%` 宽): `ListView` 展示卷/话列表
- 右侧 (`70%` 宽): 选中项的预览区

```xaml
<Grid ColumnDefinitions="3*,7*">
    <ListView Grid.Column="0" ItemsSource="{x:Bind ViewModel.Volumes}"
              SelectedItem="{x:Bind ViewModel.SelectedVolume, Mode=TwoWay}">
        <ListView.ItemTemplate>
            <DataTemplate x:DataType="models:ComicVolume">
                <!-- 标题 + 进度条 + 状态标签 -->
            </DataTemplate>
        </ListView.ItemTemplate>
    </ListView>
    
    <StackPanel Grid.Column="1" Padding="32">
        <Image Source="{x:Bind ViewModel.SelectedVolume.CoverThumbnail}" />
        <TextBlock Text="{x:Bind ViewModel.SelectedVolume.Title}" />
        <!-- 系列元信息 -->
    </StackPanel>
</Grid>
```

---

### 5.3 ReaderPage (阅读器) — 核心页面

**ViewModel**: `ReaderViewModel`

```csharp
public partial class ReaderViewModel : ObservableObject
{
    // --- 当前阅读状态 ---
    [ObservableProperty] private ComicBook _currentBook;
    [ObservableProperty] private int _currentPageIndex;
    [ObservableProperty] private int _totalPages;
    
    // --- 控制栏状态 ---
    [ObservableProperty] private bool _isControlBarVisible = true;
    [ObservableProperty] private double _controlBarOpacity = 1.0;
    
    // --- 阅读设置 ---
    [ObservableProperty] private PageMode _pageMode;     // Single / Double / Auto
    [ObservableProperty] private ReadingDirection _direction; // LTR / RTL
    [ObservableProperty] private FitMode _fitMode;       // FitWidth / FitHeight / Original
    [ObservableProperty] private double _zoomLevel = 1.0;
    [ObservableProperty] private FlipAnimation _flipAnimation; // Curl / None
    
    // --- 命令 ---
    [RelayCommand] private void GoToNextPage();
    [RelayCommand] private void GoToPreviousPage();
    [RelayCommand] private void GoToNextChapter();
    [RelayCommand] private void GoToPreviousChapter();
    [RelayCommand] private void ToggleControlBar();
    [RelayCommand] private void TogglePageMode();
    [RelayCommand] private void ToggleBookmark();
    [RelayCommand] private void ExitReader();
    
    // --- 工具方法 ---
    private IDisposable _autoHideTimer;
    private void ResetAutoHideTimer();  // 任何用户交互后调用
}
```

**页面结构**:

```
ReaderPage.xaml
├── Canvas (全屏，Win2D 渲染)
│   └── ComicReaderCanvas (自定义控件，§6.3)
├── Grid (顶部控制栏覆盖层, VerticalAlignment.Top)
│   ├── Button (返回)
│   ├── TextBlock (书名 + 卷名)
│   ├── TextBlock (页码 42/187)
│   └── Button (更多)
├── Grid (底部控制栏覆盖层, VerticalAlignment.Bottom)
│   ├── Button (上一话)
│   ├── PageScrubber (自定义控件，§6.2)
│   ├── Button (下一话)
│   ├── StackPanel (工具栏)
│   │   ├── Button (缩放 -)
│   │   ├── TextBlock (缩放百分比)
│   │   ├── Button (缩放 +)
│   │   ├── Button (单/双页切换)
│   │   ├── Button (适应模式)
│   │   └── Button (书签)
```

**控制栏动画 (C# code-behind)**:

```csharp
private void ShowControlBars()
{
    // 150ms ease-out opacity 0 → 1
    var animation = TopBar.CreateOpacityAnimation(0.0, 1.0, TimeSpan.FromMilliseconds(150));
    Storyboard.SetTarget(animation, TopBar);
    // ... 同样处理 BottomBar
    ResetAutoHideTimer();
}

private void StartAutoHideCountdown()
{
    _autoHideTimer?.Dispose();
    _autoHideTimer = Observable.Timer(TimeSpan.FromSeconds(3))
        .Subscribe(_ => 
        {
            _ = DispatcherQueue.TryEnqueue(() => HideControlBars());
        });
}

private void HideControlBars()
{
    // 200ms ease-in-out opacity 1 → 0
    var animation = TopBar.CreateOpacityAnimation(1.0, 0.0, TimeSpan.FromMilliseconds(200));
    // ...
}
```

**点击热区**:

```
┌─────────────────────────────────────────┐
│  ← 左 1/3        │  中 1/3  │  右 1/3 →  │
│  PointerPressed   │ Pointer  │ Pointer    │
│  → 上一页         │ Pressed  │ Pressed    │
│                   │ → 切换栏 │ → 下一页   │
└─────────────────────────────────────────┘
```

在 `ComicReaderCanvas` 中处理:
```csharp
private void OnPointerPressed(object sender, PointerRoutedEventArgs e)
{
    var point = e.GetCurrentPoint(this).Position;
    var third = this.ActualWidth / 3;
    
    if (point.X < third)
        ViewModel.GoToPreviousPageCommand.Execute(null);
    else if (point.X > third * 2)
        ViewModel.GoToNextPageCommand.Execute(null);
    else
        ViewModel.ToggleControlBarCommand.Execute(null);
}
```

---

## 6. 自定义控件

### 6.1 BookCoverCard

书架网格中的漫画卡片。

```
┌─────────────────┐
│                 │
│   封面图片       │  ← 3:4 比例，8px 圆角，ImageBrush
│   (160-240px)   │     Win2D 异步加载缩略图
│                 │
│   题目          │  ← TextBlock, 14px, 最多 2 行, 尾省略
│   ━━━━━━━━━     │  ← 进度条 4px, Accent 色填充
│              ●  │  ← 未读角标 (右上角, 8px 圆点, Accent 色)
└─────────────────┘
```

**属性**:
- `CoverSource` (ImageSource)
- `Title` (string)
- `ProgressPercent` (double, 0-100)
- `IsUnread` (bool)
- `IsFavorite` (bool)
- `Command` (ICommand) — 点击命令
- `RightTappedCommand` (ICommand) — 右键菜单命令

**Hover 动效**: Scale 1.03, 200ms spring, BorderBrush 从 `#14FFFFFF` → `#4DF97316`

### 6.2 PageScrubber

底栏进度/页码滑块。

```
 42/187 ──●────────────────────
              ↑ 拖拽时显示缩略图浮窗 (120px 高, Acrylic 背景)
```

**属性**:
- `CurrentPage` (int)
- `TotalPages` (int)
- `ThumbnailSource` (ImageSource) — 当前拖拽位置的缩略图
- `IsThumbnailVisible` (bool)

**行为**:
- 平时: 细线进度条（4px 高，`--color-muted` 底 + Accent 填充）
- 拖拽时: 在滑块上方弹出缩略图浮窗（`Flyout` 或自定义 Popup）
- 取消拖拽: 浮窗消失，跳转到目标页

### 6.3 ComicReaderCanvas

核心 Win2D 渲染画布。**最复杂的自定义控件**。

**渲染流程**:

```
1. 收到 CurrentPageIndex 变化
2. 确定需要渲染的页面 (单页模式: 1 页; 双页模式: 2 页)
3. 检查 ImagePipeline 缓存
   ├── 命中 → 直接获取 Win2D CanvasBitmap
   └── 未命中 → 异步解码 + 加入缓存队列
4. 计算布局 (适应模式、缩放、双页偏移)
5. Win2D DrawImage 渲染
6. 双页模式 → 额外渲染中缝 SpineRenderer
7. 翻页动画 → 启动 Storyboard / CompositionAnimation
```

**双页中缝渲染 (SpineRenderer)**:

```csharp
// 在 Win2D CanvasAnimatedControl.Draw 中
void DrawSpine(CanvasDrawingSession ds, float centerX, float top, float bottom)
{
    // 左侧阴影 (2px, 渐变)
    using var leftShadow = new CanvasLinearGradientBrush(sender, 
        new[] { Color.FromArgb(0x66, 0, 0, 0), Color.FromArgb(0x00, 0, 0, 0) });
    leftShadow.StartPoint = new Vector2(centerX - 2, 0);
    leftShadow.EndPoint = new Vector2(centerX, 0);
    ds.FillRectangle(centerX - 2, top, 2, bottom - top, leftShadow);
    
    // 右侧阴影 (2px, 渐变)
    using var rightShadow = new CanvasLinearGradientBrush(sender,
        new[] { Color.FromArgb(0x66, 0, 0, 0), Color.FromArgb(0x00, 0, 0, 0) });
    rightShadow.StartPoint = new Vector2(centerX, 0);
    rightShadow.EndPoint = new Vector2(centerX + 2, 0);
    ds.FillRectangle(centerX, top, 2, bottom - top, rightShadow);
    
    // 中央高光线 (1px)
    ds.DrawLine(centerX, top, centerX, bottom, Color.FromArgb(0x14, 255, 255, 255), 1);
}
```

**翻页动画 (3D Curl, Phase 2)**:

```
在 Win2D 中使用像素着色器 (PixelShaderEffect) 实现页角卷曲:

1. 将当前页渲染到离屏 CanvasRenderTarget
2. 将离屏纹理传入自定义 HLSL 像素着色器
3. 着色器根据 progress (0→1) 对纹理 UV 做卷曲变形
4. 同时渲染下一页在卷曲边缘露出
5. progress 由 CompositionAnimation 驱动 (300ms)

HLSL 着色器参考:
  - "page curl" shader 算法
  - 输入: 纹理 + progress + curlRadius + 阴影方向
```

> 降级策略: 若 GPU 不支持着色器或运行 < 60fps，自动退化为平移动画或直接切换。

---

## 7. 渲染引擎接口

### 7.1 IArchiveReader (Comicer.Core)

```csharp
public interface IArchiveReader : IDisposable
{
    int PageCount { get; }
    Stream GetPageStream(int index);
    string GetPageFileName(int index);    // 用于调试/日志
    byte[] GetPageBytes(int index);       // 小文件直接返回 bytes
}
```

**实现**:
- `ZipArchiveReader : IArchiveReader` — 支持 `.zip`/`.cbz`
- `EpubArchiveReader : IArchiveReader` — Phase 3

### 7.2 IImagePipeline (Comicer.Core)

```csharp
public interface IImagePipeline
{
    Task<CanvasBitmap> DecodePageAsync(ICanvasResourceCreator device, Stream imageStream, int pageIndex);
    Task<CanvasBitmap> GetThumbnailAsync(ICanvasResourceCreator device, string comicPath, int pageIndex);
    void PreloadPages(string comicPath, IEnumerable<int> pageIndices, int priority);
    void ClearCache(string comicPath = null);  // null = 清空全部
    long CacheSizeBytes { get; }
}
```

**缓存策略**:
- L1: `ConcurrentDictionary<int, CanvasBitmap>` — 当前阅读会话，LRU 淘汰，上限 N 页
- L2: 磁盘 `%LOCALAPPDATA%\Comicer\thumbnails\` — 永久缩略图缓存
- L3: 重新从 Archive 读取 + 解码

### 7.3 IZoomPanController (Comicer.Rendering)

```csharp
public interface IZoomPanController
{
    float ZoomLevel { get; set; }
    Vector2 Offset { get; set; }
    FitMode FitMode { get; set; }
    
    void HandlePointerWheel(PointerRoutedEventArgs e);   // Ctrl+滚轮 → 缩放; 普通 → 滚动
    void HandleManipulationDelta(ManipulationDeltaRoutedEventArgs e); // 触控捏合/平移
    void HandleDoubleTap(PointerRoutedEventArgs e);     // 切换适应模式
    void ResetToFit();                                   // 重置到适应模式
    void ZoomToRect(Rect rect);                          // 缩放到指定区域
}
```

---

## 8. 数据流与状态管理

### 8.1 MVVM 架构

```
View (XAML) ←→ ViewModel (ObservableObject) ←→ Service (DI)
    │                    │                          │
    x:Bind           [ObservableProperty]      IComicLibraryService
    x:Bind           [RelayCommand]            IProgressTracker
    Events           AsyncRelayCommand         IFavoritesManager
                                              ISettingsService
```

### 8.2 核心 Service 接口

```csharp
public interface IComicLibraryService
{
    Task<IReadOnlyList<ComicBook>> GetAllBooksAsync();
    Task<IReadOnlyList<ComicSeries>> GetAllSeriesAsync();
    Task<ComicBook> GetBookByIdAsync(string id);
    Task ScanDirectoryAsync(string path, IProgress<ScanProgress> progress);
    event EventHandler<LibraryChangedEventArgs> LibraryChanged;
}

public interface IProgressTracker
{
    Task<ReadingProgress> GetProgressAsync(string bookId);
    Task UpdateProgressAsync(string bookId, int pageIndex, int totalPages);
    Task<IReadOnlyList<ReadingProgress>> GetProgressForSeriesAsync(string seriesId);
}

public interface ISettingsService
{
    T Get<T>(string key, T defaultValue = default);
    void Set<T>(string key, T value);
    IObservable<T> Observe<T>(string key, T defaultValue = default);
}
```

### 8.3 DI 注册 (App.xaml.cs / Program.cs)

```csharp
services.AddSingleton<IComicLibraryService, ComicLibraryService>();
services.AddSingleton<IProgressTracker, ProgressTracker>();
services.AddSingleton<IFavoritesManager, FavoritesManager>();
services.AddSingleton<ISettingsService, SettingsService>();
services.AddSingleton<IImagePipeline, ImagePipeline>();
services.AddTransient<IArchiveReaderFactory, ArchiveReaderFactory>();

// ViewModels
services.AddTransient<LibraryViewModel>();
services.AddTransient<SeriesDetailViewModel>();
services.AddTransient<ReaderViewModel>();
services.AddTransient<SettingsViewModel>();
```

---

## 9. 开发顺序与里程碑

### Phase 1: MVP — 可读（目标: 4 周）

| 任务 | 文件 | 产出 |
|------|------|------|
| 项目脚手架 | `.sln`, `.csproj` 创建 | 可编译运行的空 WinUI 3 窗口 |
| Core.Models | `ComicBook.cs`, `ComicPage.cs`, `ComicSeries.cs` | 数据模型定义 |
| ZipArchiveReader | `ZipArchiveReader.cs` | 读取 `.cbz`/`.zip` 获取页面流 |
| ImagePipeline (基础) | `ImagePipeline.cs` | SkiaSharp 解码 → Win2D CanvasBitmap |
| ComicReaderCanvas (单页) | `ComicReaderCanvas.cs` | 单页居中渲染 + 缩放 + 平移 |
| ReaderPage (基础) | `ReaderPage.xaml`, `ReaderViewModel.cs` | 打开 cbz → 翻页 → 数字页码 |
| LibraryPage (基础) | `LibraryPage.xaml`, `LibraryViewModel.cs` | 手动选择目录 → 扫描 → 封面网格 |
| Styles/Colors.xaml | 按 MASTER §3.1 | 暗黑主题生效 |

### Phase 2: 双页 + 性能（目标: 3 周）

| 任务 | 文件 | 产出 |
|------|------|------|
| 双页模式 | `DoublePageLayout.cs` | 自动/手动双页切换 |
| 跨页检测 | `SpreadDetector.cs` | 宽高比 > 1.3 全宽渲染 |
| 中缝渲染 | `SpineRenderer.cs` | 渐变阴影 + 高光线 |
| 翻页动画 (Curl) | `PageCurlEffect.cs` + HLSL | 3D 卷页效果 |
| 虚拟化渲染 | `VirtualizedPageRenderer.cs` | 仅渲染可视 + 前后预加载 |
| 分块加载 | `TileCacheManager.cs` | 512×512 瓦片 |
| 控制栏系统 | ReaderPage 的顶部/底部栏 | 自动隐藏 + 动画 |
| PageScrubber | `PageScrubber.cs` | 进度条 + 拖拽缩略图 |

### Phase 3: 书架与管理（目标: 3 周）

| 任务 | 文件 | 产出 |
|------|------|------|
| SQLite 数据层 | `LibraryDbContext.cs`, Repositories | 扫描结果持久化 |
| 自动扫描 | `LibraryScanner.cs` | 增量扫描 + 文件监视 |
| 系列详情页 | `SeriesDetailPage.xaml` | 左侧列表 + 右侧预览 |
| 阅读进度 | `ProgressTracker.cs` | 记录/恢复阅读位置 |
| 收藏功能 | `FavoritesManager.cs` | 收藏 + 收藏页 |
| EPUB 解析 | `EpubArchiveReader.cs` | 基本 EPUB 支持 |
| 右键菜单 | ContextFlyout | 标记已读、收藏、打开位置 |
| 拖入导入 | Drag & Drop handler | 拖入 cbz/zip → 导入 |

### Phase 4: 打磨（目标: 2 周）

| 任务 | 文件 | 产出 |
|------|------|------|
| 设置页面 | `SettingsPage.xaml` | 完整设置功能 |
| 字体选择器 | Font picker in Settings | 自定义标题字体 |
| 书架密度切换 | LibraryPage density toggle | 宽松/标准/紧凑 |
| 空状态插画 | Win2D 几何插画 | 首次启动引导 |
| 快捷键系统 | `KeyboardAcceleratorService.cs` | 键盘操作映射 |
| 性能优化 | 缓存调优、内存泄漏检查 | 稳定 60fps |
| 多语言预留 | `.resw` 资源文件 | 字符串抽取 |

---

## 10. 测试策略

### 10.1 单元测试

| 测试目标 | 框架 | 文件 |
|----------|------|------|
| ArchiveReader | xUnit + Moq | `ZipArchiveReaderTests.cs` |
| ImagePipeline (缓存) | xUnit | `ImagePipelineTests.cs` |
| ProgressTracker | xUnit + SQLite in-memory | `ProgressTrackerTests.cs` |
| LibraryScanner | xUnit + 临时文件 | `LibraryScannerTests.cs` |
| SpreadDetector | xUnit | `SpreadDetectorTests.cs` |
| TileCache | xUnit | `TileCacheManagerTests.cs` |
| ViewModels | xUnit + Moq | `LibraryViewModelTests.cs`, etc. |

### 10.2 集成测试

- WinAppDriver / Appium WinUI 自动化测试
- 阅读器烟雾测试: 打开 cbz → 翻页 → 缩放 → 退出

### 10.3 视觉验证

- 设计稿对照检查 (MASTER.md)
- 多分辨率测试: 1366×768, 1920×1080, 2560×1440, 3840×2160
- 暗黑主题验证: 对比度、焦点可见性
- 触控设备测试: Surface Pro 系列
