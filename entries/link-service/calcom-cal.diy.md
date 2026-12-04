---
name: "Cal.diy"
genre: "link-service"
url: "https://github.com/calcom/cal.diy"
repo: "calcom/cal.diy"
license: "MIT"
stars: 50455
language: "TypeScript"
created: "2021-03-22"
updated: "2026-11-13"
forks: 15786
open_issues: 1680
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 32
size_kb: 1161986
archived: false
flags: ["unverified"]
risk_notes: "READMEは個人・非本番利用を強く推奨し、サーバー管理、データベース管理、機密データの保護に関する知識が必要としている。商用・エンタープライズ用途への適合性はREADMEで推奨されていない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Liyana_Coder/status/2126351597748031554"]
fetched_at: "2026-11-28T14:32:58.485732+00:00"
---

# Cal.diy

## 出来ること

- セルフホスト型の予約管理プラットフォームを提供する。READMEではCal.comを基にしたコミュニティ主導のオープンソースプロジェクトと説明されている。

## 目的・背景

- 個人やセルフホスト利用者が自分のインフラ上で予約管理を運用できるようにする。READMEによると、チーム、組織、Insights、Workflows、SSO/SAMLなどのエンタープライズ機能は含まず、ホスト型・マネージド版もない。

## 依存関係

- READMEに記載された構成技術はNext.js、tRPC、React.js、Tailwind CSS、Prisma、Daily.co。開発セットアップにはNode.js 18以上、PostgreSQL 13以上、Yarn（推奨）が必要。

## 実行条件

- READMEは個人・非本番利用を推奨し、サーバー管理、データベース管理、機密データの保護に関する高度な知識が必要としている。商用・エンタープライズ向けには別のCal.com利用を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの開発手順は、リポジトリをcloneし、プロジェクトフォルダで`yarn`を実行、`.env.example`を`.env`に複製して`NEXTAUTH_SECRET`と`CALENDSO_ENCRYPTION_KEY`を設定し、必要に応じて`nvm use`でNode.jsのバージョンを合わせる。`yarn dx`を使う場合はDockerとDocker Composeが必要。WindowsではGit Bashでcloneし、Prisma用`.env`のシンボリックリンクを実ファイルに置き換える手順がREADMEにある。

## 変更履歴

- 2026-12-04: 初回登録
