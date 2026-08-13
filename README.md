# 表格SKU处理工作台更新仓库

本仓库仅用于发布软件更新清单和程序，不包含业务源代码、用户数据或业务表格。

## 两个软件、两套独立更新清单

本仓库同时托管两个相互独立的软件版本，各自读取自己的更新清单，互不干扰：

| 软件 | 更新清单 | 下载文件名 | 说明 |
|------|----------|-----------|------|
| **旧版（v1.x）** | `update.json` | `SKU-Tool-Setup-vX.X.X.exe` | 已上线的安装版软件 |
| **新版（v0.x 起）** | `update-v2.json` | `SKU-Tool-v2-X.X.X.exe` | 全新重写的单文件便携版 |

> ⚠️ 维护时务必只改对应软件的清单文件，不要交叉覆盖。

## 下载

- **旧版**：前往 [最新版本页面](https://github.com/luoxu-ai/sku-tool-updates/releases/latest)，下载 `SKU-Tool-Setup-版本号.exe` 安装程序。
- **新版**：在 Release 中下载 `SKU-Tool-v2-版本号.exe`（单文件，双击即用）。

## 软件内更新

- 旧版读取：`https://raw.githubusercontent.com/luoxu-ai/sku-tool-updates/main/update.json`
- 新版读取：`https://raw.githubusercontent.com/luoxu-ai/sku-tool-updates/main/update-v2.json`

发现更高版本后，工作台左上角会出现红色 `NEW` 徽标；也可在“设置 → 软件与更新”中手动检查。

## 发布维护

每次发布必须先上传 Release 资源，再更新主分支对应的清单文件（旧版 `update.json` / 新版 `update-v2.json`），确保版本号、下载地址、文件大小和 SHA-256 与 Release 中的 EXE 完全一致。
