---
name: "ScrapeGraphAI"
genre: "other"
url: "https://github.com/ScrapeGraphAI/Scrapegraph-ai"
repo: "ScrapeGraphAI/Scrapegraph-ai"
stars: 33192
forks: 3400
open_issues: 40
size_kb: 17331
language: "Python"
created: "2024-01-27"
updated: "2026-10-06"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 11
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2134880497083822092"]
fetched_at: "2026-12-21T07:26:00.893806+00:00"
---

# ScrapeGraphAI

## 出来ること

- READMEによると、プロンプトを指定してWebページやXML、HTML、JSON、Markdownなどの文書から情報を抽出できる。SmartScraperGraphは単一ページ、SearchGraphは検索結果の複数ページを対象とする。複数ソース用のパイプラインや、音声ファイル・Pythonスクリプトを生成するパイプラインも紹介されている。

## 目的・背景

- LLMとグラフ処理を利用し、抽出したい情報をプロンプトで指定するPythonライブラリ。元投稿ではLLMを利用したスクレイピングツールとして紹介されている。

## 依存関係

- Pythonパッケージ scrapegraphai を使用する。Webページ取得にはPlaywrightをインストールする。ローカルLLMを使う場合はOllamaを導入し、使用するモデルを取得する。

## 実行条件

- READMEは仮想環境を推奨している。LLM設定にモデルを指定する。API経由のモデルとOllamaによるローカルモデルの利用例がある。ブラウザーやプロキシの管理はセルフホスト版の利用者が担当する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install scrapegraphai` を実行する。
2. Web取得用に `playwright install` を実行する。
3. Ollamaを使う場合はREADMEに従い `ollama pull` でモデルを取得する。
4. `from scrapegraphai.graphs import SmartScraperGraph` で読み込み、`llm` にモデル設定を含む config を用意する。
5. `SmartScraperGraph(prompt="Extract company information", source="https://scrapegraphai.com/", config=graph_config)` を作成し、`.run()` で結果を取得する。

## 変更履歴

- 2026-12-22: 初回登録
