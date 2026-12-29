# Gloamux

[English](../README.md) · [繁體中文](../public-profile/README.zh-TW.md) · **简体中文** · [日本語](../public-profile/README.ja.md) · [Español](../public-profile/README.es.md)

## 适用于 Apple 芯片 Mac 的 SSH、SFTP 和远程桌面

并排打开两个 SSH 终端，查看当前主机的文件，再切换到同一工作区内的 Windows 桌面。Gloamux 支持 macOS 14 及以上版本。

**[免费下载 Mac 版 · 2.1.23](https://updates.gloamux.gloamkit.net/Gloamux.dmg)**

开启自动检查后，Gloamux 启动时如果发现兼容的新版本就会提醒你，下载时间由你决定。清除当前工作区中所有代理的活动记录前，Gloamux 会先请你确认。

在「设置 → 账号」免费试用 Plus 30 天，无需登录或信用卡。试用结束后可继续使用免费版。

**[官网](https://gloamux.gloamkit.net/zh-cn/)** · [更新记录](https://gloamux.gloamkit.net/zh-cn/releases/)

![并排检查 web-01 的 nginx 状态和 web-02 的访问日志](images/ssh-workspace.png)

## 管理多台主机

- 按环境对主机分组。向多个终端发送命令前，先核对目标的 PROD 标签。
- 单个文件可从侧栏上传，整个文件夹则可以用双栏传输队列。
- 在标签页中直接连接 RDP 和 VNC，也能通过已保存的 SSH 跳板机连接。

## 搜索连接日志

免费版可用 `gloamux history list 20 "deploy" --search-output` 搜索已保存的命令输出。Plus 还提供离线语义搜索、输出对比以及个人连接和偏好设置的 iCloud 加密同步。密码、密钥和日志保留在 Mac 上。

![在连接记录中查看 web-01 的命令、输出和上传记录](images/session-log.png)

## 审核 AI 代理命令

Free 包含 CLI，可逐条审核 MCP 代理对允许访问的会话提出的命令。Plus 还提供下图中的代理控制中心、环境规则和可还原的文件快照。

![在 Plus 代理控制中心审核 web-01 的 gzip 配置更改](images/file-review.png)

## 使用指南

[简体中文手册](../docs/zh-CN/USER-GUIDE.md) · [English guide](../docs/en/USER-GUIDE.md)

[导入会话](https://gloamux.gloamkit.net/zh-cn/import/) · [通过 SSH 连接 RDP 和 VNC](https://gloamux.gloamkit.net/zh-cn/rdp-ssh-tunnel/) · [MCP](https://gloamux.gloamkit.net/zh-cn/mcp/) · [CLI](https://gloamux.gloamkit.net/zh-cn/cli/) · [安全说明](https://gloamux.gloamkit.net/zh-cn/security/)
