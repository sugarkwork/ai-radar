---
name: "Social Pulse"
genre: "other"
url: "https://github.com/ajay-automates/social-pulse"
repo: "ajay-automates/social-pulse"
license: "unknown"
stars: 0
language: "TypeScript"
created: "2026-03-06"
updated: "2026-03-06"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 26
archived: false
flags: ["unverified"]
risk_notes: "READMEではライセンスが確認できず、利用・再配布条件は不明。元投稿の代理店代替やAIによる戦略・執筆等の説明は、このREADMEでは裏付けられていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/itsak1to/status/2132616692366704759"]
fetched_at: "2026-12-26T17:43:31.428385+00:00"
---

# Social Pulse

## 出来ること

- READMEによると、YouTube、X、LinkedIn、Instagram、Substackの分析値を一つのダッシュボードで確認できる。日次スナップショット、前日比、投稿別の上位表示、自動更新機能も記載されている。

## 目的・背景

- 複数のソーシャルメディアの分析値をまとめて確認するためのダッシュボードとして説明されている。元投稿のブランド戦略・コンテンツ制作を行うAIボットという説明は、READMEからは確認できない。

## 依存関係

- README記載の構成はNext.js 14、Tailwind CSS、TypeScript、Supabase（PostgreSQL）、Railway。各サービスのアカウントやAPI設定が必要な手順が案内されている。

## 実行条件

- READMEの手順では、Supabaseプロジェクト、各プラットフォームのOAuthアプリと認証情報、環境変数を設定し、Railwayへデプロイする。自動更新にはcronジョブの設定も案内されている。必要なNode.js等の具体的なバージョンはREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのセットアップ手順に従い、Supabaseプロジェクトで`s​​upabase-migration.sql`を実行してURLとService Role Keyを用意する。利用するSNSのOAuthアプリを作成し、リダイレクトURIを登録する。リポジトリをGitHubへpushし、RailwayでGitHubからプロジェクトを作成して環境変数を設定する。必要ならcronジョブを設定する。

## 変更履歴

- 2026-12-26: 初回登録
