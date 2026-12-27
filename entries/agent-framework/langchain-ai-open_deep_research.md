---
name: "Open Deep Research"
genre: "agent-framework"
url: "https://github.com/langchain-ai/open_deep_research"
repo: "langchain-ai/open_deep_research"
license: "MIT"
stars: 12667
language: "Python"
created: "2024-11-20"
updated: "2026-08-10"
forks: 1885
open_issues: 69
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 6750
archived: true
flags: ["unverified"]
risk_notes: "READMEの性能説明とベンチマーク結果は作者側の記載で、独立した実機検証ではない。READMEの更新欄は2025年8月までの情報で、現在の仕様との一致は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/AKhomssi/status/2137307542644789394"]
fetched_at: "2026-12-27T23:38:27.178401+00:00"
---

# Open Deep Research

## 出来ること

- 検索ツールやMCPサーバー、モデルプロバイダーを設定して調査エージェントを構成できる。READMEでは、検索結果の要約、調査、調査結果の圧縮、最終レポート作成にモデルを使う構成を説明している。

## 目的・背景

- LangChainの公式READMEは、複数のモデルプロバイダー、検索ツール、MCPサーバーで動作するオープンソースの深掘り調査エージェントとして紹介している。性能に関する説明やベンチマーク値は作者側の報告。

## 依存関係

- READMEの手順では依存関係を`uv sync`（または`uv pip install -r pyproject.toml`）でインストールする。ローカル起動例は`langgraph-cli[inmem]`を使う。

## 実行条件

- READMEのローカル起動例はPython 3.11を指定し、仮想環境を作成してLangGraphサーバーを起動する。モデルにはstructured outputsとtool callingの対応が必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`uv venv`で仮想環境を作成して有効化する。`uv sync`で依存関係を入れ、`.env.example`を`.env`へコピーして設定する。次に`uvx --refresh --from "langgraph-cli[inmem]" --with-editable . --python 3.11 langgraph dev --allow-blocking`を実行し、LangGraph Studioで質問を入力してSubmitする。

## 変更履歴

- 2026-12-27: 初回登録
