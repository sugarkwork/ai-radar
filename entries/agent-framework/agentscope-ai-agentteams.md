---
name: "AgentTeams"
genre: "agent-framework"
url: "https://github.com/agentscope-ai/AgentTeams"
repo: "agentscope-ai/AgentTeams"
license: "Apache-2.0"
stars: 6395
language: "Go"
created: "2026-02-21"
updated: "2026-12-21"
forks: 790
open_issues: 255
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 36665
archived: false
flags: ["unverified"]
risk_notes: "添付READMEの内容からは、最短の導入手順、必要な実行環境・依存関係、および各機能の利用条件を確認できない。READMEに記載された機能説明であり、実機での動作は未検証。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2134266245612511522"]
fetched_at: "2026-12-21T20:47:43.374255+00:00"
---

# AgentTeams

## 出来ること

- 公式READMEは、Managerが複数のWorkerを統括する構成、OpenClaw・QwenPaw・Hermesなど異なるランタイムのWorkerがMatrixの同じIMルームで協働する機能、Agent間で情報を共有するMinIOファイルシステムを説明している。また、2026-12-18の記載では、他のAgentが作業を続ける間に個別のAgentへ指示を出す・停止すること、レビュー時に変更が必要な工程とその依存工程を再実行することが紹介されている。いずれもREADME上の機能説明で、独立した実測結果ではない。

## 目的・背景

- 複数のAgentや異なるAgentランタイムを、人が作業過程を確認・介入できる管理環境で協働させるためのオープンソース基盤。READMEは、Agentロジック自体を実装するのではなく、ManagerやWorkerのAgentコンテナを統括・管理すると説明している。

## 依存関係

- READMEは、共有ファイルシステムにMinIO、IMクライアントにElement、IMサーバーにTuwunelを挙げている。個別の依存バージョンや必須構成は、提示されたREADME内容から確認できない。

## 実行条件

- READMEには複数ランタイムやMatrixベースの構成が記載されているが、必要なOS、バージョン、最小リソース、導入前提条件は提示内容から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME内容では、導入・起動の具体的なコマンド手順を確認できない。

## 変更履歴

- 2026-12-22: 初回登録
