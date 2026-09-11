# 播放系统

## PlaybackService

`player/PlaybackService.kt` 是一个 **`MediaLibraryService`**（media3），而非普通 `MediaSessionService`。它持有：

- **ExoPlayer**：音频焦点（`handleAudioFocus = true`）、`setHandleAudioBecomingNoisy(true)`、`WAKE_MODE_NETWORK`、`DefaultLoadControl(30_000, 60_000, 2_500, 15_000)`（最小缓冲 30 s / 最大 60 s / 起播 2.5 s / 重缓冲后 15 s）。**没有磁盘媒体缓存**。
- **media3 `MediaLibrarySession`**：Android Auto / Automotive 浏览树，`song:<id>` 经 `SongUrlFetcher` 解析。
- **legacy `MediaSessionCompat`**：通知 / 锁屏控制。
- **前台 MediaStyle 通知**：渠道 `ncrust_playback`，主色调着色，封面 bitmap，通知 id = 1。
- **2 Hz 进度 ticker**：`delay(500)`。
- **错误上报**：`onPlayerError` 与 `onAudioSinkError` 都会调用静态 `onPlaybackError(songId)`。

## 音质降级链（SongUrlFetcher）

`SongUrlFetcher.fetch(songId, level)` 从所选音质开始，逐级下降：

```
dolby    -> dolby, hires, lossless, exhigh, higher, standard
jyeffect -> jyeffect, lossless, exhigh, higher, standard
hires    -> hires, lossless, exhigh, higher, standard
lossless -> lossless, exhigh, higher, standard
exhigh   -> exhigh, higher, standard
higher   -> higher, standard
standard -> standard
```

请求发往 `interface3.music.163.com/eapi/song/enhance/player/url/v1`（`useInterface = true`）。payload 含 `ids`、`level`、`header`（`os=pc`、`deviceId="pyncm!"`、随机 `requestId`）与 `encodeType`（`dolby` 为 `mp4`，其余为 `flac`）。

- **FLAC 解码门控**：`FLAC_TIERS = {lossless, hires, jyeffect}`；设备无 MediaCodec `audio/flac` 解码器（API < 27 或精简 ROM）时跳过这些档位。
- **绝不使用坏回退**：所有档位失败返回 `null`，调用方跳过该曲。**禁止**回退到 `.../song/media/outer/url?id=X.mp3`（会 302 → 404 HTML，导致无限缓冲）。

### 运行时降档

`PlayerViewModel.handlePlaybackError` 在 `qualityRetryLadder`（反序）上降一档重试同一首歌：

- 去重：键 `"${songId}@$level"`，同一键 3 秒内忽略。
- 未知档位（如 `sky` / `jymaster`）→ 落到 `lossless`。
- 已是 `standard` → 触发 `onUnplayableCallback`，跳到下一首。

### 预加载缓存

`PreloadCacheEntry(url, actualLevel, requestedLevel, timestamp)`：

- TTL = **5 分钟**。
- 命中要求 `requestedLevel == 当前所选音质` 且未过期 —— 防止降档重试复用一个已经失败的高档 URL。
- 无缝预加载窗口 = **60 秒**（`PRELOAD_THRESHOLD_MS`）。部分旧注释写作「20 秒」，以代码为准。

## 音质档位

| 索引 | 显示（zh） | API level |
|---|---|---|
| 0 | 压缩 | `standard` |
| 1 | 较好 | `higher` |
| 2 | 更好 | `exhigh` |
| 3 | 无损 | `lossless` |
| 4 | 高解析 | `hires` |
| 5 | 高清环绕声 | `jyeffect` |
| 6 | 杜比全景声 | `dolby` |

默认：Wi-Fi = 3（无损），移动数据 = 1（较好）。偏好存于 `ncrust_settings`，全屏播放页显示当前音质徽章。

## 无缝播放（gapless）

分三层协作：

1. **触发** — `PlayerViewModel` 在当前曲进入最后 60 秒时置 `needsPreload = true`；`MainScreen` 按播放模式选出下一首并调用 `preloadNextSong(...)`。
2. **取 URL 并入队** — `preloadNextSong` 取 URL（带 TTL 缓存）后发送 `action="preload_next"` intent。
3. **ExoPlayer 衔接** — `preload_next` 调 `player.addMediaItem(...)`；自动切换时 `onMediaItemTransition`（`REASON_AUTO`）应用预置元数据、`removeMediaItem(0)` 并回调 `onSongTransitioned`。

`LINE` 模式队尾不预载；`CYCLE` 回绕到索引 0；`INFINITY` 在队尾提前调用 `launchInfinity()`。

## 播放队列与模式

所有队列操作在 `MainScreen`（不在 `PlayerViewModel`）：`replaceQueueAndPlay`、`playSongItem`、`insertNext`、`appendToQueue`、`insertAllNext`、`appendAllToQueue`、`removeFromQueue`、`moveInQueue`、`playFromQueue`、`playNext`、`playPrevious`、`generateShuffledIndices`、`launchInfinity`、`startFm`。

> **关键不变量**：`playbackQueue[currentQueueIndex]` 必须始终等于当前播放的歌曲。去重时先记录当前歌 id，过滤后重新定位索引 —— 朴素的 `.filter` 可能删掉更早的重复项，导致索引错位。每次变更都调用 `PlaybackStateManager.saveQueue(...)`；SHUFFLE 模式下的任何变更都会重生成乱序索引。

| 模式 | 值 | 行为 |
|---|---|---|
| `CYCLE` | 0 | 顺序循环，队尾回到队首 |
| `SINGLE` | 1 | 单曲循环 |
| `SHUFFLE` | 2 | 乱序，一轮播完后生成全新序列 |
| `LINE` | 3 | 顺序线性，队尾停止 |
| `INFINITY` | 4 | FM 电台 / 相似歌曲无限续播 |

`launchInfinity()` 从队尾追加：FM 模式用 `getPersonalFm`，否则用 `getSimilarSongs(seed)`，兜底 `getDailyRecommendSongs`；按 id 去重并有 in-flight 防重入。

## 播放上报（webLog）

`PlayReporter` 复刻官方 web 播放器的 `webLog`，让本地收听计入网易推荐与听歌指数。

- 触发：自然播完 **或** 进度 ≥ 80%。
- 端点：`POST https://clientlogusf.music.163.com/api/feedback/weblog?csrf_token=<csrf>`
- 表单：`logs=JSON([{action:"play", json:{type:"song", wifi:0|1, download:0, id, time, end:"playend", mainsite:"1", mainsiteWeb:"1"}}])`
- **无 eapi/weapi 加密**；在 `ncrust-weblog` 线程上 fire-and-forget，按歌曲去重，绝不阻塞播放。

## 状态持久化

`PlaybackStateManager` 使用 `ncrust_playback_state`：

| 键 | 内容 |
|---|---|
| `song_id` / `song_name` / `song_artist` / `song_artwork` | 最后一首元数据 |
| `is_playing` / `has_state` | 播放状态标记 |
| `queue` / `queue_index` | Gson 序列化的队列与当前索引 |

队列写入去抖 200 ms，Gson 序列化在 `Dispatchers.Default`、写盘在 `Dispatchers.IO`。

## 车机

- Manifest：`foregroundServiceType="mediaPlayback"`、`exported="true"`，intent-filter 含 `androidx.media3.session.MediaSessionService` 与 `android.media.browse.MediaBrowserService`，服务 meta-data `androidx.car.app.launchable=true`；应用 meta-data `com.google.android.gms.car.application` → `@xml/automotive_app_desc`。
- 浏览树：根 → 每日推荐（`getDailyRecommendSongs`）/ 私人 FM（`getPersonalFm`）/ 我喜欢的音乐（`LibraryManager.getSavedSongs`）。
- `currentQualityLevel()` 读取 `wifi_quality`（默认 3）映射到 7 级字符串。
