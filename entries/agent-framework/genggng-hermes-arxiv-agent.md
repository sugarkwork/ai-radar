---
name: "hermes-arxiv-agent"
genre: "agent-framework"
url: "https://github.com/genggng/hermes-arxiv-agent"
repo: "genggng/hermes-arxiv-agent"
license: "unknown"
stars: 131
language: "Python"
created: "2026-04-14"
updated: "2026-12-17"
forks: 47
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 35
size_kb: 5420
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスは取得済み情報で不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2132324743885848884"]
fetched_at: "2026-12-26T21:57:16.613155+00:00"
---

# hermes-arxiv-agent

## 出来ること

- READMEによると、キーワードでarXivの新着論文を毎日検索し、PDFを取得してローカルのExcel記録を管理する。Hermes/LLMで著者所属と中文摘要を補い、飛書へ日報を送信する。閲覧サイトはローカルで起動でき、GitHub Pagesへの公開にも対応すると説明されている。

## 目的・背景

- 論文の日報を自動作成して飛書に送り、論文情報をWebで閲覧するためのHermes skillとして説明されている。デフォルトの監視分野はLLM量化関連で、`search_keywords.txt`を編集して変更できるとREADMEに記載。

## 依存関係

- READMEに明記された前提条件はHermesのインストールと飛書の設定。GitHub Pagesモードでは、利用者自身のforkと、そのリポジトリでGitHub PagesのsourceをGitHub Actionsに設定する手順が記載されている。その他の依存関係はREADMEから確認できない。

## 実行条件

- ローカル閲覧サイトは`cd viewer`の後に`python3 run_viewer.py`で起動する手順。READMEはローカルモードを既定としており、GitHub Pagesモードでは利用者自身のforkへ公開する。実機での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のローカルモード手順は、Hermesをインストールして`hermes gateway setup`で飛書を設定した後、Hermesに「https://github.com/genggng/hermes-arxiv-agent/blob/main/AGENT_SKILL.md からskillをインストールし、ローカルモードでデプロイする」旨を伝える方法。Hermesがリポジトリのclone、依存関係のインストール、cron prompt生成、定時タスク作成を行うとREADMEは説明している。実行結果は独立検証していない。

## 変更履歴

- 2026-12-26: 初回登録
