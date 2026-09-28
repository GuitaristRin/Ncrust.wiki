# Ncrust Wiki

> **Ncrust** 是基于 **Kanesumi Design** 的网易云音乐（NetEase Cloud Music）第三方**跨平台**客户端：Android（Kotlin + Jetpack Compose + Media3）与 Windows（C# + UWP + WinUI 2），协议与行为由共享的 [`spec/`](Spec) 规格约束。
>
> 本 Wiki 与 `master` 分支源码同步，当前对应 **Android v1.3.2**（`versionCode = 7`）与 **Windows 1.0.0**。

## 快速导航

| 页面 | 内容 |
|---|---|
| [快速开始](Getting-Started) | 构建、运行、登录、安装（两端） |
| [功能总览](Features) | 完整功能清单与行为说明（Android） |
| [Windows 客户端](Windows) | `windows/`：架构、播放、界面、构建、分发与更新 |
| [跨平台规格](Spec) | `spec/`：共享规格与测试夹具，跨端协作规则 |
| [架构](Architecture) | Android：入口、MainScreen、包结构、Kanesumi 组合构建 |
| [播放系统](Playback) | 播放服务、音质降级链、无缝播放、上报、队列模式 |
| [网络与认证](Network-and-Auth) | eapi/weapi 加密、端点、登录与扫码配对 |
| [界面与设计](UI-and-Design) | Kanesumi 设计、屏幕、主题、i18n、响应式布局 |
| [数据与缓存](Data-and-Caching) | ContentCache、LibraryManager、SharedPreferences |
| [性能测试](Benchmarking) | Macrobenchmark 三件套与 `run_benchmark.sh` |
| [ncrust-api](ncrust-api) | 独立 Go 反向代理（App 未接入） |
| [参与开发](Contributing) | 提交规范、版本号、发布流程（monorepo 多平台） |
| [常见问题](FAQ) | 已知问题与排障（含 Windows 安装） |

## 这是什么

Ncrust 围绕三个设计优先级构建：

1. **Kanesumi Design** — 直角切割、无曲线、无圆角、信息优先。
2. **GPU 零重组** — 动画由单个 `progress: Float` 驱动（Android 经 `graphicsLayer`，Windows 经 `Windows.UI.Composition` 表达式动画），而非状态驱动的重组。
3. **三层图层架构** — 主页面 / 播放卡 / 导航栏是相互独立的图层，手势转场互不干扰。

## 重要声明

> 本项目仅供学习交流使用，请勿用于任何违法违规用途。
>
> 使用本工具产生的一切后果由用户自行承担。
>
> 请尊重版权，支持正版音乐。

## 仓库结构（monorepo）

```
Ncrust/
├── app/                  # Android 应用（Kotlin + Jetpack Compose）
├── windows/              # Windows 客户端（C# + UWP + WinUI 2）—— 见 windows/AGENTS.md
├── spec/                 # 跨平台标准答案：API 文档、测试夹具、设计 token —— 见 spec/README.md
├── benchmark/            # Macrobenchmark：冷启动 / 滚动 / 播放器展开（Android）
├── ncrust-api/           # 独立 Go 反向代理（实验性，App 未接入）
├── docs/RELEASES.md      # 各平台最新版索引（GitHub Latest 徽章不区分平台）
├── settings.gradle.kts   # :app、:benchmark + Kanesumi 组合构建
├── AGENTS.md             # 面向 coding agent 的完整工程指南（根）
└── windows/AGENTS.md     # Windows 端权威指南
```

- 版本：各平台独立版本线，tag 前缀区分（`android-vX.Y.Z` / `win-vX.Y.Z`…）。Android 唯一来源 `app/build.gradle.kts` 的 `versionName` / `versionCode`，Windows 唯一来源 `Package.appxmanifest` 的 `Identity Version`。
- 最新发布：**Android 1.3.2**（2026-09-28）、**Windows 1.0.0**（2026-09-27）；索引见 [`docs/RELEASES.md`](https://github.com/GuitaristRin/Ncrust/blob/master/docs/RELEASES.md)。
- 许可：MIT（Kanesumi 库为 Apache-2.0）。
