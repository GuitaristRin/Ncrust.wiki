# Windows 客户端

> `windows/` 目录，**C# + UWP + WinUI 2**（`Microsoft.UI.Xaml` 2.8.x，.NET Native）。当前版本 **1.0.0**（2026-09-27 发布，tag [`win-v1.0.0`](https://github.com/GuitaristRin/Ncrust/releases/tag/win-v1.0.0)，x64，Windows 10 1809+）。
>
> 与 Android **不共享实现代码**，共享 [`spec/`](Spec) 的规格与测试夹具；控件从 Kanesumi-sec-a 移植为 `Kanesumi.Xaml` 保证两端同源，但 Windows 允许在 Kanesumi 语言之上做新设计（桌面以美观为先，不逐像素对齐）。
>
> 权威工程指南是 [`windows/AGENTS.md`](https://github.com/GuitaristRin/Ncrust/blob/master/windows/AGENTS.md)，本文是其概览。**WinUI 3 / Windows App SDK 短期内不考虑，不要提议迁移。**

## 功能现状

已与 Android 主干基本对齐（2026-09-26/27 设备验收）：

- **首页**：每日推荐（可手动刷新）/ 推荐歌单 / 新歌速递，未登录显示登录提示卡
- **搜索**：导航面板搜索框即时建议（前 8 首、500 ms 防抖、带小封面）+ 搜索页三类并发；搜索记录（搜过的关键词 + 点过的条目，可单条删除 —— 桌面新增「搜过的关键词」一类）
- **详情页**：专辑 / 歌手 / 歌单，页头「全部播放 / 插播 / 最后播放」，磁贴右键菜单
- **音乐库**：收藏单曲 / 收藏专辑云同步，云端读失败不覆盖本地，可「重试同步」
- **播放**：5 种模式与 INFINITY 续播（相似歌曲 / 私人 FM，兜底每日推荐）、无缝播放、7 级音质自动降档、播放卡片显示实际在播音质、播放上报（webLog）
- **播放器层**：Groove 式传输栏 → 展开卡片（双语歌词 / 三分区队列）→ 真全屏（仅 `F11` 进入的系统全屏）
- **系统集成**：SMTC（系统媒体控制，`MediaPlayer` 自动接管）、后台音频、外置 `ncrust://` 尚未做
- **桌面独有**：**10 段均衡器**（31 Hz ~ 16 kHz，±12 dB，内置 9 预设 + `EXTENSION-20` + 动态低音 DSP 核心，用户预设存 `eq_presets.json`）

未做（M2 / M3 剩余）：多选批量操作、dolby / jyeffect 在 Windows 上的解码实测、8 种语言（当前仅 zh-CN）、`QrPair` 被扫端、`ncrust://` 协议。

## 项目结构

```
Ncrust.App ──► Kanesumi.Xaml
    │
    ├────────► Ncrust.Audio ──┐
    │                         ▼
    └────────────────► Ncrust.Core ◄── Ncrust.Core.Tests ──► spec/fixtures
```

| 项目 | 类型 | 职责 |
|---|---|---|
| `Ncrust.Core` | netstandard2.0 | 协议、加密、全部端点、队列状态机、音质阶梯、缓存、云收藏库、均衡器 DSP。**不依赖 WinRT 与 UI**，`await` 一律 `ConfigureAwait(false)` |
| `Kanesumi.Xaml` | UWP 类库 | 设计 token、缓动、样式、`MetroLyricsPanel`、`KanesumiAccent`（强调色跟随系统）。不依赖 Ncrust |
| `Ncrust.Audio` | Windows 运行时组件 | `IBasicAudioEffect` 均衡器音效，挂 `MediaPlayer`；只引用 Core |
| `Ncrust.App` | UWP 应用 | 页面、`PlaybackEngine`、Shell、登录层、平台接口实现 |
| `Ncrust.Core.Tests` | net9.0 + xUnit | **230 个测试**，直接读取 `../../spec/` 夹具（不复制），`dotnet test` 秒级跑完 |

Core 的 JSON 读写用自研零反射 `JsonValue` / `JsonText`（.NET Native 对反射敏感），不引入 System.Text.Json / Newtonsoft。DI / MVVM 框架不用，与 Android 一样单例即服务定位器，绑定只用 `x:Bind`。

## 播放架构

对应 Android 的 `PlaybackService`，但拆成「纯状态机 + 系统播放器」两层：

- **`Ncrust.Core.Playback.PlaybackQueue`** —— 纯状态机：队列、当前索引、5 种模式、乱序序列，负责决定「下一首是谁」。关键不变量与 Android 相同（`Queue[CurrentIndex]` 恒等于在播歌曲），由 `spec/fixtures/queue` 覆盖。
- **`Ncrust.App.Playback.PlaybackEngine`** —— 把决定落到 `MediaPlayer` + `MediaPlaybackList` 上：**滑动窗口只放「当前 + 下一首」两项**（不用系统自带的 ShuffleEnabled / AutoRepeatEnabled），`CurrentItemChanged` 时推进状态机、追加新项、移除已播项。`SINGLE` 是同一首歌的新条目，`LINE` 到尾不追加。
- **延迟取 URL**：条目经 `MediaSource.CreateFromMediaBinder` 创建，元数据（歌名 / 歌手 / 封面）创建时即挂上，URL 在 `Binding` 事件里才取（预取窗口 60 s 对齐 Android）。元数据跟着条目走，Android v1.3.2 修的「元数据串歌」在结构上不会出现。
- **音质降级**：`ItemFailed` → `QualityLadder` 沿阶梯降一级，`songId@level` 3 s 去重，原位置重建条目；`standard` 也失败跳下一首。**永不回退** `.../song/media/outer/url?id=X.mp3`。
- **SMTC**：系统媒体控制由 `MediaPlayer` 自动接管（对应 Android 的 MediaSession + 通知）；Android Auto 浏览树不移植。
- **进度**：`PositionChanged` 节流到 2 Hz，SeekBar 在合成线程自行插值。
- **设置**：音质按「网络是否计费」选档（默认同 Android 3 / 1）；音量与播放模式持久化并在启动恢复（Android 不持久化模式，桌面按 Groove 习惯记住）。
- **凭据**：Cookie 存 `PasswordVault`（Android 是明文 SharedPreferences）；队列等大块数据存 `LocalFolder/*.json`（`LocalSettings` 单值有大小上限）。

## 界面与交互

- **外壳**：WinUI 2 `NavigationView` 标准汉堡菜单（≥ 1008 展开 / 600~1008 紧凑 / < 600 最小），自定义标题栏，内容延伸进标题栏；底部 Groove 式传输栏（高 72，页面不被遮挡，因此**没有** Android 的 `BottomOverlayInset` 概念）。断点与 Android 相同：窗口宽 600。
- **播放器层**：一个常驻覆盖层 `PlayerHost`，由一个 `CompositionPropertySet` 驱动两个标量 —— `Progress`（0 传输栏 → 1 展开卡片）与 `Fullscreen`（0 卡片 → 1 真全屏）。**全应用只有一个封面元素**，尺寸 / 位置 / 缩放全部是引用标量的 `ExpressionAnimation`（对应 Android 的「单一 progress + graphicsLayer」GPU 零重组）。展开 400 ms `standard` / 收起 260 ms `fastOutSlowIn`，无弹簧。`Progress < 0.05` 时重子树经 `x:Load` 卸载。
- **真全屏** = 系统全屏（`TryEnterFullScreenMode`），**只能由 `F11` 进入**；`Esc` 逐层退出（全屏 → 卡片 → 迷你栏）。
- **主题**：强调色跟随 Windows 系统强调色（不做 6 色预设），明暗 3 模式同 Android；深色底 `#000000`。WinUI 2 用 `ControlsResourcesVersion="Version1"`（Windows 10 直角样式）；**按钮用微软原生样式**（AccentButtonStyle / AppBarButton），不用 Kanesumi 按钮样式。
- **快捷键**：Space / Ctrl+P 播放暂停，Ctrl+←/→ 切歌，Ctrl+F 搜索，Ctrl+L 展开收起播放器，F11 全屏，Alt+← 后退；媒体键由 SMTC 处理。
- **歌曲菜单**：右键 / 长按 / Shift+F10 `MenuFlyout`，菜单项与 Android `SongMenuSheet` 一致（「分享」在桌面是复制链接）；轻提示对齐 Android Toast。

## 登录

独立登录层（覆盖整个应用）两个入口：

1. **内嵌 WebView2 登录（默认）** —— 导航到网易云登录页，`CoreWebView2.CookieManager` 读 `MUSIC_U`（HttpOnly 也能读）。需要 [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。
2. **二维码登录** —— weapi unikey + 本地渲染，每 2 s 轮询最多 150 次（800 过期 / 802 已扫 / 803 成功），与 Android 同一套协议。

成功后存 `PasswordVault` → 注入 `NcmHttp.Cookie` → 刷新云端音乐库。**浏览器 Cookie 导入已证伪不可行**（Chrome / Edge 的 App-Bound Encryption + DB 锁），不要再尝试。

## 构建与测试

UWP **只能用 MSBuild、只能用 Release|x64**（Debug 的 .NET Native 依赖默认不预装的调试运行时；`dotnet build` 不支持）。环境：VS 2022 Build Tools + UWP 工作负载（Windows SDK 10.0.22621）+ .NET 9 SDK。

```powershell
$msbuild = "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\Bin\MSBuild.exe"
& $msbuild windows\Ncrust.Windows.sln /t:Restore /p:Configuration=Release /p:Platform=x64
& $msbuild windows\Ncrust.Windows.sln /p:Configuration=Release /p:Platform=x64
# 产物：windows\src\Ncrust.App\AppPackages\Ncrust.App_<版本>_x64_Test\*.msix

dotnet test windows\tests\Ncrust.Core.Tests      # Core 单测，无需部署 UWP
```

本地运行需开启「开发者模式」，注册 .NET Native 布局的清单（`bin\Release\ilc\AppxManifest.xml`，注册 IL 布局会无声崩溃）。改了 `Package.appxmanifest` 必须升版本号，否则注册报 `0x80073CFB`。

## 分发与更新

每个 `win-vX.Y.Z` 发布三样：**签名 MSIX + `.appinstaller` + 公开证书 `.cer`**（见 [Releases](https://github.com/GuitaristRin/Ncrust/releases)）。

- **`.appinstaller` 是主入口**：只有经它安装的包才有自动更新源；直接装 `.msix` 永远不会自动更新。
- 首次安装需先信任自签证书 `.cer`（右键 → 安装证书 → 本地计算机 → 受信任的根证书颁发机构 / 受信任人）。
- 应用内只做「版本检查 + 通知」（查 GitHub Releases API 的 `win-v*`），实际安装交给系统 App Installer —— UWP 无法静默自装。
- 版本号唯一来源是 `Package.appxmanifest` 的 `Identity Version`（发布用 `X.Y.Z.0`）；包身份（`Identity Name` + `Publisher = CN=TakahashiRinta`）永不改变，否则老版本无法升级。
- 各平台版本线独立，最新版以 [`docs/RELEASES.md`](https://github.com/GuitaristRin/Ncrust/blob/master/docs/RELEASES.md) 为准。

## 已知的坑

`windows/AGENTS.md` 末尾维护了 40 余条实测坑（Composition 表达式类型、UI 线程封送、命中测试不认合成变换、`LocalSettings` 大小上限、`.NET Native` 反射、布局循环……），动 Windows 代码前先读它。
