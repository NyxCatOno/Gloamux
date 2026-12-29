# Gloamux

[English](../README.md) · **繁體中文** · [简体中文](../public-profile/README.zh-CN.md) · [日本語](../public-profile/README.ja.md) · [Español](../public-profile/README.es.md)

## Apple silicon Mac 上的 SSH、SFTP 與遠端桌面

並排開啟兩個 SSH 終端機，查看目前主機的檔案，再切到同一個工作區裡的 Windows 桌面。Gloamux 支援 macOS 14 以上版本。

**[免費下載 Mac 版 · 2.1.23](https://updates.gloamux.gloamkit.net/Gloamux.dmg)**

開啟自動檢查後，Gloamux 啟動時若發現相容的新版就會提醒你，下載時間由你決定。清除目前工作區所有代理的活動紀錄前，Gloamux 會先請你確認。

從「設定 → 帳號」免費試用 Plus 30 天，免登入、免信用卡。試用結束後可繼續使用免費版。

**[官網](https://gloamux.gloamkit.net/zh/)** · [更新紀錄](https://gloamux.gloamkit.net/zh/releases/)

![並排檢查 web-01 的 nginx 狀態與 web-02 的存取日誌](images/ssh-workspace.png)

## 管理多台主機

- 依環境將主機分組。同步輸入前，先確認目標終端機的 PROD 標籤。
- 單一檔案可從側欄上傳，整個資料夾則可用雙欄傳輸佇列。
- 在分頁裡直接連線 RDP、VNC，也能透過已儲存的 SSH 跳板機連線。

## 搜尋連線日誌

免費版可用 `gloamux history list 20 "deploy" --search-output` 搜尋已儲存的指令回應。Plus 另提供離線語意搜尋、回應比對及個人連線與偏好設定的 iCloud 加密同步。密碼、金鑰和日誌保留在 Mac 上。

![在連線歷史查看 web-01 的指令、回應和上傳紀錄](images/session-log.png)

## 審核 AI 代理指令

Free 內含 CLI，可逐條審核 MCP 代理對允許連線提出的指令。Plus 另提供下圖的代理控制中心、環境規則和可還原的檔案快照。

![在 Plus 代理控制中心審核 web-01 的 gzip 設定變更](images/file-review.png)

## 操作指南

[繁體中文手冊](../docs/zh-TW/USER-GUIDE.md) · [English guide](../docs/en/USER-GUIDE.md)

[匯入連線](https://gloamux.gloamkit.net/zh/import/) · [透過 SSH 使用 RDP 與 VNC](https://gloamux.gloamkit.net/zh/rdp-ssh-tunnel/) · [MCP](https://gloamux.gloamkit.net/zh/mcp/) · [CLI](https://gloamux.gloamkit.net/zh/cli/) · [安全說明](https://gloamux.gloamkit.net/zh/security/)
