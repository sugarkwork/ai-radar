---
name: "Livedashboard"
genre: "other"
url: "https://github.com/dizzyx/daily-social-report"
repo: "dizzyx/daily-social-report"
license: "MIT"
stars: 12
language: "TypeScript"
created: "2026-04-28"
updated: "2026-04-28"
forks: 6
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 86
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、実データ用アダプターはstubで、API接続は実装されていません。デモモードはモックデータを表示します。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/itsak1to/status/2132616692366704759"]
fetched_at: "2026-12-26T17:43:11.530164+00:00"
---

# Livedashboard

## 出来ること

- READMEでは、X・YouTube・LinkedIn・Instagram・TikTokの指標をまとめるダッシュボード、日次レポートの画面表示とPDF印刷、Slack／Discordへの手動・定期通知、ブランド設定を案内しています。モックデータによるデモモードがあり、READMEはAPIキーなしで利用できると説明しています。

## 目的・背景

- ソーシャルメディアの指標と日次レポートを一つのダッシュボードにまとめる用途として説明されています。READMEは、実データ接続にはプラットフォームごとのAPIアカウントや認証情報が必要な場合があるとしています。

## 依存関係

- README記載の技術構成はNext.js 15、TypeScript、Tailwind CSS、Rechartsです。実行にはNode.js 20以降とnpm（またはpnpm／yarn）が必要と記載されています。

## 実行条件

- READMEのデモ手順は、リポジトリをcloneして依存関係をインストールし、`.env.example`を`.env.local`へコピーして`npm run dev`を実行するものです。`.env.local`のコピーは任意とされ、デモ用の既定値で動作すると説明されています。実データ取得や通知には、該当サービスの認証情報やWebhook URLが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、リポジトリをcloneして`cd Livedashboard`、`npm install`、必要なら`cp .env.example .env.local`、`npm run dev`の順に実行します。実データ用アダプターはREADMEでstubと説明されており、APIエンドポイントを呼び出す実装は含まれていないとされています。

## 変更履歴

- 2026-12-26: 初回登録
