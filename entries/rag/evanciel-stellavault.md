---
name: "Stellavault"
genre: "rag"
url: "https://github.com/Evanciel/stellavault"
repo: "Evanciel/stellavault"
stars: 8
forks: 3
open_issues: 2
size_kb: 36388
language: "TypeScript"
created: "2026-04-02"
updated: "2026-08-25"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2133995461191008520"]
fetched_at: "2026-12-23T12:48:52.262494+00:00"
---

# Stellavault

## 出来ること

- 作者によると、PDF、URL、テキストなどをraw/に取り込み、_wiki/に概念とバックリンクを生成する。意味検索、BM25、wikilinkやタグを組み合わせた検索、3Dグラフ表示、ClaudeなどからのMCP経由の検索・下書き作成を提供する。

## 目的・背景

- 自己コンパイル型WikiとZettelkastenを組み合わせ、ノートの関連付けと再利用を支援する。検索にはweighted RRFとFSRSによる再ランキングを使用すると作者は説明している。

## 依存関係

- CLIはNode.js 20以上とnpmを使用する。AI強化ドラフトの--aiにはClaude APIを使用し、READMEでは$0.03と記載されている。

## 実行条件

- READMEにWindows x64、Linux x64のデスクトップ配布へのリンクがある。macOS版はComing soonと記載。CLIではノートの保管先を索引化し、AIクライアントを接続できると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 20以上の環境で npm install -g stellavault を実行する。stellavault init で対話式セットアップを行い、必要に応じて stellavault setup でAIクライアントを接続する。stellavault ingest report.pdf で資料を取り込み、stellavault graph でグラフを開く。問題の診断には stellavault doctor を使用する。

## 変更履歴

- 2026-12-23: 初回登録
