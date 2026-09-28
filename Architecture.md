# 架构

> 本页描述 **Android** 端（`app/`）架构。仓库是 monorepo：`windows/` 见 [Windows 客户端](Windows)，跨平台协作规则与夹具见 [跨平台规格](Spec)；协议或业务行为变更**先改 `spec/`，再改各端实现**。

## 设计优先级

1. **Kanesumi Design** — 直角切割、无曲线、无圆角、信息优先。
2. **GPU 零重组** — 动画由单个 `progress: Float` 经 `graphicsLayer` 驱动，而非状态驱动的重组。
3. **三层图层架构** — 主页面 / 播放卡 / 导航栏是相互独立的 composable 层，手势转场互不干扰。

## 入口与编排

`MainActivity.kt` 是精简入口（Activity 类约 130 行），同文件内还有 `MainScreen()` composable。

`MainActivity` 负责：

- 方向策略：手机（`smallestScreenWidthDp < 600dp`）锁竖屏，大屏（平板 / 折叠展开 / 车机）放开；在 `onConfigurationChanged` 重跑；
- API 33+ 请求 `POST_NOTIFICATIONS`；
- 调用 `RetrofitClient.init(this)` 与 `AppWarmup.start(this)`；
- 构建主题栈：`LocalStrings` + `metroViewConfiguration` → `NcrustTheme` → `MetroTheme` → `MainScreen` + `SplashScreen` + 首次启动电池优化提示。

`MainScreen()` 负责全部应用级编排：底部导航 / 宽屏 Sidebar、驱动播放卡的 `progress: Animatable<Float>`、播放队列、5 种播放模式、全局歌曲菜单、剪贴板链接处理、关于页与 WebView 登录浮层。

文件作用域还有：`formatDuration(ms)` 与 `object QueueModes { CYCLE=0, SINGLE=1, SHUFFLE=2, LINE=3, INFINITY=4 }`。

## 包结构

`com.takahashirinta.ncrust/`：

| 包 | 职责 |
|---|---|
| `network/` | Retrofit 接口（`NcmApi`）、eapi/weapi 端点（`PlaylistApi`）、`RetrofitClient` 网关、`CoverUrls`、响应模型 |
| `network/crypto/` | `EapiCrypto`（AES-128-ECB + MD5 签名）、`WeapiCrypto`（双 AES-CBC + RSA） |
| `player/` | `PlaybackService`（MediaLibraryService + ExoPlayer）、`PlaybackStateManager`、`SongUrlFetcher`、`PlayReporter` |
| `auth/` | `CookieManager`、`QrPair` / `QrPairClient` / `QrPairServer`（局域网扫码） |
| `library/` | `LibraryManager`（云端收藏）、`SearchHistoryManager` |
| `cache/` | `ContentCache` — 内存网络快照（首页 + LRU 详情 + 用户资料） |
| `lyric/` | `LrcParser`、`LyricsCache`（200 条持久缓存） |
| `warmup/` | `AppWarmup` — 冷启动预热单例 |
| `power/` | `BackgroundActivity` — 电池优化白名单 |
| `ui/navigation/` | `NavRoutes` + `MainNavGraph` |
| `ui/player/` | `PlayerCardOverlay`、`PlayerCard`、`FullPlayerControls`、`LyricsView`、`QueueView`、`SlimProgressBar` |
| `ui/screen/` | 每屏一文件（Home、Search、Library、User、Album/Artist/Playlist/Song 详情、About、Splash） |
| `ui/viewmodel/` | `PlayerViewModel`、`SearchViewModel`、`SongViewModel` |
| `ui/components/` | `SongCard`、`DetailScaffold`、`SongMenuSheet`、`PlayAllDialog`、`QrLoginDialog`、`QrScannerScreen`、`ArtistSearchItem`、`BackgroundActivityDialog` |
| `ui/theme/` | `NcrustColors`、`NcrustTypography`、`ThemeManager`、`ThemeColorSelector`、`MarkdownText` |
| `ui/i18n/` | `Strings` 数据类 + 8 个语言文件 + `LanguageManager` |
| `ui/ResponsiveContent.kt` | 360dp（手机）/ 可配置（宽屏）居中容器 |
| `ui/BottomOverlayInset.kt` | `BottomOverlayInsetDp`（144dp 窄 / 64dp 宽） |

## Kanesumi 外部库

App 的共享 UI 组件与动画词汇已迁移到外部 `Kanesumi-sec-a`（Apache-2.0），通过组合构建接入：

- `kanesumi-core` — `MetroTheme` / `MetroColors` / `MetroTypography`、`MetroText` / `MetroIcon`、`MetroInsets`、`MetroIndication`
- `kanesumi-anim` — `sokuou`：`UwpEasing`、`SokuouPresets` / `SokuouTweens`、`sokuouSpring`、`MetroFling` / `MetroScroll`、`metroViewConfiguration`
- `kanesumi-controls` — `MetroSurface`、`MetroButton`、`MetroTabRow`、`MetroSwitch`、`MetroIconButton`、`MetroDropdownMenu`、`MetroBottomSheet`、`MetroLyricsPanel`、`MetroDialog`…
- `kanesumi-structure` — `MetroShell`、`MetroAppBar`、`MetroDetailScaffold`、`MetroTopScrim`、`MetroBottomNav`、`MetroSidebar`

> **App 内已无 `androidx.compose.material3` 依赖**，也没有任何 `material3` 引用。仅保留 `androidx.compose.material:material-icons-extended`（纯图标）。原仓库内 `ui/anim/sokuou/` 目录已不存在。

编辑 UI 时优先使用 Kanesumi 组件与预设。**不要批量重构播放卡里手工调过的动画** —— 它们是承重结构。

## 播放卡组件树

- **`PlayerCardOverlay`** — 通过 `graphicsLayer { translationY = collapsedOffsetY + (0 - collapsedOffsetY) * progress.value }` 定位卡片。薄封装，无动画逻辑。
- **`PlayerCard`** — 手势（垂直拖拽，25% 吸附阈值）、封面动画、迷你栏、歌词 / 队列切换、宽屏两栏。持有 `lyricAnimProgress`（0 大封面 → 1 小封面）、`queueSlideProgress`（0 歌词 → 1 队列）与 `wideSplit`。`StableCover` 在切歌时保持上一张封面（`COVER_HOLD_MS = 400L`）。所有动画值都在 `graphicsLayer` 内读取。
- **`FullPlayerControls`** — 传输按钮、可拖动进度条、位置 / 时长 / 音质叶子 composable（各自订阅 StateFlow）、歌词 / 队列 / 曲库开关，含 `compact` / `landscape` 变体。
- **`LyricsView`** — 包装 Kanesumi `MetroLyricsPanel`；黄金分割定位、5 秒手动滚动暂停、点击跳转、双语 `tlyric` 合并。
- **`QueueView`** — 三区队列，仅待播区可拖拽重排，INFINITY 占位，打开时自动居中当前曲。
- **`SlimProgressBar`** — Canvas 绘制、40dp 触控的进度条，缓冲时懒启动脉冲动画。

`progress: Animatable<Float>`（0 = 迷你，1 = 全屏）由 `MainScreen` 持有，经 `PlayerCardOverlay` → `PlayerCard` 传递。展开 / 收起：400 ms `CubicBezierEasing(0.2, 0, 0, 1)` / 260 ms `FastOutSlowInEasing`。

## 导航

`NavRoutes`：`home`、`album/{albumId}`、`artist/{artistId}`、`playlist/{playlistId}/{playlistName}/{playlistCoverUrl}`、`song/{songId}`。

- `HOME` 在 `MainNavGraph` 中渲染为空占位，真正的四个 Tab 屏由 `MainScreen` 自己的 `when(selectedTab)` 绘制。
- 所有转场动画被禁用（硬切），避免整屏合成开销。
- `song/{songId}` 已注册但**无可达路径** —— 剪贴板单曲链接直接载入播放器。

## 状态管理

无 DI 框架，单例即服务定位器：`RetrofitClient`、`CookieManager`、`LibraryManager`、`PlaybackStateManager`、`ContentCache`、`ThemeManager`、`LanguageManager`（经 `LocalStrings`）。无 Room，全部持久化为 SharedPreferences + Gson。

详见 [数据与缓存](Data-and-Caching)。
