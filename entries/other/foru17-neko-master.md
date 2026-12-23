---
name: "Neko Master"
genre: "other"
url: "https://github.com/foru17/neko-master"
repo: "foru17/neko-master"
stars: 4535
forks: 308
open_issues: 10
size_kb: 22537
language: "TypeScript"
created: "2026-02-05"
updated: "2026-12-14"
archived: false
license: "MIT"
commits_30d: 16
commits_90d: 69
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/ruyi3699/status/2133953685386678359"]
fetched_at: "2026-12-23T10:14:31.905163+00:00"
---

# Neko Master

## 出来ること

- READMEによると、通信量のリアルタイム表示、ドメイン別の通信量・IP・接続数の確認、IPのASN・位置情報表示、プロキシノード別の統計表示ができる。複数のOpenClashバックエンドの監視にも対応すると説明されている。通信の可視化は帯域使用状況の調査に役立つが、速度低下の原因を自動特定するとは記載されていない。

## 目的・背景

- 利用者自身のローカルネットワークから収集した通信データを分析・可視化するダッシュボード。ネットワーク接続サービスやプロキシ subscription は提供しない。

## 依存関係

- READMEはDocker ComposeまたはDocker Runを推奨構成として示す。ソースからの起動にはGitとpnpmを使用する。ローカルIP検索用MMDBは任意。Node.js 22のバッジが掲載されている。

## 実行条件

- Web UIの既定ポートは3000。ソース起動時のcollectorは3001/3002を使用する。WebSocketを利用するリバースプロキシは3002に到達できる必要がある。READMEによれば、WebSocketを経由できない場合は約5秒間隔のHTTPポーリングに切り替わる。セッション保持のため固定のCOOKIE_SECRETを設定する。ライセンスはMIT。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの最小Compose構成をdocker-compose.ymlに保存し、同じディレクトリの.envに32バイト以上のランダムなCOOKIE_SECRETを設定する。構成例では3000:3000を公開し、./dataを/app/dataにマウントする。docker compose up -dで起動する。実際の起動操作は未実施。

## 変更履歴

- 2026-12-23: 初回登録
