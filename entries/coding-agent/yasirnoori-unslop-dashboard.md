---
name: "Unslop Dashboard"
genre: "coding-agent"
url: "https://github.com/yasirnoori/unslop-dashboard"
repo: "yasirnoori/unslop-dashboard"
license: "MIT"
stars: 977
language: "CSS"
created: "2026-12-31"
updated: "2026-12-31"
forks: 56
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 4651
archived: false
flags: []
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/Karloeb0/status/2138958413279162571"]
fetched_at: "2027-01-01T20:06:53.113234+00:00"
---

# Unslop Dashboard

## 出来ること

- Claude用スキル。ダッシュボードや管理画面の画面設計を、余白、配色、アイコン、文字組み、チャートと細部の順に整える。入力した画面の内容を先に列挙し、最後に照合して名前・数値・日付を維持するとREADMEに記載。READMEの例ではFintrackと配送ダッシュボードの変更前後を掲載している。

## 目的・背景

- AIで作成したダッシュボードを、Figmaで定めた余白・色・アイコン・文字・カード・小さなチャートの設計ルールに沿って整える目的。READMEではプロダクト画面向けで、マーケティングページには不向きとしている。

## 依存関係

- README記載の内容物はSKILL.md、コンポーネント説明のMarkdown、unslop.css、charts.js。チャート用JavaScriptは依存関係なしと記載。フォントはGeistとInter、アイコンは無料のHugeiconsセットを使用するとある。実行時の依存関係や各素材の個別ライセンス条件はREADMEに記載なし。

## 実行条件

- Claude Codeではリポジトリをcloneし、内側のunslop-dashboardフォルダを ~/.claude/skills/ にコピーして利用する。Claudeアプリでは内側のフォルダをzipにしてスキル管理画面からアップロードする。コード、スクリーンショット、Figmaフレームを渡して利用する手順をREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Code: `git clone https://github.com/yasirnoori/unslop-dashboard.git` の後、`mkdir -p ~/.claude/skills`、`cp -r unslop-dashboard/unslop-dashboard ~/.claude/skills/` を実行。Claudeに画面を渡し「Unslop this dashboard.」と依頼する。

## 変更履歴

- 2027-01-01: 初回登録
