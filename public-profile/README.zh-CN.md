# Gloamux

[English](../README.md) · [繁體中文](../public-profile/README.zh-TW.md) · **简体中文** · [日本語](../public-profile/README.ja.md) · [Español](../public-profile/README.es.md)

## 适用于 Apple 芯片 Mac 的 SSH、SFTP 和远程桌面

并排打开两个 SSH 终端，查看当前主机的文件，再切换到同一工作区内的 Windows 桌面。Gloamux 支持 macOS 14 及以上版本。

**[免费下载 Mac 版 · 2.1.20](https://updates.gloamux.gloamkit.net/Gloamux.dmg)**

搜索设置与快捷键、预览上传内容，切换标签页后也能继续阅读终端输出。

在「设置 → 账号」免费试用 Plus 30 天，无需登录或信用卡。试用结束后可继续使用免费版。

**[官网](https://gloamux.gloamkit.net/zh-cn/)** · [更新记录](https://gloamux.gloamkit.net/zh-cn/releases/)

![并排检查 web-01 的 nginx 状态和 web-02 的访问日志](images/ssh-workspace-2.1.19.png)

## 管理多台主机

- 按环境对主机分组。向多个终端发送命令前，先核对目标的 PROD 标签。
- 单个文件可从侧栏上传，整个文件夹则可以用双栏传输队列。
- 在标签页中直接连接 RDP 和 VNC，也能通过已保存的 SSH 跳板机连接。

## 搜索连接日志

用 `gloamux history status` 检查日志，只导出需要的会话。Plus 可搜索命令响应，并通过 iCloud 加密同步个人连接与偏好设置。密码、密钥和日志不会同步。

![在 Plus 搜索已保存的命令响应，查找版本号](images/session-log-2.1.19.png)

## 审核 AI 代理命令

Free 包含 CLI，可逐条审核 MCP 代理对允许访问的会话提出的命令。Plus 还提供下图中的代理控制中心、环境规则和可还原的文件快照。

![Plus 显示三条待审核命令，批准前可查看重新加载 nginx 的影响](images/command-review-2.1.19.png)

## 使用指南

[简体中文手册](../docs/zh-CN/USER-GUIDE.md) · [English guide](../docs/en/USER-GUIDE.md)

[导入会话](https://gloamux.gloamkit.net/zh-cn/import/) · [通过 SSH 连接 RDP 和 VNC](https://gloamux.gloamkit.net/zh-cn/rdp-ssh-tunnel/) · [MCP](https://gloamux.gloamkit.net/zh-cn/mcp/) · [CLI](https://gloamux.gloamkit.net/zh-cn/cli/) · [安全说明](https://gloamux.gloamkit.net/zh-cn/security/)
