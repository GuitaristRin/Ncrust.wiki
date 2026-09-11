# 性能测试

`benchmark/` 是独立的 macrobenchmark 模块（`com.android.test`，`targetProjectPath = ":app"`），用于度量发布构建的真实性能。

## 三个基准

| 类 | 指标 | 迭代 | 启动模式 | 内容 |
|---|---|---|---|---|
| `StartupBenchmark` | `StartupTimingMetric` | 8 | COLD | `startActivityAndWait()` |
| `HomeScrollBenchmark` | `FrameTimingMetric` | 6 | COLD | 切到首页，取最高的 `scrollable` 节点，6 次上滑 + 3 次下滑 |
| `ExpandPlayerBenchmark` | `FrameTimingMetric` | 6 | HOT | 从迷你条（92% 高度）滑到 15%，再滑回 |

`ExpandPlayerBenchmark` 刻意用 HOT 启动，避免冷启动首帧污染 P90。

## 运行

```bash
benchmark/run_benchmark.sh [startup|scroll|expand|all]     # 默认 all
```

`run_benchmark.sh` 的「生产级」流程：

- **不**在迭代间卸载应用，保留登录态、Coil 磁盘缓存与 ART profile（`:benchmark:connectedCheck` 会重装 debug shell，数据无意义）。
- 构建 `:app:assembleRelease`；有 `keystore.properties` 用其签名，否则生成临时 `build/benchmark-sign.jks`（口令 `bench123`）并用 `apksigner` 签名后安装。
- 保存并在退出时恢复三项系统动画缩放（`trap ... EXIT`）；仅 startup 关闭动画，scroll / expand 保留（Compose 动画受 `animator_duration_scale` 影响）。
- 构建安装 `:benchmark:assembleDebug`，经 `adb shell am instrument` 驱动测试。
- ADB 可用 `ADB_BINARY` 指定；SDK / build-tools 从 `ANDROID_HOME` / `ANDROID_SDK_ROOT` 或 `local.properties` 的 `sdk.dir` 定位。

## 输出

- 规范 Gradle 路径：`benchmark/build/outputs/connected_android_test_additional_output/benchmark/`
- 设备端：`/storage/emulated/0/Android/media/com.takahashirinta.ncrust.benchmark/`
- 拉取结果：`benchmark/output/<device>/`（gitignored），含 `*-benchmarkData.json` 与 Perfetto trace。

## 登录 Cookie 注入

`benchmark/cookie.secret`（gitignored）用于注入登录态；`cookie.secret.example` 说明格式为单行 `MUSIC_U=xxxx`。获取方式：

```bash
adb exec-out run-as com.takahashirinta.ncrust cat shared_prefs/ncrust_prefs.xml
```

或从浏览器 devtools 复制 `MUSIC_U`。

> 注：`cookie.secret.example` 提到的 `LoginCookieInjector` 类当前并不存在，该文件目前仅为文档。
