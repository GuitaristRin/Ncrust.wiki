# ncrust-api（独立 Go 反向代理）

`ncrust-api/` 是一个自包含的 Go 1.21 服务（仅标准库），对网易云做反向代理，内置 eapi 加密与 TTL 缓存。

> **重要：Android 应用从不调用它。** App 直接访问 `music.163.com` / `interface*.music.163.com`，并自带 `EapiCrypto` / `WeapiCrypto`。此目录是一次性提交、包含一个 9.75 MB 已编译二进制的遗留 / 未来脚手架，不属于运行时。

## 文件

| 文件 | 说明 |
|---|---|
| `main.go` | 入口，读取 `NCM_BASE_URL` / `API_TOKEN` / `PORT` |
| `handlers.go` | 路由与处理器 |
| `proxy.go` | 上游 HTTP 转发（eapiPost / formPost / apiGet） |
| `cache.go` | 内存 TTL 缓存（`sync.RWMutex`，5 分钟后台清理） |
| `crypto.go` | eapi AES-128-ECB 加密（与 App 的 `EapiCrypto` 对应） |
| `go.mod` | `module ncrust-api`，`go 1.21` |
| `ncrust-api` | 已提交的 9.75 MB x86-64 ELF 二进制 |

无 Dockerfile、无 README、无 CI。

## 路由

| 路由 | 上游 |
|---|---|
| `/api/search` | `/api/cloudsearch/pc` |
| `/api/song/url` | eapi `/eapi/song/enhance/player/url/v1` |
| `/api/song/detail` | `/api/v3/song/detail`（缓存 1h） |
| `/api/lyric` | `/api/song/lyric`（缓存 24h） |
| `/api/album` | `/api/v1/album/{id}`（缓存 30m） |
| `/api/artist/albums` | eapi `/eapi/artist/albums`（缓存 30m） |
| `/api/artist` | eapi `/eapi/v1/artist/detail`（缓存 30m） |
| `/api/playlist/detail` | eapi `/eapi/v6/playlist/detail` |
| `/api/user/playlist` | eapi `/eapi/user/playlist` |
| `/api/user/account` | eapi `/eapi/w/nuser/account/get`（按 cookie 前缀缓存 5m） |
| `/api/user/detail` | `/api/v1/user/detail/{uid}` |
| `/api/recommend/resource` | eapi `/eapi/v1/discovery/recommend/resource` |
| `/api/recommend/songs` | eapi `/eapi/v3/discovery/recommend/songs` |
| `/api/personal_fm` | eapi `/eapi/v1/radio/get` |
| `/api/fm_trash` | eapi `/eapi/radio/trash/add`（仅 POST） |
| `/api/personalized` | `/api/personalized`（缓存 30m） |
| `/api/top/song` | `/api/v1/discovery/new/songs` |

## 鉴权

设置 `API_TOKEN` 后，接受 `X-Api-Token` 头或 `Authorization: Bearer <token>`，不匹配返回 403。

## 构建 / 运行

```bash
cd ncrust-api
go build -o ncrust-api .
PORT=8080 API_TOKEN=your-token ./ncrust-api
```

上游 301（未登录）会被转成 HTTP 401 `{"code":401,"msg":"not logged in"}`。
