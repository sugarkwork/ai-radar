---
name: "Agent Governance Toolkit"
genre: "agent-framework"
url: "https://github.com/microsoft/agent-governance-toolkit"
repo: "microsoft/agent-governance-toolkit"
license: "MIT"
stars: 6782
language: "Python"
created: "2026-03-02"
updated: "2026-12-20"
forks: 1105
open_issues: 205
commits_30d: 89
commit_cadence: "daily"
commits_90d: 100
size_kb: 50168
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/hsianghui/status/2134576768778645728"]
fetched_at: "2026-12-21T03:46:44.828583+00:00"
---

# Agent Governance Toolkit

## 出来ること

- READMEでは、AIエージェントのツール関数をポリシーで判定し、決定を監査ログに記録し、拒否時に`GovernanceDenied`を発生させる方法を説明している。YAMLポリシー例には、破壊的操作の拒否とメール送信時の承認要求がある。これらはREADMEに記載された機能説明であり、独立した動作検証結果ではない。

## 目的・背景

- READMEは、エージェントが接続済みサービス内で何を実行するかを制御すること、複数エージェントの識別、判断経緯の監査記録を課題として挙げ、モデルへの指示だけでは制御面にならないと説明している。

## 依存関係

- READMEのクイックスタートは`agent-governance-toolkit[full]`を使う。ポリシーエンジンのホストコードはACS SDKを使うと説明されている。

## 実行条件

- README記載の前提条件はPython 3.11以上。`[full]` extrasはクイックスタートのimportに必要とされ、ベース配布物はコンプライアンスCLIのみ、ガバナンスモジュールはcore配布物にあると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`pip install "agent-governance-toolkit[full]"`で導入し、`from agentmesh.governance import govern`を読み込む。`safe_tool = govern(my_tool, policy="policy.yaml")`の形でツール関数にポリシーを適用する。YAMLには`apiVersion`、`default_action`、ルールの条件と動作を記述する。実行はしていない。

## 変更履歴

- 2026-12-21: 初回登録
