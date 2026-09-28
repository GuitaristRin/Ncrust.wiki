# 参与开发

## 提交规范

全部开发历史都在 `git log`。**不要创建并行的 `*_log.md` 文件。**

使用 Conventional Commits，小写类型前缀，中文主题：

| 前缀 | 使用场景 |
|---|---|
| `feat:` | 用户可见的新能力（功能、UI、新 API） |
| `fix:` | 修复 bug；除恢复正确性外无新行为 |
| `chore:` | 杂务（删无用文件、重命名目录、gitignore） |
| `docs:` | 纯文档改动（README、AGENTS.md、注释） |
| `build:` | 构建系统 / 依赖 / 版本号 |
| `refactor:` | 不改变行为的代码形态调整 |
| `perf:` | 纯性能优化 |
| `style:` | 格式、空白、注释措辞 |

- 主题：前缀 + 一句中文概述。正文（空行后分段）解释**为什么** —— 提交应在一年后不看 PR 也能读懂。用 `Fixes #N` / `#N` 引用 issue。
- **一个逻辑单元 = 一个 commit，主动提交，不等待被要求。** 不要把一个 commit 塞进多个不相关改动。拆分依据是逻辑单元而非文件数量：必须一起编译的算一个 section；能独立回滚的必须分开。
- 多个相关修复只有在属于同一逻辑改动时才可合入同一 commit；按用户影响选择主导类型。
- **Monorepo scope**：Android 提交不带 scope（与历史一致）；`windows/` 下用 `feat(windows): …` 等；`spec/` 下用 `docs(spec): …`（夹具也算规格）。同时改 spec 和一端实现时，scope 写那一端，body 里说明另一端的跟进状态。

## 版本号

发布走**滚动多平台班次（release train）**：一个 Release（tag `CrateStack-YYYYMMDD<A..Z>`，如 `CrateStack-20260928A`）装载当日各平台最新版资产，GitHub 的 Latest 徽章即指向当前班次。资产命名 `ncrust-[平台]-[架构]-[版本]`（如 `ncrust-android-universal-1.3.2.apk`），班次内附 `manifest.json`（版本 × 资产清单，程序化检查以它为准）。历史版本按平台独立 tag 发布（`v1.3.1`、`win-v1.0.0` 等），旧链接保持有效。各平台最新版以仓库根 [`docs/RELEASES.md`](https://github.com/GuitaristRin/Ncrust/blob/master/docs/RELEASES.md) 为准。

| 平台 | 版本号唯一来源 | 当前 |
|---|---|---|
| Android | `app/build.gradle.kts` 的 `defaultConfig.versionName` / `versionCode`；`AboutScreen.kt` 读 `BuildConfig.VERSION_NAME`，**禁止硬编码版本常量**（需 `buildFeatures.buildConfig = true`） | `1.3.2` / `versionCode 7` |
| Windows | `Package.appxmanifest` 的 `Identity Version`（发布用 `X.Y.Z.0`，第 4 段留作开发构建号）；About 页读 `Package.Current.Id.Version` | `1.0.0`（2026-09-27） |

## 发布流程（Android）

1. 提升 `versionCode` + `versionName`；
2. 提交 `build: 升级至 vX.Y.Z ...`；
3. `./gradlew assembleRelease`；
4. 把 `ncrust-android-universal-X.Y.Z.apk` 上传到**当前班次**（当日已有 `CrateStack-*` Release 就传它；没有则 `gh release create CrateStack-YYYYMMDD<A> --latest=false` 开新班）；
5. 冒烟测试后手动发布，并更新班次的 `manifest.json` 与 `docs/RELEASES.md`。

## 发布流程（Windows）

1. 升 `Package.appxmanifest` 版本号 → 提交 `build(windows): 升级至 vX.Y.Z`；
2. MSBuild Release|x64 打包 → 自签证书签名；
3. 把 `ncrust-windows-x86_64-X.Y.Z.msix` / `.appinstaller` / `.cer` 上传到当前班次（开新班规则同上）；
4. 冒烟测试后手动发布，并更新班次的 `manifest.json` 与 `docs/RELEASES.md`。

- 开新班**不要**传 `--latest=false`——Latest 徽章本就该指向最近一班（班次本身是多平台的，不存在一端霸占）；同日多班按 `A..Z` 依次编号。
- **修复类改动允许不 bump 版本号、原地更换班次里的同名资产**（先例：2026-09-28 晚更换 Android 1.3.2 修复冷启动闪退），但必须在 Release 说明里注明更换时间与原因。
- 详细规则见 `windows/AGENTS.md` 的「版本与发布」。


## 工具链

| | |
|---|---|
| compileSdk / targetSdk | 36（Android 15） |
| minSdk | 24 |
| Java / jvmTarget | 11 |
| Kotlin | 1.9.24 |
| Compose BOM | 2024.12.01（编译器扩展 1.5.14） |
| Android Gradle Plugin | 8.5.0 |

## 编辑 UI 的约定

- 优先使用 Kanesumi 组件与 `sokuou` 预设。
- 播放卡动画由单个 `progress` + `graphicsLayer` 驱动，**不要**改成 `animateFloatAsState`。
- **不要批量重构播放卡里手工调过的动画** —— 它们是承重结构。
- 字符串一律经 `LocalStrings.current`，新字符串要加到全部 8 个 locale 文件。
- 新增语言：`xx_XX.kt` + `languagePresets` 注册。
