# 常见问题

## 构建

**`Could not find io.github.takahashirinta:kanesumi-controls`**
`Kanesumi-sec-a` 未与本仓库同级。`settings.gradle.kts` 通过 `includeBuild("../Kanesumi-sec-a")` 接入，必须克隆到同级目录：

```
projects/
├── Ncrust/
└── Kanesumi-sec-a/
```

## 登录

**登录后收藏不同步**
确认 Cookie 含 `MUSIC_U`。Cookie 失效时 App 会自动清除并回到未登录态；重新登录即可。

**平板扫码后手机没有反应**
手机与平板需在同一局域网；UDP 广播端口 `47821` 不能被路由器隔离（AP 隔离 / 访客网络会阻断）。可用平板上的「通用登录」WebView 兜底。

**找不到手动粘贴 Cookie 的入口**
已移除（commit `a16e381`）。请使用浏览器登录或扫码。

## 播放

**进度在走但没有声音**
通常是高码率 FLAC 解码失败。App 会自动降档重试；若持续发生，请在用户页把音质调低（例如「更好」或「较好」）。

**切歌有短暂等待**
无缝播放依赖提前 60 秒预取 URL。短歌或提前手动切歌时可能来不及预取，需等待一次网络请求。

**某些歌直接跳过**
这些歌在所选音质及所有降级档位都拿不到可播放 URL（版权 / VIP 限制）。App 不会回退到坏链接，直接跳过。

## 界面

**宽屏没有底部导航**
宽屏（≥ 600dp）使用左侧 200dp Sidebar 取代底部导航，属预期行为。

**底部列表最后一项被迷你条遮住**
所有可滚动内容应使用 `BottomOverlayInsetDp`（窄屏 144dp / 宽屏 64dp）作为 `contentPadding`。

## Windows 安装

**装 `.msix` 提示不受信任 / 证书无效**
首次安装需先信任随附的自签证书 `Ncrust.cer`：右键 → 安装证书 → 本地计算机 → 受信任的根证书颁发机构（或「受信任人」），再装包。

**装了 `.msix` 后一直没有更新**
直接装 `.msix` 的包没有更新源，永远不会自动更新。改用 Release 里的 **`Ncrust.appinstaller`** 安装，系统 App Installer 会按它自动拉新版本（应用内也会做版本检查并提示）。

**登录窗口空白 / 打不开**
Windows 端登录依赖 [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)，确认已安装。

**升级时报 `0x80073CFB`**
同版本号但内容不同的包冲突，卸载重装可绕过（会清掉 LocalSettings：登录态、音量、均衡器设置）。正常发布不会遇到。

## 已知问题

| 问题 | 状态 |
|---|---|
| 艺人「热门单曲」实为搜索过滤结果，非真实排行 | 🔧 |
| 日推接口使用 eapi 替代 weapi，长期可能失效 | ⚠️ |
| WebView 提取 Cookie 偶有失败 | ⚠️ |
| 部分注释写「最后 20 秒预加载」/「4 Hz 进度」，实际为 60 秒 / 2 Hz | 📝 |
| `SongDetailScreen` / `song/{songId}` 已注册但不可达 | 📝 |
| `ncrust-api/` 未被 App 使用 | 📝 |

## 安全说明

- App 直接与网易云通信，无中间服务器。
- 局域网扫码授权使用明文 UDP/TCP（`usesCleartextTraffic="true"`），因此仅在可信局域网使用。
- Android 端 Cookie 存于应用私有 SharedPreferences，不加密；Windows 端 Cookie 存 `PasswordVault`。
