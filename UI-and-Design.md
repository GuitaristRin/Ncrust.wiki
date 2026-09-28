# 界面与设计

> 本页描述 **Android** 端界面；Windows 端的界面与交互（NavigationView 外壳、Groove 传输栏、Composition 播放器层）见 [Windows 客户端](Windows)。

## Kanesumi Design

- 直角切割、无曲线、无圆角、信息优先。
- 无弹簧 / 回弹；缓动用 `tween + CubicBezierEasing`（受控减速）。
- 封面始终铺满整屏宽度（`fillMaxWidth().aspectRatio(1f)`，大图模式 scale 1.0）。
- `Metro*` 是代码 / 组件名，保留不改；新文档写「Kanesumi Design / Kanesumi 风格」，缓动族写「UWP 缓动」（`UwpEasing`）。

共享 UI 组件与动画词汇位于外部 [Kanesumi](https://github.com/GuitaristRin/Kanesumi-sec-a) 库，App 内已无 `material3`。

## 屏幕

| 文件 | 类型 | 路由 / Tab |
|---|---|---|
| `HomeScreen.kt` | Tab 0 | 不在 NavGraph |
| `LibraryScreen.kt` | Tab 1（默认） | 不在 NavGraph |
| `SearchScreen.kt` | Tab 2 | 不在 NavGraph |
| `UserScreen.kt` | Tab 3 | 不在 NavGraph |
| `AlbumDetailScreen.kt` | 详情 | `album/{albumId}` |
| `ArtistDetailScreen.kt` | 详情 | `artist/{artistId}` |
| `PlaylistDetailScreen.kt` | 详情 | `playlist/{playlistId}/{playlistName}/{playlistCoverUrl}` |
| `SongDetailScreen.kt` | 详情 | `song/{songId}`（已注册但不可达） |
| `AboutScreen.kt` | 浮层 | `showAbout` 布尔 |
| `SplashScreen.kt` | 浮层 | `showSplash` 布尔 |

- **首页**：`LazyVerticalGrid` + 三个分区（每日推荐 / 推荐歌单 / 新歌速递），无 TopAppBar，使用 34sp 页面标题。
- **搜索**：`BasicTextField`（去饱和底色）+ 三态 Crossfade（历史 / 结果 / 空）+ `MetroTabRow` 三标签。
- **曲库**：三标签（收藏单曲 / 收藏专辑 / 收藏歌单），方向感知 `AnimatedContent`（滑入 1/16 屏宽，200 ms）。
- **用户页**：音质（Wi-Fi / 移动）、播放（无缝、歌词翻译）、外观（模式 / 主题色 / 语言）、后台运行、存储与缓存、关于。

## 导航

- 底部导航 4 项：首页 / 曲库 / 搜索 / 我的（顺序：Home、Library、Search、User），默认选中曲库（索引 1）。
- 宽屏（`windowWidthDp >= 600`）用 200dp `MetroSidebar` 取代底部导航，内容列加 `padding(start = 200.dp)`。
- 详情页为上层不透明覆盖，主 Tab 屏 always-mount，返回时无 remount 卡顿。

## 主题

- **6 种主题色**（`themeColorPresets`）：云杉 `#1DB954`、钴蓝 `#3B82F6`、绯红 `#EF4444`、琥珀 `#F59E0B`、堇紫 `#8B5CF6`、素白 `#FFFFFF`。
- **3 种模式**（`ThemeMode`）：`SYSTEM`、`DARK`、`LIGHT`。深色底为 OLED 黑 `#000000`，浅色底为暖白 `#F6F2E9`。
- `NcrustTheme(primaryColor, isDark)` 派生 `NcrustColors`；`toMetroColors(isDark)` 桥接到 Kanesumi `MetroColors`，使 `Ncrust*` 与 `Metro*` 组件视觉一致。
- 持久化于 `ncrust_settings`：`theme_color_index`（默认 0）、`theme_mode`（默认 SYSTEM）。

## 国际化（i18n）

运行时 i18n（非 Android 资源字符串），位于 `ui/i18n/`：

- `Strings.kt` — 单个 data class，含约 165 个字符串属性（部分是 lambda，如 `trackCount: (Int) -> String`）。
- 每个 locale 一个文件，定义顶层 `Strings(...)` 值。
- `LanguageManager.kt` — `languagePresets`、`LocalStrings`（默认 `zhCN`）、SharedPreferences 助手。

**8 种语言**：`zh-CN` 简体中文、`zh-TW` 繁體中文、`en-US` English、`ja-JP` 日本語、`ja-MY` 万葉仮名、`ko-KP` 조선어、`de-DE` Deutsch、`ru-RU` Русский。（旧 `en-UK` 映射到 `en`。）

新增语言：创建 `xx_XX.kt` 的 `Strings(...)` 并在 `languagePresets` 注册。新增字符串：在 `Strings.kt` 与**每个** locale 文件都添加。composable 用 `val s = LocalStrings.current` 读取，禁止硬编码 UI 文案。

## 响应式布局

- `ResponsiveContent`：`< 600dp` → 居中 `widthIn(max = 360.dp)`；`>= 600dp` 且传 `maxWidth` → 按该宽度居中；未传 → 填满并加 24dp 水平内边距。
- `BottomOverlayInsetDp`：窄屏 **144dp**（80 导航 + 56 迷你条 + 8 缓冲）/ 宽屏 **64dp**（56 + 8）。
- 所有可滚动内容必须用它作为 `contentPadding`；**禁止**在列表末尾追加手工 `Spacer`。

## 系统栏补偿

`collapsedOffsetY = contentHeightPx - sysNavPx - navBarHeightPx(56/0) - miniBarHeightPx(56) - sysStatusPx`。

- `sysStatusPx` 抵消 `PlayerCard` 内部对迷你条 overlay 施加的 `.statusBarsPadding()`。
- **车机（AAOS）例外**：CarSystemUI 不下发 WindowInsets，`UI_MODE_TYPE_CAR` 时内容高度取根布局实测 `rootHeightPx`，而非 `screenHeightDp`；手机 / 平板保持 `screenHeightDp`，避免车机改动外溢。

## 动画

播放卡由单个 `progress: Animatable<Float>` 驱动，所有视觉属性只在 `graphicsLayer {}` 内计算 —— **绝不使用 `animateFloatAsState`**。这是 GPU 零重组模式的核心。

非播放卡的动画统一使用 Kanesumi `sokuou` 预设（`SokuouTweens.CoverFade`、`SokuouPresets.*`、`mapRange` / `mapRangeClamped`），而非临时 `tween(...)`。
