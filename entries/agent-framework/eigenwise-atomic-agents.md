---
name: "Atomic Agents"
genre: "agent-framework"
url: "https://github.com/Eigenwise/atomic-agents"
repo: "Eigenwise/atomic-agents"
stars: 6383
forks: 600
open_issues: 20
size_kb: 18568
language: "Python"
created: "2024-06-03"
updated: "2026-12-31"
archived: false
license: "MIT"
commits_30d: 76
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/hsianghui/status/2138477361289142315"]
fetched_at: "2026-12-31T14:46:38.227545+00:00"
---

# Atomic Agents

## 出来ること

- 型付きスキーマでエージェントの入力と出力を定義し、同じ入出力形式を持つPythonツールと組み合わせられます。各ステップは利用者側のコードから呼び出し、出力の確認やテスト、別のステップへの差し替えができます。READMEには会話履歴、動的コンテキスト、MCP、トレーシング、サンプルへの案内もあります。

## 目的・背景

- エージェントを通常のPythonコードの部品として扱い、次に何を実行するかを利用者側のコードで決める設計です。

## 依存関係

- READMEの例では `atomic-agents>=2`、Instructor、OpenAI Pythonクライアントを使い、OpenAI APIキーを設定しています。別プロバイダーを使う場合はプロバイダー用のInstructor追加依存関係とクライアント設定が必要と説明されています。

## 実行条件

- READMEではPython 3.12以上と記載されています。例はAPIキーを使ってモデルを呼び出します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `pip install "atomic-agents>=2"` を実行し、`OPENAI_API_KEY` を設定します。READMEの例にならって `BaseIOSchema` を継承した入出力型を定義し、`AtomicAgent[入力型, 出力型]` を作成して `.run()` に入力を渡します。

## 変更履歴

- 2026-12-31: 初回登録
