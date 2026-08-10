# 表格SKU处理工作台更新仓库

本仓库仅用于发布软件更新清单和程序，不包含业务源代码、用户数据或业务表格。

## 下载

普通用户请前往 [最新版本页面](https://github.com/luoxu-ai/sku-tool-updates/releases/latest)，下载 `SKU-Tool-Setup-版本号.exe` 安装程序。

`SKU-Tool.exe` 是软件内更新使用的程序包，不建议普通用户手动替换。

## 软件内更新

程序默认读取：

`https://raw.githubusercontent.com/luoxu-ai/sku-tool-updates/main/update.json`

发现更高版本后，工作台左上角会出现红色 `NEW` 徽标；也可在“设置 → 软件与更新”中手动检查。

## 发布维护

每次发布必须先上传 Release 资源，再更新主分支的 `update.json`，确保版本号、下载地址、文件大小和 SHA-256 与 Release 中的 `SKU-Tool.exe` 完全一致。
