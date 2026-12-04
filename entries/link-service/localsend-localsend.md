---
name: "LocalSend"
genre: "link-service"
url: "https://github.com/localsend/localsend"
repo: "localsend/localsend"
license: "Apache-2.0"
stars: 102015
language: "Dart"
created: "2022-12-16"
updated: "2026-12-02"
forks: 5933
open_issues: 1073
commits_30d: 49
commit_cadence: "daily"
commits_90d: 100
size_kb: 24001
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/RealMarvelX/status/2120511574121058463"]
fetched_at: "2026-12-03T08:25:12.271286+00:00"
---

# LocalSend

## 出来ること

- 近くのデバイス間で、ローカルネットワークを使ってファイルやメッセージを共有するアプリ。READMEは、REST APIとHTTPS暗号化を使い、インターネット接続や第三者サーバーを必要としないと説明している。

## 目的・背景

- 外部サーバーに依存せず、ローカルネットワーク上のデバイス間で通信・共有することを目的としている。

## 依存関係

- ソースからビルドする場合はFlutterとRustが必要。Flutterはリポジトリ指定の古いバージョンが必要とREADMEに記載されている。LinuxではGNOMEにxdg-desktop-portalとxdg-desktop-portal-gtk、KDEにxdg-desktop-portalとxdg-desktop-portal-kdeが必要。

## 実行条件

- README記載の最低対応バージョンはAndroid 7.0、iOS 13.0、macOS 11 Big Sur、Windows 10。Linuxの最低バージョンは記載なし。送受信に問題がある場合、ローカルネットワーク通信としてTCP/UDPの受信ポート53317と、任意ポートへの送信を許可する設定が案内されている。ルーターのAP isolationが有効だと通信に支障が出ることがある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 通常はインストール後すぐに利用できる。送受信できない場合はファイアウォールでTCP/UDPの受信ポート53317を許可し、ルーターのAP isolationを確認する。Windowsのポータブルモードでは実行ファイルと同じディレクトリにsettings.jsonを作成する。

## 変更履歴

- 2026-12-04: 初回登録
