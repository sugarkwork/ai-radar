---
name: "HN Time Capsule"
genre: "other"
url: "https://github.com/karpathy/hn-time-capsule"
repo: "karpathy/hn-time-capsule"
license: "unknown"
stars: 705
language: "Python"
created: "2025-12-10"
updated: "2025-12-10"
forks: 77
open_issues: 12
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 554
archived: false
flags: ["unverified"]
risk_notes: "投稿本文の説明と対象リポジトリのREADMEの内容が一致しません。READMEでは、Hacker Newsの過去記事・コメントをLLMで分析するプロジェクトと説明されています。作者はサポート予定がないと記載しています。READMEの手順や機能の独立した実行確認はしていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/RealMarvelX/status/2138123665031971287"]
fetched_at: "2026-12-30T06:08:42.709524+00:00"
---

# HN Time Capsule

## 出来ること

- READMEによると、指定日のHacker Newsフロントページを取得し、各記事本文とコメントを集め、LLMで過去の予測を分析してHTMLレポートを生成する。コメント投稿者への評価を抽出・集計する機能も説明されている。

## 目的・背景

- 過去の人間の記録をLLMで調べ、後年の知識を踏まえて知見をまとめる例として、10年前のHacker News記事と議論を分析するプロジェクト。作者はREADMEで、コードの99%をOpus 4.5で数時間のうちに作成したと述べ、現状のまま提供しサポートする予定はないとしている。

## 依存関係

- READMEのセットアップ手順は `uv sync` と `.env` への `OPENAI_API_KEY` 設定。依存パッケージの一覧や各依存の版は添付READMEに記載がない。

## 実行条件

- READMEは `uv run python pipeline.py` で実行する例を掲載している。LLM分析にはOpenAI APIキーが必要で、作者は分析に費用がかかると記載している。必要なPython版、対応OS、API料金の詳細はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、`uv sync` を実行してから `.env` に `OPENAI_API_KEY=your-key-here` を設定する。全ステージを実行する例は `uv run python pipeline.py all`。日付指定は `--date 2015-06-15`、件数制限は `--limit 5`。

## 変更履歴

- 2026-12-30: 初回登録
