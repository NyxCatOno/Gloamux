# Gloamux

[English](../README.md) · [繁體中文](../public-profile/README.zh-TW.md) · [简体中文](../public-profile/README.zh-CN.md) · **日本語** · [Español](../public-profile/README.es.md)

## Apple シリコン搭載 Mac のための SSH、SFTP、リモートデスクトップ

2 つの SSH 端末を並べ、選択中のサーバーのファイルを確認し、同じワークスペース内で Windows デスクトップに切り替えられます。macOS 14 以降に対応しています。

**[Mac 版を無料でダウンロード · 2.1.22](https://updates.gloamux.gloamkit.net/Gloamux.dmg)**

自動確認がオンの場合、起動時に利用できる新しいバージョンがあればお知らせします。ダウンロードのタイミングは自分で選べます。現在のワークスペース内の全エージェントのアクティビティ履歴を消去する前に、確認画面が表示されます。

「設定 → アカウント」で Plus を 30 日間無料で試せます。アカウントやカードは不要です。体験期間終了後も無料版を利用できます。

**[公式サイト](https://gloamux.gloamkit.net/ja/)** · [リリースノート](https://gloamux.gloamkit.net/ja/releases/)

![web-01 の nginx の状態と web-02 のアクセスログを左右に表示](images/ssh-workspace.png)

## 複数のホストを管理する

- ホストを環境別に整理できます。コマンドの一斉送信前に対象の PROD ラベルを確認してください。
- 単一ファイルはサイドバーから、フォルダは 2 ペインの転送画面からアップロードできます。
- RDP と VNC はタブで開きます。直接接続のほか、保存した SSH 踏み台経由でも接続できます。

## セッションログの検索

無料版でも `gloamux history list 20 "deploy" --search-output` で保存したコマンド出力を検索できます。Plus ではオフラインの意味検索、出力の比較、個人の接続と設定の暗号化された iCloud 同期も利用できます。パスワード、鍵、ログは Mac に残ります。

![接続履歴で web-01 のコマンド、出力、アップロードを確認](images/session-log.png)

## AI のコマンドを確認する

Free では CLI を利用でき、許可したセッションで MCP のコマンドを個別に確認できます。Plus では下図の管理センター、環境別ルール、ファイル復元用のスナップショットも使えます。

![Plus のエージェントコントロールセンターで web-01 の gzip 設定の変更を確認](images/file-review.png)

## ガイド

[日本語ユーザーガイド](../docs/ja/USER-GUIDE.md) · [English guide](../docs/en/USER-GUIDE.md)

[接続設定のインポート](https://gloamux.gloamkit.net/ja/import/) · [SSH 経由の RDP と VNC](https://gloamux.gloamkit.net/ja/rdp-ssh-tunnel/) · [MCP](https://gloamux.gloamkit.net/ja/mcp/) · [CLI](https://gloamux.gloamkit.net/ja/cli/) · [セキュリティ](https://gloamux.gloamkit.net/ja/security/)
