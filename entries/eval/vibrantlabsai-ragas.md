---
name: "Ragas"
genre: "eval"
url: "https://github.com/vibrantlabsai/ragas"
flags: ["unverified"]
risk_notes: "元投稿はDeepScrapeのスクレイピング機能を説明しており、確認済みの対象リポジトリRagasとは内容が一致しない。両者の関係は添付資料から確認できない。READMEには対応OS、必要なPythonバージョン、評価に使える自然言語、外部APIの料金は明記されていない。"
repo: "vibrantlabsai/ragas"
stars: 16725
forks: 2007
open_issues: 806
size_kb: 47549
language: "Python"
created: "2023-05-08"
updated: "2026-11-14"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 12
commit_cadence: "monthly"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/stretchcloud/status/2137909753577914375"]
fetched_at: "2026-12-30T01:25:29.206447+00:00"
---

# Ragas

## 出来ること

- LLMを用いる指標や従来型の指標でLLMアプリケーションを評価し、テストデータの生成や運用データを使った改善に取り組めるとREADMEは説明している。RAG評価プロジェクト用のテンプレートも用意されている。

## 目的・背景

- LLMアプリケーションの評価と最適化を、指標やテストデータを使って進めるためのツールキット。READMEは、テストデータセットがない場合の生成にも対応すると説明している。

## 依存関係

- READMEの評価コード例はRagasとOpenAIのPythonクライアントを使用する。例ではgpt-4oを指定している。

## 実行条件

- READMEのOpenAIを使う評価例では、OPENAI_API_KEY環境変数の設定が必要。対応OSと必要なPythonバージョンは添付READMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python環境で `pip install ragas` を実行し、`ragas quickstart` でテンプレートを確認する。`ragas quickstart rag_eval -o ./my-project` でRAG評価プロジェクトを作成できる。

## 変更履歴

- 2026-12-30: 初回登録
