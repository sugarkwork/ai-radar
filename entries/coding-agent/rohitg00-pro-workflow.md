---
name: "Pro Workflow"
genre: "coding-agent"
url: "https://github.com/rohitg00/pro-workflow"
repo: "rohitg00/pro-workflow"
license: "unknown"
stars: 2994
language: "JavaScript"
created: "2026-02-01"
updated: "2026-12-24"
forks: 301
open_issues: 36
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 8
size_kb: 795
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは取得済みメタデータで unknown。利用・再配布条件は確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2132438087057674303"]
fetched_at: "2026-12-26T19:02:48.793083+00:00"
---

# Pro Workflow

## 出来ること

- READMEによると、Claude Code向けプラグインはコマンド、フック、ローカルSQLiteデータベースを含み、コーディング上の判断や修正ルールを保存・検索できる。個別スキルはCodex、Cursorなどの互換エージェントでも利用できると記載されている。

## 目的・背景

- 修正時の判断理由や例外を記録して再検索し、次の作業セッションに具体的なタスクを渡すためのワークフロー。READMEには、支払いの再試行時に同じ冪等性キーを使うルールを保存・検索する例がある。

## 依存関係

- Claude CodeプラグインのビルドにはNode.js 22とnpmが必要。ルール例ではsqlite3コマンドラインツール、WikiセットアップではBashが必要とREADMEに記載。外部プロバイダーを使う任意機能にはプロバイダー設定が必要。

## 実行条件

- Claude Codeプラグインはマーケットプレイス追加後にインストールし、必要に応じてnpm ci、npm run build、npm run db:initを実行する。個別スキルはプロジェクトディレクトリで npx skills add rohitg00/pro-workflow --skill session-handoff --agent codex を実行する手順が掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codexで引き継ぎスキルを試す場合、README記載のコマンドを実行し、作業を止める前にhandoffを依頼する。Claude Codeで保存・検索を試す場合は、/pro-workflow:learn save でルールを保存し、/pro-workflow:search idempotency で検索する。

## 変更履歴

- 2026-12-26: 初回登録
