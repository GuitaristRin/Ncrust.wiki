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

## 版本号

唯一来源：`app/build.gradle.kts` 的 `defaultConfig.versionName` / `versionCode`。

- `AboutScreen.kt` 读取 `BuildConfig.VERSION_NAME` —— **禁止硬编码版本常量**。这需要 `buildFeatures.buildConfig = true`。
- 当前：`versionName = "1.3.1"`，`versionCode = 6`。最新发布：`v1.3.1`（2026-09-11）。

## 发布流程

1. 提升 `versionCode` + `versionName`；
2. 提交 `build: 升级至 vX.Y.Z ...`；
3. `./gradlew assembleRelease`；
4. `gh release create vX.Y.Z --draft <apk>`；
5. 用户冒烟测试后手动发布。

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
