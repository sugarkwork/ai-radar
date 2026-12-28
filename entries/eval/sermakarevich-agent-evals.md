---
name: "agent-evals"
genre: "eval"
url: "https://github.com/sermakarevich/agent-evals"
repo: "sermakarevich/agent-evals"
license: "MIT"
stars: 27
language: "Python"
created: "2026-12-22"
updated: "2026-12-25"
forks: 4
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 367
archived: false
flags: ["unverified"]
risk_notes: "LangChain・LangGraphを前提とする参照構成。READMEでは他フレームワーク向けの対応範囲は確認できない。LLMを使う評価にはモデル設定とAPIキーが必要で、モデル利用料は別途発生し得る。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137176726941925689"]
fetched_at: "2026-12-28T02:41:56.530038+00:00"
---

# agent-evals

## 出来ること

- LangChain・LangGraph Agentを `one_tool`、`one_node`、`full_turn`、`multi_turn`、`saved_trajectory` の5段階で評価する。graderには回答照合、ツール呼び出し規則、ツール列、実行結果、ステップ予算、ATIF形式の検証などがあり、suite checkで合格率や安定性の条件を設定できる。複数回実行時は pass@k、pass^k、flaky率、ツール列の一貫性などをレポートする。これらはREADMEに記載された機能で、実際の評価精度や運用効果は未検証。

## 目的・背景

- 最終回答だけでなく、ツール選択・引数・副作用・手順予算・複数ターンの文脈保持を段階別に評価するためのハーネス。製品Agent側に評価ライブラリのimportを要求せず、モデル注入、実行ごとのツールと副作用台帳、版管理したpromptと単一モデルステップ、ステップ上限とメッセージ履歴の4つの接続点を公開する設計をREADMEが説明している。

## 依存関係

- READMEはLangChain・LangGraph Agentを対象とし、評価例では `uv run` でPythonモジュールを実行する手順を示す。依存パッケージの完全な一覧は添付README本文では確認できない。

## 実行条件

- `just setup` で依存関係をセットアップし、`uv run python -m evals.runner --example shopdesk --dataset trajectory --target saved_trajectory --repeats 3` で保存済み軌跡を評価する例がある。この例はAPIキー不要。ライブLLM評価では `.env` に `OPENAI_API_KEY` を設定する例があり、互換APIを使う場合は `OPENAI_BASE_URL` と `OPENAI_MODEL` の設定例も記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`just setup` でセットアップ後、保存済み軌跡なら `uv run python -m evals.runner --example shopdesk --dataset trajectory --target saved_trajectory --repeats 3` を実行する。独自Agentを接続する場合は `examples/<name>/app.py` から `AgentSpec` を公開し、`run_turns`、`run_node`、`run_tool` のコールバックとtoolset・prompt version・outcomeのメタデータを定義する。ライブLLM評価はモデル設定とAPIキーが必要。

## 変更履歴

- 2026-12-28: 初回登録
