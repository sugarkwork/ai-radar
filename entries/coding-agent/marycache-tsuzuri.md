---
name: "tsuzuri"
genre: "coding-agent"
url: "https://github.com/MaryCache/tsuzuri"
repo: "MaryCache/tsuzuri"
license: "MIT"
stars: 237
language: "Python"
created: "2026-11-23"
updated: "2026-12-08"
forks: 5
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 7
size_kb: 1027
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/tetumemo/status/2125182945002758396"]
fetched_at: "2026-12-28T01:27:56.187164+00:00"
---

# tsuzuri

## 出来ること

- Claude Code・Codex・Antigravity などのスキル対応AIコーディングエージェントに、日本語文章を執筆させるためのスキルと閲覧アプリ。各文に執筆意図と文機能を付け、閲覧アプリで確認し、コメントを添えて修正を依頼できる。人や別のAIが書いた文章を読ませ、文機能や推測した執筆意図を確認する使い方もREADMEに記載されている。

## 目的・背景

- 作者は、AIが文章をまとめて生成すると執筆の考えが見えずレビューしづらいという課題に対し、文ごとの執筆意図を先に示し、執筆後に文の役割・前文との接続・重要度を付与する設計を説明している。文機能は正解ではなく、読者が異なると感じた場合にコメントで修正するための目安としている。

## 依存関係

- README記載の導入要件は、スキル対応AIコーディングエージェント、Python 3.10以上、yomiyasu、導入時のNode.js（npx）とgit。

## 実行条件

- 対象は日本語文章。MarkdownのほかLaTeX原稿の執筆・書き出しにも対応するとREADMEに記載。閲覧アプリは `python3 tsuzuri/app/server.py` で起動し、既定ポートは8770。オフライン表示は `--offline` または `TSUZURI_OFFLINE=1` で指定できる。

対応言語: 日本語文章の執筆・閲覧に対応。MarkdownのほかLaTeX原稿の執筆・書き出しにも対応するとREADMEに記載。（出典: https://github.com/MaryCache/tsuzuri）
日本語対応: 日本語文章に対応。READMEは対象を日本語文章のみと明記。（出典: https://github.com/MaryCache/tsuzuri）

## 最短手順

- READMEの手順に従い、`npx skills add MaryCache/tsuzuri` と `npx skills add nanaism/yomiyasu` でスキルを導入する。閲覧アプリ用に `git clone https://github.com/MaryCache/tsuzuri.git` でリポジトリを取得し、`python3 tsuzuri/app/server.py` を実行して表示されたアドレスをブラウザで開く。文章の作成は対応エージェントに「tsuzuri で書いて」と依頼し、生成後にアプリで文を選んで執筆意図・文機能を確認、必要な文にコメントして「tsuzuri のコメントを読んで直して」と依頼する。

## 変更履歴

- 2026-12-28: 初回登録
