---
name: "Agents From Scratch"
genre: "coding-agent"
url: "https://github.com/langchain-ai/agents-from-scratch"
repo: "langchain-ai/agents-from-scratch"
license: "MIT"
stars: 2462
language: "Jupyter Notebook"
created: "2025-03-31"
updated: "2026-08-11"
forks: 468
open_issues: 22
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 24197
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/bkdgiffug/status/2119644901419999524"]
fetched_at: "2026-11-23T01:39:24.262298+00:00"
---

# Agents From Scratch

> 出典の確認日時: 2026-11-23 01:38 UTC ～ 2026-11-23 01:39 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- LangGraphによるメールアシスタントの構築を、エージェントの基礎、評価、Human-in-the-loopによるツール呼び出しのレビュー、ユーザーフィードバックに基づくメモリの追加まで段階的に学べる。Gmail API連携とLangGraph Platformへのデプロイ手順も案内している。

## 目的・背景

- エージェントを基礎から組み立て、メール管理を行う「ambient」エージェントに発展させるガイド。題材の原則は他のタスクのエージェントにも応用できるとしている。

## 依存関係

- Python 3.11以降、OpenAI APIキー、LangSmith APIキーが必要。ノートブック利用にはパッケージのeditable installが必要とREADMEに記載。

## 実行条件

- READMEはPython 3.11以降を指定し、uv sync --extra devまたはpip install -e .によるセットアップを説明している。LangSmithのトレース利用にはLANGSMITH_API_KEY、LANGSMITH_TRACING、LANGSMITH_PROJECTを設定し、OpenAI利用にはOPENAI_API_KEYを設定する。Gmail連携には別途Google API認証情報の設定が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで.env.exampleを.envにコピーし、LangSmithとOpenAIの環境変数を設定する。uvを使う場合はuv sync --extra devを実行し、仮想環境を有効化する。READMEは、ノートブックを正しく使うためeditable installを省略しないよう案内している。

## 変更履歴

- 2026-12-05: 初回登録
