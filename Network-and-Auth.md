# 网络与认证

## 两套 API 风格

- **REST via Retrofit**（`NcmApi`，base `https://music.163.com/`）：搜索（`api/cloudsearch/pc`，类型 1/10/100）、歌曲详情（`api/v3/song/detail`）、歌词（`api/song/lyric`）、专辑详情（`api/v1/album/{id}`）、艺人专辑（`api/artist/albums/{id}`）。
- **eapi via 手写 OkHttp POST**（`PlaylistApi` + `RetrofitClient.eapiPost`）：歌单、推荐、日推、私人 FM、相似歌曲、歌曲 URL、专辑订阅 / 取消、喜欢。
- **weapi**（`RetrofitClient.weapiPost`）：二维码登录（`/api/login/qrcode/unikey`、`/api/login/qrcode/client/login`）与相似歌曲兜底。

## RetrofitClient

| 常量 | 值 |
|---|---|
| `BASE_URL` | `https://music.163.com` |
| `API_URL` | `https://interface.music.163.com`（默认 eapi 主机） |
| `INTERFACE_URL` | `https://interface3.music.163.com`（`useInterface = true` 时的 eapi，即歌曲 URL） |

- `init(context)` 从 `CookieManager` 载入 Cookie；`updateCookie(...)` 替换（登录 / 登出）。
- `eapiPost(path, payload, useInterface)` — `EapiCrypto` 加密，表单 `params=<hex>`，PC UA + Referer + Cookie。
- `eapiPostOfficial(path, payload)` — 模拟官方 iPhone 客户端（`os=iphone`、`appver=8.9.60`、cookie 取 deviceId/osver、随机 `requestId`）；用于 `likeSong`，加密写响应经 `EapiCrypto.decryptResponse` 解密。
- `weapiPost(path, payloadJson, extraCookies)` — 经 `WeapiCrypto` 生成 `params` + `encSecKey`。
- `get(path)` 普通 GET；`postWeblog(url, logsJson)` 表单 POST 用于播放上报。
- Cookie 拦截器注入 `Cookie` / `User-Agent` / `Referer`；`HttpLoggingInterceptor` 仅 `BuildConfig.DEBUG` 启用。

## 加密

### EapiCrypto

- AES key `e82ckenh8dichen8`，`/eapi/` → `/api/` 路径重写。
- 签名 `MD5("nobody" + path + "use" + json + "md5forencrypt")`。
- payload `path + "-36cd479b6b5-" + json + "-36cd479b6b5-" + digest`，AES-128-ECB/PKCS5 → hex。

### WeapiCrypto

- 随机 16 字符 secret；双重 AES-128-CBC/PKCS5，先 preset key `0CoJUm6Qyw8W8jud` 再 secret。
- `encSecKey` = 反转 secret 的原始 RSA（256 hex，无 PKCS#1 padding，非 base64）。

## 认证

`CookieManager` 把原始 Cookie 存在 `ncrust_prefs` 的 `user_cookie`。**已移除手动粘贴 Cookie**（commit `a16e381`），登录方式如下。

### 1. WebView 登录（手机默认 / 平板「通用登录」）

`MainActivity` 内嵌 WebView 打开 `https://music.163.com/#/login`，`onPageFinished` 时读取 Cookie，若含 `MUSIC_U=` 则保存并 `RetrofitClient.updateCookie`，随后触发 `LibraryManager.refreshFromCloud`。

### 2. 二维码登录（宽屏 ≥ 600dp）

`QrLoginDialog`：

1. 经 weapi `/api/login/qrcode/unikey` 获取 `unikey`、`sDeviceId`、`qrurl`（含 `chainId`）。
2. 若服务端未返回图片，用 ZXing 本地生成二维码。
3. 启动 `QrPairServer` 以便手机扫码授权。
4. 每 2 秒轮询 `/api/login/qrcode/client/login`，最多 150 次：`800` 过期 / `802` 已扫码 / `803` 成功（从 `Set-Cookie` 取 Cookie）。

### 3. 手机扫码授权平板（局域网）

`QrAuthorizeScreen`（CameraX + ZXing）扫描平板二维码，提取 unikey，然后把手机的 Cookie 加密传给平板。协议在 `QrPair`：

- **发现**：UDP 广播端口 `47821`，前缀 `NCRUSTPAIR1?`（请求）/ `NCRUSTPAIR1!`（响应）。
- **传输**：TCP 长度前缀负载，AES-128-CBC 加密；key = `SHA-256(unikey)[0:16]`，随机 IV 前置。
- 因明文局域网通信，Manifest 开启 `usesCleartextTraffic="true"`。

Cookie 失效时（`getUserProfile` 返回 `userId == 0`）会自动清除并回到未登录态。

## 端点速查（PlaylistApi）

| 方法 | 端点 | 用途 |
|---|---|---|
| `getCurrentUserId` / `getUserProfile` | `/eapi/w/nuser/account/get` | 账号信息 |
| `getUserPlaylists` | `/eapi/user/playlist` | 用户歌单 |
| `getPlaylistDetail` | `/eapi/v6/playlist/detail` | 歌单详情（补齐缺失曲目） |
| `getDailyRecommendSongs` | `/eapi/v2/discovery/recommend/songs` | 每日推荐 |
| `getRecommendPlaylists` | `/eapi/v1/discovery/recommend/resource` | 推荐歌单 |
| `getTopSongs` | `GET /api/v1/discovery/new/songs` | 新歌速递（普通 GET） |
| `getPersonalFm` | `/eapi/v1/radio/get` | 私人 FM |
| `getSimilarSongs` | `/eapi/v1/discovery/similarSong`（兜底 weapi `/api/discovery/simiSong`） | 相似歌曲 |
| `getLoginQrKey` / `checkLoginQr` | weapi `/api/login/qrcode/*` | 扫码登录 |
| `getLikedPlaylistId` / `getLikedTrackIds` | `/eapi/user/playlist`、`/eapi/v6/playlist/detail` | 我喜欢的音乐（读取按 名称 → `specialType==5` → 任意特殊歌单 三级兜底精确定位；失败抛异常，不用空列表覆盖本地） |
| `likeSong` | **weapi `/api/radio/like`**（`time=3` 试听秒数、`like` 布尔、`noCheckToken`；与官方网页 / 参考实现一致），被 `-460` 风控拦截时回退 eapi official `/eapi/radio/like`（同样 `time=3`） | 喜欢 / 取消（v1.3.2：`time` 曾误传 Unix 时间戳，触发服务端风控先收后回滚，导致「收藏隔天消失」） |
| `getSubscribedAlbums` / `subAlbum` | `/eapi/album/sublist`、`/eapi/album/sub`、`/eapi/album/unsub` | 专辑订阅 |

## 主机清单

| 主机 | 用途 |
|---|---|
| `music.163.com` | REST、weapi、普通 GET、登录页 |
| `interface.music.163.com` | 默认 eapi（读 + official 写） |
| `interface3.music.163.com` | `useInterface = true` 的 eapi（歌曲 URL） |
| `clientlogusf.music.163.com` | webLog 播放上报 |
