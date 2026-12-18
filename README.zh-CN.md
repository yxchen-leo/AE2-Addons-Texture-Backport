# AE2 & Addons Texture Backport

[English](README.md) | **简体中文**

[![AE2 & Addons Texture Backport 发布说明 v1.2.8](https://img.shields.io/badge/Release-v1.2.8-c34b14?style=flat-square)](https://github.com/yxchen-leo/AE2-Addons-Texture-Backport/releases/tag/v1.2.8 "AE2 & Addons Texture Backport 发布说明 v1.2.8")
[![下载 AE2-Addons-Texture-Backport-1.20.1-v1.2.8.zip](https://img.shields.io/badge/Download-ZIP-08785d?style=flat-square)](https://github.com/yxchen-leo/AE2-Addons-Texture-Backport/releases/download/v1.2.8/AE2-Addons-Texture-Backport-1.20.1-v1.2.8.zip "下载 AE2-Addons-Texture-Backport-1.20.1-v1.2.8.zip")
[![Minecraft 1.20.1 Forge 运行条件](https://img.shields.io/badge/Minecraft-1.20.1_Forge-22699a?style=flat-square)](#运行依赖 "Minecraft 1.20.1 Forge 运行条件")
[![配套版本 · AE2 Light UI Compat v1.2.8](https://img.shields.io/badge/UI_Compat-v1.2.8-6953aa?style=flat-square)](https://github.com/yxchen-leo/AE2-Light-UI-Compat/releases/tag/v1.2.8 "配套版本 · AE2 Light UI Compat v1.2.8")

## 项目概述

适用于 **Minecraft 1.20.1 / Forge** 的 AE2 及附属材质与 GUI 移植资源包。

已发布 **1.2.8**：整理项目文件，完善可复现打包与资源完整性检查。见[更新说明](docs/releases/1.2.8.md)。

## 运行依赖

适用于 Minecraft 1.20.1 Forge。材质需要对应的 AE2 模组提供物品和界面。升级前请核对配套版本。

## 安装与升级

1. 从 [v1.2.8](https://github.com/yxchen-leo/AE2-Addons-Texture-Backport/releases/tag/v1.2.8) 下载 `AE2-Addons-Texture-Backport-1.20.1-v1.2.8.zip`，放入 `resourcepacks` 并启用。
2. 从 [AE2 Light UI Compat 1.2.8](https://github.com/yxchen-leo/AE2-Light-UI-Compat/releases/tag/v1.2.8) 下载配套 JAR，放入 `mods`。
3. 移除旧版 JAR，停用旧版合并包及两个来源包，重启客户端。

v1.2.1 起由已安装模组提供 GuideME 手册；v1.2.2 仅为 ExpandedAE 的两张错误页面提供修正覆盖。mekmm 战利品修复位于配套 JAR 中，单独启用 ZIP 不会修改服务端战利品。单人游戏安装客户端 JAR 即可；独立服务器需安装 JAR 才能启用战利品修复。

## 功能与兼容性

本仓库保存合并资源包的可编辑文件。GUI 主要来自 AE-Light-UI，量子计算机世界材质与效果结合 AE2LightMode，并包含部分高版本物品材质、模型与兼容修正。它不是全部高版本资源的完整移植，差异见各版本核对报告。

## 构建与验证

[![文档导航](https://img.shields.io/badge/Docs-Index-236886?style=flat-square)](docs/README.zh-CN.md "文档导航")
[![打包与完整性检查](https://img.shields.io/badge/Docs-Integrity-236886?style=flat-square)](docs/project-integrity.md "打包与完整性检查")
[![反馈问题与查看现有议题](https://img.shields.io/badge/GitHub-Issues-565f72?style=flat-square)](https://github.com/yxchen-leo/AE2-Addons-Texture-Backport/issues "反馈问题与查看现有议题")

运行 `python package.py --check`，检查文件清单及 SHA-256 来源记录、资源路径、JSON/元数据（包含重复键）、PNG 块校验和及压缩数据，不生成 ZIP。主动修改资源时，也应同步更新 `file-provenance.json` 及相应来源记录。

使用 `python package.py --output ../.tmp/pack-check.zip` 生成核对用 ZIP，禁止输出到 `pack/` 内。打包先写临时 ZIP，验证成功后才替换目标；失败时保留已有 ZIP。旧版成品仍可从 GitHub Releases 获取。

模型及界面引用核对范围见 [2026-11-19 完整性检查](docs/project-integrity.md)。部分引用由已安装模组及 Forge 提供，仅检查独立文件不能证明兼容所有附属版本。

历史支持范围见 [1.1.2 核对报告](docs/1.1.2-完整核对.md)，v1.2.1 静态核对见 [核对记录](docs/verification/1.2.1/validation.json)。编译和静态核对不代表游戏内画面验收，具体范围见各版本说明。

## 项目结构与文档

- `pack/`：可编辑资源包，包含署名和许可文件。
- [pack/CREDITS.txt](pack/CREDITS.txt)：唯一维护的完整来源与修改历史；旧命名空间自 1.0.3 起改为 `ae2lightuicompat`。
- `file-provenance.json`：逐文件来源与 SHA-256。
- `sources/`：来源与改动清单，不包含完整第三方模组 JAR。
- `docs/`：[文档导航](docs/README.zh-CN.md)、版本说明与核对报告；机器可读的历史报告按版本归入 `docs/verification/`。
- `package.py`：使用 Python 3.9+ 运行 `python package.py`，生成 ZIP 到 `dist/`，无需第三方 Python 库。

ZIP 只包含 `pack/` 中的内容。`dist/`、日志和编辑器缓存属于本地产物，不提交到 Git。本地保留当前版本 ZIP，旧成品可从 GitHub Releases 下载。根目录 `CREDITS.txt` 指向资源包内完整的署名文件。

## 许可与署名

[![再分发 · 待核对](https://img.shields.io/badge/Redistribution-Under_review-966300?style=flat-square)](docs/许可核对.md "再分发 · 待核对")
[![署名 · 来源](https://img.shields.io/badge/Credits-Sources-236886?style=flat-square)](pack/CREDITS.txt "署名 · 来源")

仓库和发布页均公开可见。第三方素材的再分发许可仍在核对中，其中包括 AE2LightMode-1.20.1-V1.0.6 的素材。公开可下载不代表已取得再分发授权。详见[逐项核对记录](docs/许可核对.md)。

素材沿用各自的许可和署名。配套模组的 MIT 许可仅适用于其代码。本项目为非官方兼容移植。
