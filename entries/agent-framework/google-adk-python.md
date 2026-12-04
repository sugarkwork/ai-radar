---
name: "Agent Development Kit (ADK) 2.0"
genre: "agent-framework"
url: "https://github.com/google/adk-python"
repo: "google/adk-python"
license: "Apache-2.0"
stars: 22496
language: "Python"
created: "2025-04-01"
updated: "2026-12-03"
forks: 4490
open_issues: 708
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 100220
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/omnisc1entt/status/2128276974661468606"]
fetched_at: "2026-12-03T01:15:50.334129+00:00"
---

# Agent Development Kit (ADK) 2.0

## 出来ること

- AIエージェントの作成、評価、デプロイを支援するPythonフレームワーク。グラフ型ワークフロー、エージェント間のタスク委譲、複数エージェントの構成、関数・OpenAPI・MCPツールの統合などをREADMEで案内している。Gemini向けに最適化されているが、モデルやデプロイ先に依存しない設計として説明されている。

## 目的・背景

- ソフトウェア開発の原則をエージェント開発に適用し、簡単なタスクから複雑なシステムまでの構築、デプロイ、ワークフロー調整を支援することを目的としている。

## 依存関係

- 安定版は `pip install google-adk` で導入できる。Python 3.11以上が必要。追加連携機能は `pip install "google-adk[extensions]"` で導入できる。

## 実行条件

- ローカル実行例は `adk run path/to/my_agent`、Web UIは `adk web path/to/agents_dir`。READMEにはDockerおよびGoogle Cloud Runへのデプロイ手順も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.11以上の環境で `pip install google-adk` を実行する。
2. READMEの例を参考に `google.adk` から `Agent` を読み込み、モデル名や指示を設定したエージェントを定義する。
3. エージェントのフォルダーを指定して `adk run path/to/my_agent` を実行する。

## 変更履歴

- 2026-12-04: 初回登録
