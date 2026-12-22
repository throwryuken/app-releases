# Throwryuken App Releases

Public update manifests and signed Android APK downloads for Throwryuken apps.
This repository contains **only** release metadata (`<app>/latest.json`) and GitHub Release APK assets — no application source code.

## Layout
- `<app-slug>/latest.json` — current release manifest (`appId`, `versionName`, `versionCode`, `apkUrl`, `apkSize`, `apkSha256`, `certSha256`, `publishedAt`, `notes`)
- GitHub Releases (`<app-slug>-v<version>`) — direct HTTPS APK downloads

## Apps
- `sacred-2048` (`com.throwryuken.sacred2048`) — manifest: https://throwryuken.github.io/app-releases/sacred-2048/latest.json
