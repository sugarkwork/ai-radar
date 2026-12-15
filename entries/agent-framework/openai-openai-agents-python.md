---
name: "OpenAI Agents SDK"
genre: "agent-framework"
url: "https://github.com/openai/openai-agents-python"
repo: "openai/openai-agents-python"
license: "MIT"
stars: 31255
language: "Python"
created: "2025-03-11"
updated: "2026-12-15"
forks: 5246
open_issues: 23
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 166415
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/zodchiii/status/2132162330683453734"]
fetched_at: "2026-12-15T06:41:02.932776+00:00"
---

# OpenAI Agents SDK

## 出来ること

- OpenAI Agents SDKは、エージェント、ツール、ガードレール、ハンドオフを組み合わせたマルチエージェントワークフローを構築するPythonフレームワーク。READMEはResponses API、Chat Completions API、および100以上の他のLLMをサポートすると説明している。サンドボックス、リアルタイム音声、音声パイプライン、エージェント間の委譲、セッション管理、トレーシングなどの機能も紹介されている。

## 目的・背景

- Pythonでエージェントのワークフローを構築するためのオープンソースSDK。READMEは軽量なフレームワークと説明している。

## 依存関係

- READMEに記載された任意依存関係はwebsockets、SQLAlchemy、any-llm、LiteLLM。音声機能にはvoice追加グループ、Redisセッションにはredis追加グループ、Windowsでサンドボックスを使う例にはdocker追加グループが案内されている。

## 実行条件

- Python 3.10以降。READMEの例を実行するにはOPENAI_API_KEY環境変数の設定が必要。UnixLocalSandboxClientはmacOSとLinux向けで、WindowsではDockerSandboxClientまたはホスト型サンドボックスクライアントを使うよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python仮想環境を作成して有効化し、`pip install openai-agents` を実行する。`OPENAI_API_KEY`を設定後、`from agents import Agent, Runner`でAgentを作り、`Runner.run_sync(agent, "...")`で実行する。音声機能は`openai-agents[voice]`を追加する。

## 変更履歴

- 2026-12-15: 初回登録
