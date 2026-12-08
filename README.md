# Gapp

Google 相册和 YouTube 的 Android 免 Root 补丁版。APK 请在本仓库的 [Releases](https://github.com/lzsforge/Gapp/releases) 下载。

## 安装包

| 应用 | 版本 | 说明 |
| --- | --- | --- |
| Google 相册 | `8.3.0.1035852144` | De-Vanced 1.6.6，包含 Pixel 功能模拟、GmsCore 支持和账号选择保留修复。 |
| YouTube 精简版 | `21.49.124` | Morphe 2.6.0-dev.4，默认隐藏 Shorts 入口和推荐，包含去广告、后台播放、播放兼容性及 GmsCore 支持。 |

## 安装和更新

1. 安装 [Morphe MicroG‑RE 7.5.0](https://github.com/MorpheApp/MicroG-RE/releases/tag/7.5.0) 的通用版 `microg-7.5.0.apk`。已有该版本可以继续使用。
2. 安装所需的 APK。YouTube 精简版需要 Android 10 或以上。
3. 在应用内选择 Google 账号。相册可以先手动备份一张新照片，确认网页版能看到它。

这两个 APK 使用同一签名证书。装过使用其他签名的同包名补丁版时，先保存应用内部未备份的数据，再卸载冲突的版本并安装本版。后续用相同签名和相同包名、且版本代码符合 Android 更新要求的 APK 可以覆盖安装。

- 相册包名：`app.morphe.android.apps.photos`
- YouTube 包名：`app.morphe.android.youtube`
- 签名证书 SHA-256：`36b099e158b02055c038d3952d47b27cb627b42139380820e806e497576f6ea4`

## APK 校验

| 文件 | SHA-256 |
| --- | --- |
| `Google-Photos-De-Vanced-8.3.0.1035852144-Resigned.apk` | `cff742c81c438bfaa4a540ca6c7c9810c8cef1973579fbac8fbe4a3bb503495f` |
| `YouTube-Morphe-21.49.124-Lite-PhotosSigned.apk` | `b10d26ae48bbb560da1ca5bc6d7a9fc0da9de847d4658e3b4f7aade7c52cd776` |

以上 APK 已通过签名和文件完整性校验。本次重新签名的包尚未在真机上验证。

## 补丁来源

- [RookieEnough / De-Vanced](https://github.com/RookieEnough/De-Vanced)
- [MorpheApp / morphe-patches](https://github.com/MorpheApp/morphe-patches)
