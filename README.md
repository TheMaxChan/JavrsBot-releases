# JavrsBot-releases

JavrsBot 桌面版的**发布产物仓库**，同时作为应用内自动更新与运行时数据的公开 feed。

## 下载与更新

- 下载最新版：https://github.com/TheMaxChan/JavrsBot-releases/releases/latest
- 应用内更新读取本仓库的 releases：`latest.yml` 与 `JavrsBot-<version>-setup.exe`
- 源代码仓库 `TheMaxChan/JavrsBot` 保持私有。用户机器上的应用和自托管脚本都没有凭据，
  所以**凡是运行时下载的东西都放在本仓库**，不要指回源码仓库（raw/api 一律 404）。

## `main` 分支上的运行时文件

| 文件 | 读取方 |
| --- | --- |
| `announcements/announcements.json`（+ schema） | 桌面端公告卡片 |
| `server/model-manifest/model-manifest.json` | 模型清单（每小时刷新） |
| `deploy/podman/install.sh` | 自托管安装入口：`curl -fsSL https://raw.githubusercontent.com/TheMaxChan/JavrsBot-releases/main/deploy/podman/install.sh \| sh` |
| `deploy/update.sh` | 上面的安装脚本与 docker 安装在运行时拉取 |
| `docs/deploy-vps.md`、`docs/self-hosting.md` | 应用内与安装脚本里的文档链接 |

这些文件从源码仓库原样同步；改源码那次提交时一起提交到这里，否则公告/模型清单/自托管更新会静默停在旧版。

## `channels` 分支

`stable.json` 是自托管服务器跟随的稳定版记录（`server/update-check.ts` 与 `deploy/update.sh` 读取）。
没有该分支或文件时，更新检查按「暂无可用的稳定版」处理，不会报错。

本仓库的 releases 一旦缺失 `latest.yml`，已安装用户将停留在旧版本。
