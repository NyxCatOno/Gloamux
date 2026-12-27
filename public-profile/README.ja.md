# Gloamux

[English](../README.md) · [繁體中文](../public-profile/README.zh-TW.md) · [简体中文](../public-profile/README.zh-CN.md) · **日本語** · [Español](../public-profile/README.es.md)

## Apple シリコン搭載 Mac のための SSH、SFTP、リモートデスクトップ

2 つの SSH 端末を並べ、選択中のサーバーのファイルを確認し、同じワークスペース内で Windows デスクトップに切り替えられます。macOS 14 以降に対応しています。

**[Mac 版を無料でダウンロード · 2.1.20](https://updates.gloamux.gloamkit.net/Gloamux.dmg)**

設定やショートカットを検索し、アップロード前に内容を確認できます。端末の出力は前回の位置から読み続けられます。

「設定 → アカウント」で Plus を 30 日間無料で試せます。アカウントやカードは不要です。体験期間終了後も無料版を利用できます。

**[公式サイト](https://gloamux.gloamkit.net/ja/)** · [リリースノート](https://gloamux.gloamkit.net/ja/releases/)

![web-01 の nginx の状態と web-02 のアクセスログを左右に表示](images/ssh-workspace-2.1.19.png)

## 複数のホストを管理する

- ホストを環境別に整理できます。コマンドの一斉送信前に対象の PROD ラベルを確認してください。
- 単一ファイルはサイドバーから、フォルダは 2 ペインの転送画面からアップロードできます。
- RDP と VNC はタブで開きます。直接接続のほか、保存した SSH 踏み台経由でも接続できます。

## セッションログの検索

`gloamux history status` でログを確認し、必要なセッションだけを書き出せます。Plus ではコマンド出力の検索と、個人の接続や設定の暗号化された iCloud 同期も利用できます。パスワード、鍵、ログは同期しません。

![Plus で保存したコマンド出力からバージョン番号を検索](images/session-log-2.1.19.png)

## AI のコマンドを確認する

Free では CLI を利用でき、許可したセッションで MCP のコマンドを個別に確認できます。Plus では下図の管理センター、環境別ルール、ファイル復元用のスナップショットも使えます。

![Plus で承認待ちの 3 件のコマンドと nginx の再読み込みによる影響を確認](images/command-review-2.1.19.png)

## ガイド

[日本語ユーザーガイド](../docs/ja/USER-GUIDE.md) · [English guide](../docs/en/USER-GUIDE.md)

[接続設定のインポート](https://gloamux.gloamkit.net/ja/import/) · [SSH 経由の RDP と VNC](https://gloamux.gloamkit.net/ja/rdp-ssh-tunnel/) · [MCP](https://gloamux.gloamkit.net/ja/mcp/) · [CLI](https://gloamux.gloamkit.net/ja/cli/) · [セキュリティ](https://gloamux.gloamkit.net/ja/security/)
