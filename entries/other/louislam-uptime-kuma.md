---
name: "Uptime Kuma"
genre: "other"
url: "https://github.com/louislam/uptime-kuma"
repo: "louislam/uptime-kuma"
license: "MIT"
stars: 95632
language: "JavaScript"
created: "2021-07-03"
updated: "2026-12-16"
forks: 8967
open_issues: 888
commits_30d: 90
commit_cadence: "daily"
commits_90d: 100
size_kb: 40612
archived: false
flags: ["unverified"]
risk_notes: "投稿者は最短20秒間隔と説明しているが、READMEの「20-second intervals」は設定可能範囲や全監視方式への適用範囲を示していない。READMEはファイルシステムとしてNFSを非対応と明記している。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/GitTrend0x/status/2121762627445473534"]
fetched_at: "2026-12-16T18:46:34.867636+00:00"
---

# Uptime Kuma

## 出来ること

- 公式READMEは、HTTP(S)、TCP、HTTP(S)キーワード、HTTP(S) JSON Query、WebSocket、Ping、DNSレコード、Push、Steamゲームサーバー、Dockerコンテナの稼働監視を機能として挙げる。Telegram、Discord、Gotify、Slack、Pushover、SMTPメールなど90以上の通知サービス、複数のステータスページ、証明書情報、プロキシ対応、2要素認証も記載されている。これらはREADMEに記載された機能であり、個別環境での動作は確認していない。

## 目的・背景

- 作者は、自分に合うセルフホスト型監視ツールを探したが適切なものを見つけにくかったこと、UIを作りたいこと、Vue 3やVite.js、Bootstrap 5、WebSocketを試したいことなどを開発動機として挙げている。

## 依存関係

- Dockerを使わない導入ではNode.js 20.4以上、Gitが必要。バックグラウンド実行にはPM2が案内されている。ストレージにはNFSを使用しないようREADMEが注意している。

## 実行条件

- README記載の非Docker対応環境は、主要なLinuxディストリビューションとWindows 10 x64またはWindows Server 2012 R2 x64以降。FreeBSD、OpenBSD、NetBSD、Replit、Herokuは非対応と明記されている。Docker導入手順も掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Docker Composeの場合、`mkdir uptime-kuma`、`cd uptime-kuma`、`curl -o compose.yaml https://raw.githubusercontent.com/louislam/uptime-kuma/master/compose.yaml`、`docker compose up -d`の順に実行する。Dockerコマンドの場合は、`docker run -d --restart=always -p 3001:3001 -v uptime-kuma:/app/data --name uptime-kuma louislam/uptime-kuma:2`。READMEにはlocalhostだけに公開する例としてポート指定を`127.0.0.1:3001:3001`にする方法もある。

## 変更履歴

- 2026-12-16: 初回登録
