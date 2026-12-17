# OmniCast Releases

[Android 手机版扫码下载页](https://backrt.github.io/OmniCast-releases/) · [GitHub Releases](https://github.com/backrt/OmniCast-releases/releases)

在 GitHub 仓库 **Settings → Pages → Build and deployment** 中选择 **Deploy from a branch**，将发布源设为 **`main` / `/docs`** 并保存。

## 发版

1. 将 TV APK、可选的手机 APK、`config.json` 和覆盖所有 APK 的 `SHA256SUMS.txt` 放入 `releases/<tag>/`。继续使用 `v*` 标签触发发布。
2. 将本次 TV 清单的顶层字段同步到 `update-manifest/config.json`，保留 `mobile`。仅发布 TV 时沿用上次的手机版信息。发布新版手机 APK 时填写 `mobile.versionCode`、`versionName`（省略 `v`）、`apkUrl`（本次标签对应的 APK 直链）、`mirrorUrl`（`https://gh-proxy.com/` 加直链）、`sizeBytes`、`sha256` 和 `publishedAt`（ISO 8601 时间）。首次发布前，版本和链接占位指向 `v0.1.2`，`versionCode`、`sizeBytes`、`sha256` 和 `publishedAt` 使用 `null`。
3. 将 `update-manifest/config.json` 复制到 `docs/config.json`，并同步 `docs/index.html` 中的 `mobile-fallback` 对象。工作流会核对这些文件，上传 Release 资产，并将同一份清单发布到 `update-manifest` 分支根目录的 `config.json`，供现有 TV 客户端读取。
4. Release 资产上传后，将发版提交合入 `main` 以更新扫码页。扫码页从同源 `config.json` 读取更新，读取失败时使用页内的手机版信息。
