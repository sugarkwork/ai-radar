---
name: "MyIP"
genre: "other"
url: "https://github.com/jason5ng32/MyIP"
repo: "jason5ng32/MyIP"
license: "AGPL-3.0"
stars: 12662
language: "JavaScript"
created: "2023-11-22"
updated: "2026-12-28"
forks: 1320
open_issues: 10
commits_30d: 81
commit_cadence: "daily"
commits_90d: 100
size_kb: 803595
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/0xGky/status/2130502192943755735"]
fetched_at: "2026-12-28T19:48:51.952034+00:00"
---

# MyIP

## 出来ること

- READMEでは、IPアドレス情報の複数ソース照合、任意IPの検索、WebRTC・DNSリーク検出、広告・トラッカーブロック確認、接続性・速度・レイテンシ・MTR・検閲チェック、DNS・Whois検索などを機能として挙げています。ダークモード、PWA、キーボードショートカット、複数言語UIも記載されています。これらはREADMEの機能説明に基づくもので、独立した実測ではありません。

## 目的・背景

- READMEは、IP情報やネットワーク接続テスト、プライバシー関連チェックを一つにまとめたオープンソースのIPツールボックスと説明しています。Dockerでセルフホストできるとしています。

## 依存関係

- READMEの起動手順では、Docker利用またはNode.js環境での実行を案内し、Node.js方式ではpnpmによる依存関係のインストールとビルドを示しています。IPジオロケーションとASN検索にはMaxMind GeoLite2の認証情報が必要と記載されています。

## 実行条件

- Dockerの場合はREADME記載の `docker run -d -p 18966:18966 --name myip --restart always jason5ng32/myip:latest` で起動する手順です。Node.jsの場合はリポジトリをcloneし、pnpmでinstall・build後に `pnpm start` を実行し、ポート18966で動作するとREADMEにあります。実ドメインで使う場合は `ALLOWED_DOMAINS` の設定が必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Docker環境でREADME記載の `docker run -d -p 18966:18966 --name myip --restart always jason5ng32/myip:latest` を実行します。MaxMind GeoLite2を使うIPジオロケーション・ASN検索には認証情報が必要です。実ドメインで公開する場合は `ALLOWED_DOMAINS` も設定してください。

## 変更履歴

- 2026-12-28: 初回登録
