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

各平台版本线独立，最新版以 [`docs/RELEASES.md`](https://github.com/GuitaristRin/Ncrust/blob/master/docs/RELEASES.md) 为准（GitHub 的 Latest 徽章不区分平台）。

**Android**：从 [Releases](https://github.com/GuitaristRin/Ncrust/releases) 下载最新 `app-release.apk`，允许「未知来源」后安装。

**Windows（Windows 10 1809+ / x64）**：

1. 下载对应 `win-vX.Y.Z` Release 里的 **`Ncrust.appinstaller`**（推荐，经它安装才有自动更新）或 `Ncrust_…_x64.msix`（手动装，不自动更新）；
2. 首次安装先信任随附的自签证书 `Ncrust.cer`：右键 → 安装证书 → 本地计算机 → 受信任的根证书颁发机构 / 受信任人；
3. 需要 [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)（登录窗口使用）。

详见 [Windows 客户端](Windows) 的「分发与更新」。

## 登录

App 不提供手动粘贴 Cookie。登录方式：

1. **浏览器登录（手机默认）**
   用户页 → 头像 → 在应用内 WebView 打开 `https://music.163.com/#/login`；登录完成后自动读取 `MUSIC_U` 并保存。

2. **扫码登录（平板 / 宽屏 ≥ 600dp）**
   用户页 → 头像 → 生成二维码（ZXing 本地绘制）→ 用手机网易云 App 扫码。客户端每 2 秒轮询一次，最长约 5 分钟。二维码过期可刷新。

3. **手机扫码授权平板**
   平板显示二维码后，在**已登录 Ncrust 的手机**上打开「扫码授权其他设备」扫描，手机会通过局域网把 Cookie 加密传给平板（UDP 广播发现 + TCP 加密传输）。

登录成功后会自动调用 `LibraryManager.refreshFromCloud()` 同步云端收藏。

> **Windows 端**：独立登录层，内嵌 WebView2 登录（默认）+ 二维码；Cookie 存 `PasswordVault`。详见 [Windows 客户端](Windows)。

## 构建 Windows 版

UWP 只能用 MSBuild、只能用 Release|x64，且只能在 Windows 上构建：

```powershell
$msbuild = "C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\Bin\MSBuild.exe"
& $msbuild windows\Ncrust.Windows.sln /t:Restore /p:Configuration=Release /p:Platform=x64
& $msbuild windows\Ncrust.Windows.sln /p:Configuration=Release /p:Platform=x64

dotnet test windows\tests\Ncrust.Core.Tests      # Core 单测（net9.0，无需部署 UWP）
```

细节（本地注册运行、版本号与 `0x80073CFB`、已知坑）见 [Windows 客户端](Windows) 与 `windows/AGENTS.md`。

## 性能测试

```bash
benchmark/run_benchmark.sh [startup|scroll|expand|all]     # 默认 all
```

详见 [性能测试](Benchmarking)。

## 常见问题

构建报错找不到 `kanesumi-*` → 检查 `Kanesumi-sec-a` 是否在同级目录。
