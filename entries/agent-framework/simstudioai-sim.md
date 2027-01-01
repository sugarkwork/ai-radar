---
name: "Sim"
genre: "agent-framework"
url: "https://github.com/simstudioai/sim"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿のApache-2.0という説明には、エンタープライズ機能に別ライセンスが適用される例外が含まれていない。 Apache-2.0の適用には例外があり、apps/sim/ee のエンタープライズ機能はSim Enterprise License。READMEによると開発・テストは無料だが、本番利用にはEnterpriseライセンスが必要。投稿の「Apache-2.0」だけではこの制限が分からない。"
repo: "simstudioai/sim"
stars: 30410
forks: 3971
open_issues: 379
size_kb: 906618
language: "TypeScript"
created: "2025-01-05"
updated: "2027-01-01"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/hsianghui/status/2138805544005853491"]
fetched_at: "2027-01-01T03:53:28.123906+00:00"
---

# Sim

## 出来ること

- READMEでは、会社のワークフローをエージェントとして構築し、ビジュアルビルダーまたはコードで変更できると説明している。Slack、Salesforce、HubSpot、Linearなどとの連携、MCPとHTTP、実行のトレースとアラートを案内。Humanブロックは承認または修正を待ってから再開し、Waitブロックは最大30日後に再開すると記載されている。

## 目的・背景

- システムやチームを知識グラフとして接続し、エージェントが参照するプロセス情報を保つことを掲げている。ワークスペースでエージェント、テーブル、ファイルを扱い、実行状況を確認できる。

## 依存関係

- セルフホストのセットアップにはNode.js 20以上とDockerが必要。

## 実行条件

- README記載のセルフホスト手順は `npx sim-setup`。クラウド版はsim.aiでサインアップして利用する手順が示されている。デスクトップアプリはmacOS 12以上で、Apple SiliconとIntelに対応すると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- セルフホストする場合はNode.js 20以上とDockerを用意し、`npx sim-setup` を実行する。CLIは `bun add --global sim` の後に `sim login`。MCPクライアントからSim Cloudへ接続する例として、`codex mcp add sim --url https://mcp.sim.ai/mcp` が掲載されている。

## 変更履歴

- 2027-01-01: 初回登録
