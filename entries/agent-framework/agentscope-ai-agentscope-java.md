---
name: "AgentScope Java 2.0"
genre: "agent-framework"
url: "https://github.com/agentscope-ai/agentscope-java"
license: "Apache-2.0"
stars: 6738
language: "Java"
created: "2025-09-23"
updated: "2026-12-25"
forks: 1762
open_issues: 1394
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 77037
archived: false
repo: "agentscope-ai/agentscope-java"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hsianghui/status/2136332738273980469"]
fetched_at: "2026-12-25T11:33:59.959649+00:00"
---

# AgentScope Java 2.0

## 出来ること

- Javaで分散型・エンタープライズ向けエージェントを構築するためのフレームワーク。READMEによると、型付きイベントストリームによるリアルタイムUI連携とHuman-in-the-loop、ツール呼び出しの許可・ユーザー承認要求・拒否、Middlewareによるフック処理、ローカル・Docker・Kubernetes・AgentRunクラウドの分離環境でのツール実行、サブエージェント連携、分散セッション・メモリ管理に対応する。

## 目的・背景

- モデルの能力向上に対応し、長時間実行と制御されたエージェント実行を支える抽象化を提供することを目的としている、とREADMEは説明している。

## 依存関係

- READMEのMaven例では `agentscope-harness` と、利用するモデルプロバイダー用の拡張モジュールを依存関係に追加する。例としてDashScopeが示され、OpenAI、Anthropic、Gemini、Ollama向け拡張も記載されている。

## 実行条件

- JDK 17以上。READMEのQuickstartはMaven依存関係の追加方法を示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Mavenプロジェクトに `io.agentscope:agentscope-harness:2.0.3` を追加し、使用するモデルプロバイダーの拡張モジュールも追加する。READMEの例ではDashScope拡張が `io.agentscope:agentscope-extensions-model-dashscope:2.0.3`。

## 変更履歴

- 2026-12-25: 初回登録
