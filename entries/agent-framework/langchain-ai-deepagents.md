---
name: "Deep Agents"
genre: "agent-framework"
url: "https://github.com/langchain-ai/deepagents"
repo: "langchain-ai/deepagents"
flags: ["unverified"]
risk_notes: "READMEにPythonの対応バージョンや、例で使うモデルの利用条件・料金は記載されていない。"
stars: 32167
forks: 4582
open_issues: 275
size_kb: 453792
language: "Python"
created: "2025-07-27"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135394177857007640"]
fetched_at: "2026-12-22T23:16:41.983325+00:00"
---

# Deep Agents

## 出来ること

- 公式READMEでは、サブエージェントへのタスク委任、ファイルの読み書き・編集・検索、長い会話の要約やツール出力のファイルへの退避、永続メモリ、人間によるツール呼び出しの承認・編集・拒否、Skills、独自ツールやMCPサーバーの利用を機能として挙げている。これらはREADMEの説明であり、ここで独立に動作確認したものではない。

## 目的・背景

- READMEはDeep Agentsを、長期にわたる複数ステップの作業向けに既定値を備えた、拡張・置換可能なオープンソースのエージェント基盤と説明している。ツール呼び出しに対応するLLMを利用できるとしている。

## 依存関係

- READMEのQuickstartは`uv add deepagents`でインストールする。例ではPythonから`deepagents`の`create_deep_agent`を読み込む。

## 実行条件

- READMEの例はPython APIを使い、`create_deep_agent`にモデル識別子とシステムプロンプトを渡して作成し、`agent.invoke(...)`を呼び出す。READMEはツール呼び出しに対応するLLMが必要と説明している。Pythonの対応バージョンなど詳細な実行条件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `uv add deepagents`を実行する。2. `from deepagents import create_deep_agent`を読み込む。3. `create_deep_agent(model="openai:gpt-6-astra", system_prompt="You are a research assistant.")`でエージェントを作成する。4. `agent.invoke({"messages": "Research LangGraph and write a summary"})`を呼び出す。これは公式README掲載の例で、記載されたモデルの利用可否や実行結果は独立に確認していない。

## 変更履歴

- 2026-12-22: 初回登録
