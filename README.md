# 熊猫助手 · 发布产物

本仓库仅存放熊猫助手桌面版的发布产物，不包含私有源代码。

## 下载与更新

- 首次安装或手动升级：前往 [熊猫助手官网](https://hdmds.com/)，优先下载 Windows 安装版（国内 CDN）。下载不畅时，可使用官网提供的同版本夸克备用链接。
- 已安装用户：优先使用软件内的检查更新功能。更新服务以国内 CDN 为主，GitHub Release 保留为发布记录及兼容更新来源。
- 绿色版：如果该版本的 [GitHub Release](https://github.com/wslblwk/panda-assistant-releases/releases/latest) 明确提供绿色使用方式，也可作为备用，无需安装。并非每个版本都承诺提供独立绿色版。

## 发布文件说明

- `PandaAssistant-Setup-<版本>-win-x64.exe`：Windows 安装包，供首次安装及手动升级。
- `latest.json`：签名自动更新清单，记录版本、更新说明、下载地址、大小及 SHA-256。
- `PandaAssistant-<版本>-win-x64.zip`：程序全量包，可供自动更新使用；是否同时作为用户下载的绿色版，以对应版本的说明为准。
- 增量更新 ZIP（如提供）：从指定旧版升级用，仅用于对应的自动更新链路。
- `panda-updater.exe`（如提供）：更新辅助程序，不是应用安装包。
- `SHA256SUMS.txt`（如提供）：发布文件的 SHA-256 校验值。

已有版本的发布记录及历史文件保持原样。
