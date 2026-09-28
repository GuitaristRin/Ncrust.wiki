# 数据与缓存

## ContentCache（内存，不持久化）

`cache/ContentCache.kt` 是进程级内存快照，用于消除「空屏 → spinner → 跳变」：

- **首页**：`homeDailySongs`、`homeRecommendPlaylists`、`homeNewSongs`；`homeWarmedUpAt` 提供 15 秒新鲜度窗口（`isHomeFresh()`）。
- **详情（各 LRU-32）**：`getAlbum` / `putAlbum`、`getPlaylistSongs` / `putPlaylistSongs`、`getArtistAlbums` / `putArtistAlbums`。
- **用户资料**：`userProfile`。
- `clearAll()` 在 `onTrimMemory` / `onLowMemory` / 手动清缓存时调用。

### 加载模式

任何网络屏幕：

1. 以 `ContentCache.getX(id)` 作为初始状态。
2. 命中则立即渲染，不显示 loader。
3. 无论是否命中，都在后台刷新并写回。
4. `LazyColumn` 按 key diff。
5. loading ↔ content 用 `Crossfade(animationSpec = SokuouTweens.CoverFade)`，**绝不** `if (isLoading) return Loader()`。

`DetailScaffold` 接收 `hasCachedContent: Boolean`，为 `true` 时即使 `isLoading` 也抑制 loader。详情页传 `hasCachedContent = (data != null)`。

## LibraryManager（持久化 + 云端同步）

`library/LibraryManager.kt`，SharedPreferences 文件 `ncrust_library`，键 `saved_songs` / `saved_albums` / `liked_ids`，Gson 序列化。磁盘写入去抖 300 ms。

- 收藏单曲对应网易「我喜欢的音乐」（`getLikedTrackIds` + `getSongsByIds`，每批 50 懒加载）。目标歌单按 名称 → `specialType==5` → 任意特殊歌单 三级兜底精确命中；**读取失败抛异常**，不用空列表覆盖本地。
- 收藏专辑来自 `getSubscribedAlbums`；订阅 / 取消走 `subAlbum`。
- 本地乐观更新，随后异步写云端（`likeSong` / `subAlbum`）。
- **待同步 overlay**：本地维护 `pendingLikes` / `pendingUnlikes` 并失败重试；云端读取失败时保留本地，一次网络抖动不会整库清空。
- `refreshFromCloud(context)` 需登录 Cookie，分别刷新单曲与专辑。

## SearchHistoryManager（纯本地）

SharedPreferences 文件 `search_history`，键 `songs` / `albums` / `artists`。

- 每类最多 **10** 条，TTL **14 天**。
- 类型码 `TYPE_SONG = 1`、`TYPE_ALBUM = 10`、`TYPE_ARTIST = 100`。
- 按 id 去重、前置插入、超时惰性清理。

## LyricsCache

SharedPreferences 文件 `ncrust_lyrics_cache`，键 `entries`，Gson `songId -> CachedLyrics(lrc, tlyric, timestamp)`。

- 最多 **200** 条，超出时按 `timestamp` 淘汰最旧。
- 仅缓存权威结果（`code == 200`，含空字符串表示「无歌词」）；失败不缓存，以便重试。

## AppWarmup（冷启动预热）

`warmup/AppWarmup.kt`，`ready: StateFlow<Boolean>`，`Dispatchers.IO`，超时 3000 ms：

1. 预触碰全部 SharedPreferences 文件（`ncrust_prefs`、`ncrust_settings`、`ncrust_library`、`ncrust_playback_state`、`ncrust_lyrics_cache`、`search_history`）。
2. 启动 `LibraryManager.preload`。
3. 并发拉取日推 / 推荐歌单 / 新歌并写入 `ContentCache`，标记 `markHomeWarmed()`。
4. 通过 Coil 预取各分区封面（`CoverUrls.small`，`chunked(4)` 限并发）。
5. 若存在 Cookie，在关键路径之外刷新云端收藏。
6. 最后置 `ready = true`，`SplashScreen` 订阅它做淡出（并有最小停留时间）。

## SharedPreferences 文件总览

| 文件 | 归属 | 内容 |
|---|---|---|
| `ncrust_prefs` | `CookieManager` | `user_cookie` |
| `ncrust_settings` | `ThemeManager`、`LanguageManager`、`PlayerViewModel`、`UserScreen`、`MainActivity` | 主题色索引 / 模式、语言、音质、无缝、歌词翻译、`battery_prompt_done` |
| `ncrust_library` | `LibraryManager` | `saved_songs`、`saved_albums`、`liked_ids` |
| `ncrust_playback_state` | `PlaybackStateManager` | `session`（PlaybackSession 原子块：队列 + 索引 + 模式 + FM + 乱序序列）+ 最后一首单曲元数据 |
| `ncrust_lyrics_cache` | `LyricsCache` | `entries`（≤ 200） |
| `search_history` | `SearchHistoryManager` | `songs`、`albums`、`artists`（各 ≤ 10，14 天） |

## NcrustApplication

- 实现 Coil `ImageLoaderFactory`：内存缓存按总 RAM 取 16 / 24 / 32 MB，磁盘缓存 100 MB（`cacheDir/image_cache`）。
- `onTrimMemory` / `onLowMemory` 时清理 `ContentCache` 与 Coil 内存缓存。
- `RetrofitClient.init` 与 `AppWarmup.start` **不在此调用**，而在 `MainActivity.onCreate`。

## 状态管理原则

无 DI 框架，单例即服务定位器。无 Room，全部持久化为 SharedPreferences + Gson。`ContentCache` 不持久化，`LibraryManager` 才是持久化层。
