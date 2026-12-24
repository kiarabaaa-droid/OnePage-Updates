# 一日一页 · Android 版

这里存放「一日一页」的公开安装包和版本说明。日记、照片和生活记录保存在手机上。

**[下载 Android 安装包 v4.11.0](https://github.com/kiarabaaa-droid/OnePage-Updates/releases/download/v4.11.0/OnePage-4.11.0.apk)** · 5.87 MiB · [历史版本](https://github.com/kiarabaaa-droid/OnePage-Updates/releases)

## v4.11.0

- 在「设置 → 隐私保护」管理 PIN、生物识别、熄屏锁定与自动锁定时间。
- 默认隐藏后台预览和待办标题。开启 PIN 后，禁止截屏和隐藏桌面进度也会生效。部分保护效果取决于系统版本和设备。
- 可导出带独立密码的 .onepage 加密备份。请保管好密码，忘记后无法找回。旧版明文 JSON 仍可恢复，恢复时保留当前设备的 PIN 与隐私设置。
- 应用锁保护界面访问，本机数据库未单独加密。明文 JSON 和 CSV 可直接读取，请妥善保管。

支持 Android 8.0 及以上版本。升级前建议先在「设置 → 数据与迁移」导出备份，再打开安装包覆盖安装，保留原有应用和数据。

## 应用内更新

在「设置 → 检查更新」点「立即检查更新」。v4.2.0 起已预设下方地址，v4.1.0 可手动填入「更新源」。更早的版本可下载 APK 覆盖安装。

`https://github.com/kiarabaaa-droid/OnePage-Updates/releases/latest/download/update.json`

如默认地址无法访问，也可尝试[备用更新清单](https://raw.githubusercontent.com/kiarabaaa-droid/OnePage-Updates/main/update.json)。默认地址会自动检查，保留先前主动关闭的设置。下载和安装都需要确认。

安装包 SHA-256 为 `73cc5d1f129764f19094f09836b60fa4f53f656f42f572cd8d5d455560afb56e`。
