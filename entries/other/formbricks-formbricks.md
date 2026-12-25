---
name: "Formbricks"
genre: "other"
url: "https://github.com/formbricks/formbricks"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEではコアをAGPLv3と説明。GitHub測定値のライセンスはunknown。READMEのライセンス説明はコアに限定される。 GitHub APIでライセンスを確認できていません。"
repo: "formbricks/formbricks"
stars: 13443
forks: 2685
open_issues: 132
size_kb: 888713
language: "TypeScript"
created: "2022-06-06"
updated: "2026-12-25"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136184636015321257"]
fetched_at: "2026-12-25T05:25:40.858432+00:00"
---

# Formbricks

## 出来ること

- ノーコードエディターでアンケートを作成し、アプリ内・Webサイト・共有リンク・メールで配信できる。特定のユーザー群への配信、組織内の共同編集、Slack・Notion・Zapier・n8nとの連携をREADMEで案内している。

## 目的・背景

- ユーザー体験や顧客の意見を収集するためのオープンソースのアンケート基盤。クラウド版とDockerによるセルフホスティングがある。

## 依存関係

- 開発にはNode.js、pnpm、Dockerが必要とされる。ローカル構成にはPostgreSQL、SpiceDB、MailHog、Valkey、RustFS、Hub、Cubeが含まれる。

## 実行条件

- Node.jsの版はpackage.jsonまたは.nvmrcに従う。READMEによるとDockerでのセルフホスティングにはサブスクリプション不要。開発環境のOS要件はREADMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発用には指定版のNode.js、pnpm、Dockerを用意し、リポジトリで `pnpm install`、続いて `pnpm go` を実行する。READMEによると後者は必要に応じて.envとローカル用シークレットを生成し、Dockerサービスを起動する。セルフホスティングの手順はREADMEが案内する公式ドキュメントを参照。

## 変更履歴

- 2026-12-25: 初回登録
