---
name: "CF-Server-Monitor"
genre: "other"
url: "https://github.com/huilang-me/CF-Server-Monitor"
repo: "huilang-me/CF-Server-Monitor"
license: "MIT"
stars: 4327
language: "JavaScript"
created: "2026-05-26"
updated: "2026-12-30"
forks: 4380
open_issues: 3
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 50
size_kb: 6604
archived: false
flags: ["unverified"]
risk_notes: "投稿は「無料」と紹介しているが、READMEで確認できるのはCloudflareの無料枠を意識した設計と説明されていることまで。利用量やアカウント条件による費用の有無はここでは確認できない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Manorgw/status/2130020770877407416"]
fetched_at: "2027-01-02T08:39:12.416878+00:00"
---

# CF-Server-Monitor

## 出来ること

- CPU・GPU・メモリ・ディスク・ネットワーク等の監視、履歴グラフ、遅延・パケット損失の追跡、地図表示、オフライン・リソース負荷・期限通知を備える。AgentからWorkerへメトリクスを一方向送信し、D1へ保存、Durable ObjectsとWebSocketで画面へリアルタイム配信する構成。README記載の機能であり、独立した動作確認は行っていない。

## 目的・背景

- READMEは、低コスト・低保守で複数サーバーを監視する用途を掲げる。AgentにWebSSHや遠隔コマンド送信機能を持たせず、指標をWorkerへ一方向送信する設計も説明されている。

## 依存関係

- READMEの構成説明ではCloudflare Workers、D1、Durable Objectsを使用する。GitHub連携デプロイではGitHubアカウントも前提として記載。

## 実行条件

- README記載の対応対象は主流Linux、Alpine Linux、OpenWrt、Synology DSM、fnOS、FreeBSD、macOS、Windows。Dockerイメージによるデプロイにも対応すると説明されている。デプロイ前提としてCloudflareアカウント、GitHubアカウント、複雑なAPI_SECRETが挙げられる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのGitHub連携デプロイ手順：リポジトリをForkし、Cloudflare DashboardでWorkerを作成してGitHubリポジトリを取り込む。ビルドコマンドに `npm run build:frontend`、デプロイコマンドに `npx wrangler deploy` を指定し、WorkerのVariables and Secretsに `API_SECRET` を設定する。サーバー登録後、管理画面で対象OSとAgent版を選び、生成したインストールコマンドを対象サーバーで実行する。

## 変更履歴

- 2027-01-02: 初回登録
