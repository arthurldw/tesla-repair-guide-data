# 特斯拉自助维修指南 · 数据包源

本仓库是 iOS App「特斯拉自助维修指南」的**离线数据更新源**，通过 `raw.githubusercontent.com` 匿名访问。

- `manifest.json`：版本清单（dataVersion / threeDVersion / changelog / patches / threeD）
- `patches/`：按 id 的文字差量包（App 按 from→to 链式应用）
- `assets/`：按版本整文件替换的 3D 页（版本不变不下载）

内容独立编写，来自公开维修手册与公开参数，**非 Tesla, Inc. 官方资料，未获授权或背书**。

更新流程见主仓库 `tools/make_incremental.py` 与 `docs/离线数据与增量更新方案.md`。
