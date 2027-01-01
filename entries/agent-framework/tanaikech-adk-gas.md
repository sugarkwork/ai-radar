---
name: "GASADK (Agent Development Kit for Google Apps Script)"
genre: "agent-framework"
url: "https://github.com/tanaikech/adk-gas"
repo: "tanaikech/adk-gas"
stars: 14
forks: 0
open_issues: 0
size_kb: 1778
language: "JavaScript"
created: "2026-05-18"
updated: "2026-12-03"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 20
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/tanaikech/status/2126189421754266018"]
fetched_at: "2027-01-01T04:44:10.726751+00:00"
---

# GASADK (Agent Development Kit for Google Apps Script)

## 出来ること

- Google Apps Script上でエージェントを構築するための開発キット。公式READMEは、Planner-Executor-Synthesizer構成でのDAG実行、MCP・A2A・Google Drive Skillsとの連携、Hybrid Direct Mode、HITLのsuspend/resume、Gemini Decisions APIによるモデルとthinkingのroutingを説明している。これらはREADMEに記載された機能であり、独立した実機検証結果ではない。

## 目的・背景

- READMEによると、Google Apps Scriptの6分実行制限や同期的なネットワーク処理を前提に設計されている。

## 依存関係

- READMEはGoogle Apps ScriptのUrlFetchApp、PropertiesService、LockServiceを実行環境の仕組みとして挙げ、MCP・A2AサーバーやGoogle Drive Skillsとの連携を説明している。個別の外部サービスやモデルの利用条件はREADMEの記載範囲を超えて確認していない。

## 実行条件

- Google Apps Script環境向け。READMEは実行時間の上限を6分とし、処理中断を避けるため280秒で安全に中断する設計を説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにはGoogle Apps Script向けの導入・実行手順の記載がこの入力範囲に含まれていないため、ここでは記載しない。

## 変更履歴

- 2027-01-01: 初回登録
