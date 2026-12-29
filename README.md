# Gloamux

**English** · [繁體中文](public-profile/README.zh-TW.md) · [简体中文](public-profile/README.zh-CN.md) · [日本語](public-profile/README.ja.md) · [Español](public-profile/README.es.md)

## SSH, SFTP and remote desktops for Apple silicon Macs

Open two SSH terminals side by side, browse files on the selected server and switch to a Windows desktop without leaving the workspace. Gloamux runs on macOS 14 or later.

**[Download for Mac · 2.1.23](https://updates.gloamux.gloamkit.net/Gloamux.dmg)**

When automatic checks are on, Gloamux tells you at launch if a newer compatible version is available. You decide when to download it. Gloamux asks for confirmation before clearing activity for all agents in the current workspace.

Start a free 30-day Plus trial in **Settings → Account**. No account or card required. Keep using Free after the trial.

**[Website](https://gloamux.gloamkit.net/)** · [Release notes](https://gloamux.gloamkit.net/releases/)

![Two SSH terminals showing nginx status on web-01 and the access log on web-02](public-profile/images/ssh-workspace.png)

## Working with servers

- Group hosts by environment. Check the PROD label before sending a command to more than one terminal.
- Use the file sidebar for one upload, or open the two-pane transfer queue for a folder.
- Open RDP and VNC desktops in tabs, directly or through a saved SSH jump host.

## Searching the Session Log

Search saved command output in Free with `gloamux history list 20 "deploy" --search-output`. Plus adds offline semantic search, response comparison and encrypted iCloud sync for personal connections and preferences. Passwords, keys and logs stay on your Mac.

![Reviewing commands and uploads for web-01 in Session Log](public-profile/images/session-log.png)

## Reviewing AI commands

Free includes the CLI and per-command MCP review for allowed sessions. Plus adds the Agent Control Center shown below, rules by environment and file snapshots for rollback.

![A proposed gzip change for web-01 in the Plus Agent Control Center](public-profile/images/file-review.png)

## Guides

[User guide](docs/en/USER-GUIDE.md) · [繁體中文手冊](docs/zh-TW/USER-GUIDE.md) · [简体中文手册](docs/zh-CN/USER-GUIDE.md) · [日本語ユーザーガイド](docs/ja/USER-GUIDE.md) · [Guía en español](docs/es/USER-GUIDE.md)

[Import sessions](https://gloamux.gloamkit.net/import/) · [RDP and VNC over SSH](https://gloamux.gloamkit.net/rdp-ssh-tunnel/) · [MCP](https://gloamux.gloamkit.net/mcp/) · [CLI](https://gloamux.gloamkit.net/cli/) · [Security](https://gloamux.gloamkit.net/security/)
