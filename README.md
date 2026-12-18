# TGDrive 发布仓库

TGDrive（TG私人网盘）Android App 的发布仓库，只放更新包，不放源码。

- `version.json`：最新版本信息（version / versionCode / apk / notes），App 启动时自动检测。
- `TGDrive.apk.b64`：最新版 APK 的 base64 文本，App 下载后解码并调起系统安装（覆盖安装保留登录态和设置）。

App 检测更新地址：`https://raw.githubusercontent.com/nymkl33-bit/tgdrive/main/version.json`
