---
name: "PaperQA2"
genre: "rag"
url: "https://github.com/Future-House/paper-qa"
repo: "Future-House/paper-qa"
license: "Apache-2.0"
stars: 9826
language: "Python"
created: "2023-02-05"
updated: "2026-12-14"
forks: 982
open_issues: 172
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 52982
archived: false
flags: ["unverified"]
risk_notes: "「高精度」「科学タスクで人間を超える性能」などはREADMEでの作者側の説明で、ここでは独立検証していない。READMEは2025年12月からCalVerへ移行し、リリース間の後方互換性を保証しない旨を記載。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136577474519871691"]
fetched_at: "2026-12-25T22:29:16.230571+00:00"
---

# PaperQA2

## 出来ること

- 科学文献を中心に、PDF、テキスト、Microsoft Office文書、ソースコードを対象とするRAGを提供。READMEでは、文書に根拠を示す回答、文献メタデータを考慮した検索、LLMによる再ランキングと文脈要約、エージェントによる反復的な検索・回答改善、ローカル文書リポジトリの全文検索を機能として挙げている。

## 目的・背景

- 科学論文を扱うエージェント型RAGを目的とするパッケージ。READMEは、引用付き回答や文献情報の取得を含む機能を説明している。性能に関する評価表現は作者側の説明であり、ここでは独立実測していない。

## 依存関係

- READMEが関連ライブラリ・APIとして挙げるものはSemantic Scholar、Crossref、Unpaywall、Pydantic、tantivy、LiteLLM、pybtex。既定ではOpenAIの埋め込みとモデル、NumpyベクトルDBを使用すると記載。

## 実行条件

- READMEにはPythonの対応バージョン表示へのリンクがあるが、添付内容に具体的なバージョン範囲はない。既定設定ではOpenAIの埋め込みとモデルを利用する。別のモデルや埋め込みも利用可能とREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstart例: `pip install paper-qa`、`mkdir my_papers`、`curl -o my_papers/PaperQA2.pdf https://arxiv.org/pdf/2409.13740`、`cd my_papers`、`pqa ask 'What is PaperQA2?'`。

## 変更履歴

- 2026-12-25: 初回登録
