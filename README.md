# DF301 Releases（软件更新与成品包分发仓库）

> 本公开仓库**仅用于存放成品软件的版本更新清单（`latest.json`）与发布安装包**，**不包含任何源代码**。

## 目录结构

- `bookforge/latest.json` — **书库数字化工厂（BookForge）** 最新版本清单与校验摘要
- `filemask/latest.json` — **文件脱敏（离线版 / FileMask）** 最新版本清单与校验摘要

## 备用加速源（预留）

两个软件均已在客户端内置「GitHub → 腾讯云 COS（预留）」双源容灾更新接口。后续开通腾讯云 COS 公有读 Bucket 后，只需同步上传本仓库目录结构并在客户端填入 Bucket URL 即可启用国内高速分流。
