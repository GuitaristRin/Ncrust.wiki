# Ncrust Wiki

> **Ncrust** 是一个基于 Jetpack Compose 与 **Kanesumi Design** 的网易云音乐（NetEase Cloud Music）第三方 Android 客户端。
>
> 本 Wiki 与 `master` 分支源码同步，当前对应 **v1.3.0**（`versionCode = 5`）。

## 快速导航

| 页面 | 内容 |
|---|---|
| [快速开始](Getting-Started) | 构建、运行、登录、安装 |
| [功能总览](Features) | 完整功能清单与行为说明 |
| [架构](Architecture) | 入口、MainScreen、包结构、Kanesumi 组合构建 |
| [播放系统](Playback) | 播放服务、音质降级链、无缝播放、上报、队列模式 |
| [网络与认证](Network-and-Auth) | eapi/weapi 加密、端点、登录与扫码配对 |
| [界面与设计](UI-and-Design) | Kanesumi 设计、屏幕、主题、i18n、响应式布局 |
| [数据与缓存](Data-and-Caching) | ContentCache、LibraryManager、SharedPreferences |
| [性能测试](Benchmarking) | Macrobenchmark 三件套与 `run_benchmark.sh` |
| [ncrust-api](ncrust-api) | 独立 Go 反向代理（App 未接入） |
| [参与开发](Contributing) | 提交规范、版本号、发布流程 |
| [常见问题](FAQ) | 已知问题与排障 |

## 这是什么

Ncrust 围绕三个设计优先级构建：

1. **Kanesumi Design** — 直角切割、无曲线、无圆角、信息优先。
2. **GPU 零重组** — 动画由单个 `progress: Float` 经 `graphicsLayer` 驱动，而非状态驱动的重组。
3. **三层图层架构** — 主页面 / 播放卡 / 导航栏是相互独立的 composable 层，手势转场互不干扰。

## 重要声明

> 本项目仅供学习交流使用，请勿用于任何违法违规用途。
>
> 使用本工具产生的一切后果由用户自行承担。
>
> 请尊重版权，支持正版音乐。

## 仓库结构

```
Ncrust/
├── app/                  # Android 应用（Kotlin + Jetpack Compose）
├── benchmark/            # Macrobenchmark：冷启动 / 滚动 / 播放器展开
├── ncrust-api/           # 独立 Go 反向代理（实验性，App 未接入）
├── settings.gradle.kts   # :app、:benchmark + Kanesumi 组合构建
└── AGENTS.md             # 面向 coding agent 的完整工程指南
```

- 版本：`app/build.gradle.kts` 的 `versionName` / `versionCode`。
- 最新发布：**v1.3.0**（2026-09-10）。
- 许可：MIT（Kanesumi 库为 Apache-2.0）。
