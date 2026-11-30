# 特斯拉自助维修指南 · 数据包源

> ⚠️ **免责声明**：本项目为**独立开发的非官方作品**，与 Tesla, Inc. **无关联、未获授权或背书**。数据仅供个人学习参考，涉及车辆维修的高风险操作须自行承担全部责任。完整条款见 [DISCLAIMER.md](DISCLAIMER.md)。

本仓库是 iOS App「特斯拉自助维修指南」的**离线数据更新源**，通过 `raw.githubusercontent.com` / Gitee raw 匿名访问。

- `manifest.json`：版本清单（dataVersion / threeDVersion / illusVersion / changelog / patches / threeD / illus）
- `app-release.json`：App 发布版本与下载渠道配置（Gitee 直链 / App Store）
- `patches/`：按 id 的文字差量包（App 按 from→to 链式应用）
- `assets/`：按版本整文件替换的 3D 页（版本不变不下载）
- `illus-bundle-v1.json`：插图整包（69 张 base64 + 映射表，App 增量下载）
- `releases/TeslaRepairGuide.ipa`：最新 App 安装包（Gitee 直链下载渠道）

内容独立编写，部分插图来自公开车主手册、其余按官方风格绘制，**非 Tesla, Inc. 官方资料，未获授权或背书**。详见 [DISCLAIMER.md](DISCLAIMER.md)。

更新流程见主仓库 `tools/make_incremental.py` 与 `docs/离线数据与增量更新方案.md`。
