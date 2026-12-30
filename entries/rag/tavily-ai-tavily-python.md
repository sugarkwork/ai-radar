---
name: "Tavily Python SDK"
genre: "rag"
url: "https://github.com/tavily-ai/tavily-python"
flags: ["unverified"]
risk_notes: "キーなし利用の具体的なレート上限、APIの料金・利用条件、対応するPython・OSのバージョンは添付READMEから確認できない。CrawlについてはREADMEに招待制との記載がある。対応する自然言語と日本語の利用可否も不明。"
repo: "tavily-ai/tavily-python"
stars: 1440
forks: 199
open_issues: 34
size_kb: 2420
language: "Python"
created: "2023-09-01"
updated: "2026-10-26"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 4
commit_cadence: "monthly"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/stretchcloud/status/2137909753577914375"]
fetched_at: "2026-12-30T01:17:03.814339+00:00"
---

# Tavily Python SDK

## 出来ること

- Tavily APIをPythonから利用し、Web検索、指定URLの内容抽出、サイトのクロール・構造取得、調査レポートの作成ができる。キーなしモードで利用できるのは検索と抽出のみで、レート制限がある。

## 目的・背景

- Web検索やコンテンツ抽出をPythonアプリケーションに組み込むための公式SDK。READMEには検索結果をRAG用コンテキストとして取得する例もある。

## 依存関係

- Pythonからtavily-pythonパッケージとTavily APIを利用する。

## 実行条件

- キーなしモードの検索・抽出にはレート制限がある。全エンドポイントを利用するにはTavilyのAPIキーが必要。READMEはCrawlを招待制と説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install tavily-python` を実行する。
2. `from tavily import TavilyClient` で読み込む。
3. `client = TavilyClient()` としてキーなしクライアントを作り、`client.search("検索したい内容")` を呼び出す。

## 変更履歴

- 2026-12-30: 初回登録
