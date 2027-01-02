---
name: "Pandora"
genre: "mcp-server"
url: "https://github.com/parkjin-hyok/pandora"
repo: "parkjin-hyok/pandora"
license: "Apache-2.0"
stars: 12
language: "Python"
created: "2026-12-13"
updated: "2027-01-01"
forks: 5
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 540
archived: false
flags: ["unverified"]
risk_notes: "添付READMEで確認できるのはMCPサーバーインターフェースと、オペレーター承認ゲートの概要まで。投稿にあるMCPApprovalGate、正確なチャレンジフレーズ、ノンブロッキング動作、skill registry・policy checks・findings・attack-path graphを公開する個別ツールは、添付READMEの範囲では確認できない。実用性と再現性は未確認。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/vxssroot/status/2139131776698134545"]
fetched_at: "2027-01-02T00:14:26.426706+00:00"
---

# Pandora

## 出来ること

- READMEはPandoraを、専門エージェントを調整し、ポリシー評価、承認ゲート、構造化された状態管理、findingやattack pathの分析、レポート出力を行うCLI中心のペネトレーションテスト用フレームワークとして説明している。モデル非依存のLLM連携向けMCPサーバーインターフェースも概要に記載されている。

## 目的・背景

- READMEによると、認可された評価の範囲を管理し、操作を監査可能にしながら、複数エージェントの作業や外部セキュリティツールの出力を相関・報告するためのフレームワーク。高リスク操作にはオペレーター承認を要求する設計を掲げている。

## 依存関係

- 添付READMEにはPython 3.10以上の表示がある。個別の依存パッケージ一覧やMCPサーバー機能固有の依存関係は、添付範囲では確認できない。

## 実行条件

- READMEはCLI中心の構成と説明している。実行に必要なOS、MCPクライアント、LLM、認証情報などの条件は、添付範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付READMEの範囲には、インストールやMCPサーバー起動の具体的な手順がない。

## 変更履歴

- 2027-01-02: 初回登録
