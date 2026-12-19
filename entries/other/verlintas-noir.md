---
name: "NOIR"
genre: "other"
url: "https://github.com/Verlintas/NOIR"
repo: "Verlintas/NOIR"
license: "MIT"
stars: 3965
language: "Kotlin"
created: "2026-10-31"
updated: "2026-12-12"
forks: 343
open_issues: 4
commits_30d: 26
commit_cadence: "daily"
commits_90d: 91
size_kb: 2328
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「Free」はREADMEで確認できません。READMEでは、権限とネットワーク端点の盤点対象を「ネットワーク権限＋敏感な権限」を持つアプリと説明しています。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/RoundtableSpace/status/2121970223612137567"]
fetched_at: "2026-12-19T08:10:36.581232+00:00"
---

# NOIR

## 出来ること

- 公式READMEによると、PCからADBで接続したAndroid端末を監査し、アプリの権限やAPK内のネットワーク端点を調べ、分類・リスクスコア・対処案を表示します。共有UIDやAndroidManifest.xmlの設定も調査対象です。投稿は「すべてのアプリ」と述べていますが、READMEの盤点対象は「ネットワーク権限＋敏感な権限」を持つアプリです。

## 目的・背景

- READMEでは、自分の端末・自分のアプリ・許可されたセキュリティ研究のための監査・自己防衛ツールと位置付けています。作者の説明では、データをアップロードせず、アカウントやrootを必要としません。

## 依存関係

- README記載の通常利用時の依存関係はJDK 17以降とAndroid platform-tools（adb）です。deepコマンドにはjadxが必要です。Dockerはコンテナ実行時のみ必要とされています。

## 実行条件

- READMEはmacOS（Intel / Apple Silicon）、Windows 10 / 11、Debian / Ubuntuを対応プラットフォームとして挙げています。ADBでAndroid端末を接続し、端末側で開発者モードとUSBデバッグを有効にして認証します。Deep解析では対象アプリのAPKをローカルに取得してjadxで解析します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、NOIRをインストールして端末のUSBデバッグを有効にし、ADBで接続した後、`noir` を実行してウィザードを進めるものです。環境確認には `noir doctor`、依存ツールのセットアップには `noir setup` が案内されています。実行や端末での動作は独立に確認していません。

## 変更履歴

- 2026-12-19: 初回登録
