---
name: "Google Cloud Agent Starter Pack"
genre: "agent-framework"
url: "https://github.com/GoogleCloudPlatform/agent-starter-pack"
repo: "GoogleCloudPlatform/agent-starter-pack"
license: "Apache-2.0"
flags: ["unverified"]
risk_notes: "READMEによると、このリポジトリはAgents CLIに置き換えられ、Agent Starter Packは保守終了。"
stars: 6585
forks: 1498
open_issues: 50
size_kb: 37542
language: "unknown"
created: "2025-01-31"
updated: "2026-11-15"
archived: true
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/jackluos3lpo/status/2128044576112038355"]
fetched_at: "2026-12-03T03:45:37.574831+00:00"
---

# Google Cloud Agent Starter Pack

## 出来ること

- READMEでは、Agent Starter Packの後継としてAgents CLIを案内している。Agent Starter PackのコマンドとAgents CLIの対応として、`create` → `create`（または `scaffold create`）、`enhance` → `scaffold enhance`、`upgrade` → `scaffold upgrade`、`setup-cicd` → `infra cicd` などを掲載している。

## 目的・背景

- READMEによると、Agent Starter PackはAgents CLIに置き換えられた。バージョン1.0.0以降、`agent-starter-pack`パッケージは`google-agents-cli`をインストールし、`agent-starter-pack`コマンドは`agents-cli`を実行する。READMEは最後のAgent Starter Packリリースをv0.41.3とし、保守終了と説明している。

## 依存関係

- README記載の導入例では`uvx`を使い、`google-agents-cli`を実行する。

## 実行条件

- READMEの例は`uvx google-agents-cli create my-agent`。コマンドやオプションの変更があるため、READMEは`agents-cli --help`またはAgents CLIのドキュメントを確認するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンドを実行する: `uvx google-agents-cli create my-agent`。

## 変更履歴

- 2026-12-04: 初回登録
