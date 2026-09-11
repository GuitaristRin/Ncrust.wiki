# 快速开始

## 环境要求

| 项 | 版本 |
|---|---|
| compileSdk / targetSdk | 36（Android 15） |
| minSdk | 24 |
| Java / jvmTarget | 11 |
| Kotlin | 1.9.24 |
| Compose BOM | 2024.12.01（编译器扩展 1.5.14） |
| Android Gradle Plugin | 8.5.0 |
| Gradle | wrapper 9.3.1 |

## 关键前置：Kanesumi 组合构建

`settings.gradle.kts` 使用 `includeBuild("../Kanesumi-sec-a")` 把同级目录下的 Kanesumi 源码仓库纳入构建，并通过 `dependencySubstitution` 将 `io.github.takahashirinta:kanesumi-*` 映射到对应工程。因此：

> **单独克隆 Ncrust 无法构建** —— `Kanesumi-sec-a` 必须与本仓库位于同一父目录：

```
projects/
├── Ncrust/
└── Kanesumi-sec-a/
```

未来 Kanesumi 发布到 Maven Central 后，删除 `includeBuild` 块即可，`app/build.gradle.kts` 中的坐标无需改动。

## 克隆与构建

```bash
git clone https://github.com/GuitaristRin/Ncrust.git
git clone https://github.com/GuitaristRin/Kanesumi-sec-a.git

cd Ncrust
./gradlew assembleDebug            # debug APK -> app/build/outputs/apk/debug/
./gradlew test                     # JVM 单元测试
./gradlew connectedAndroidTest     # 仪器测试（需设备/模拟器）
```

Release 构建（R8 minify + 资源 shrink）需要在仓库根目录放置 `keystore.properties`（`storeFile` / `storePassword` / `keyAlias` / `keyPassword`）与对应 `.jks`：

```bash
./gradlew assembleRelease          # release APK -> app/build/outputs/apk/release/
```

## 安装

从 [Releases](https://github.com/GuitaristRin/Ncrust/releases) 下载最新 `app-release.apk`，允许「未知来源」后安装。

## 登录

App 不提供手动粘贴 Cookie。登录方式：

1. **浏览器登录（手机默认）**
   用户页 → 头像 → 在应用内 WebView 打开 `https://music.163.com/#/login`；登录完成后自动读取 `MUSIC_U` 并保存。

2. **扫码登录（平板 / 宽屏 ≥ 600dp）**
   用户页 → 头像 → 生成二维码（ZXing 本地绘制）→ 用手机网易云 App 扫码。客户端每 2 秒轮询一次，最长约 5 分钟。二维码过期可刷新。

3. **手机扫码授权平板**
   平板显示二维码后，在**已登录 Ncrust 的手机**上打开「扫码授权其他设备」扫描，手机会通过局域网把 Cookie 加密传给平板（UDP 广播发现 + TCP 加密传输）。

登录成功后会自动调用 `LibraryManager.refreshFromCloud()` 同步云端收藏。

## 性能测试

```bash
benchmark/run_benchmark.sh [startup|scroll|expand|all]     # 默认 all
```

详见 [性能测试](Benchmarking)。

## 常见问题

构建报错找不到 `kanesumi-*` → 检查 `Kanesumi-sec-a` 是否在同级目录。
