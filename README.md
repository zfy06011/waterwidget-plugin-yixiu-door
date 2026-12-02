# WaterWidget 一休门锁插件

WaterWidget 宿舍门禁独立插件示例，展示开门入口、绑定状态、电量和记录。

当前版本 1.0.0。示例使用本地模拟数据，适合界面和宿主卡片集成演示。

## 本地构建

需要 JDK 21、Android SDK Platform 36 和 Build Tools 36.0.0。设置本机的 `ANDROID_HOME`，或通过 Android Studio 配置 SDK 路径。

```powershell
.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug
```

macOS / Linux 可运行 `./gradlew :app:testDebugUnitTest :app:assembleDebug`。

调试 APK 输出到 `app/build/outputs/apk/debug/app-debug.apk`。可以单独安装查看插件界面，或在 WaterWidget 插件页导入。覆盖安装需要使用与设备上已安装版本相同的签名证书。

## 许可证

源码采用 MIT 许可证。详见 [LICENSE](LICENSE)。
