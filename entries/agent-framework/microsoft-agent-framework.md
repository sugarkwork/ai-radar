---
name: "Microsoft Agent Framework"
genre: "agent-framework"
url: "https://github.com/microsoft/agent-framework"
repo: "microsoft/agent-framework"
stars: 527
forks: 2719
open_issues: 861
size_kb: 164883
language: "Python"
created: "2025-04-28"
updated: "2026-12-27"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/thegreatest_sv/status/2137257023712448762"]
fetched_at: "2026-12-28T08:34:42.057093+00:00"
---

# Microsoft Agent Framework

## 出来ること

- 公式READMEによると、Pythonと.NETでAIエージェントや複数エージェントのワークフローを構築できます。順次実行、並行実行、ハンドオフ、グループ協調のパターン、チェックポイント、ストリーミング、人間による介入、OpenTelemetryによるトレースなどが紹介されています。これらはREADMEに記載された機能で、ここでは独立した実機検証をしていません。

## 目的・背景

- READMEは、単一のプロンプトや状態を持たないチャットループを超えるオーケストレーションを必要とするチーム向けに、試作から本番運用までのエージェント基盤として説明しています。

## 依存関係

- Pythonの基本導入例は `pip install agent-framework` です。READMEのFoundry利用例では `azure.identity` と `FoundryChatClient` を使い、Azure CLI認証のため `az login` を案内しています。.NET例では `Microsoft.Agents.AI`、`Microsoft.Agents.AI.Foundry`、`Azure.AI.Projects`、`Azure.Identity` の各パッケージを挙げています。

## 実行条件

- READMEにはPythonおよびC#/.NETの導入例があります。掲載されたPythonの最小例はMicrosoft Foundryを使い、Azure CLI認証とFoundryのエンドポイント・モデル設定を利用します。必要なランタイムの具体的なバージョンは、確認したREADME本文には記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのPython例に沿う場合は、`pip install agent-framework` で導入し、`az login` で認証します。`agent_framework` から `Agent`、`agent_framework.foundry` から `FoundryChatClient`、`azure.identity` から `AzureCliCredential` を読み込み、Foundryクライアントを使う `Agent` を作成して `await agent.run(...)` を呼び出します。エンドポイントとモデルは環境変数またはコンストラクターで指定できます。

## 変更履歴

- 2026-12-28: 初回登録
