---
name: "Hermes Workstation OS"
genre: "agent-framework"
url: "https://github.com/CoeusInstitute/hermes-workstation-os"
license: "unknown"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はMITと述べるが、対象リポジトリのREADMEはMITNC-1.0と表記している。LICENSE本文の条件は添付資料では確認できない。 元投稿はMITと記載しているが、READMEのバッジはMITNC-1.0。LICENSE本文は添付資料に含まれず、具体的な利用条件は未確認。既存バックエンドやSQLite会話データの共有について、添付範囲では詳細な接続条件を確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "CoeusInstitute/hermes-workstation-os"
stars: 21
forks: 0
open_issues: 0
size_kb: 21038
language: "TypeScript"
created: "2026-12-15"
updated: "2026-12-24"
archived: false
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/TiagerBao/status/2133415659271033243"]
fetched_at: "2026-12-25T06:51:41.750634+00:00"
---

# Hermes Workstation OS

## 出来ること

- Hermes Agent向けの3カラムのデスクトップ操作画面。READMEでは、セッション一覧、Chromiumブラウザー、3D知識グローブ、Model Lab、Obsidian vault閲覧、Office・メディア閲覧、PowerShell、ライブチャット、並列サブエージェント、2×2のメトリクス表示を紹介している。

## 目的・背景

- Windows 11でHermes Agentを日常的に操作する際、複数の画面や作業を一つのワークスペースに表示することを目的としたUI。READMEでは標準のhermes-desktopとの画面構成の違いを説明している。

## 依存関係

- Hermes Agent向け。READMEはElectron 44、React、Three.js、WebGPUを技術構成として示し、PowerShell、Obsidian、OpenRouterとの統合機能を紹介している。必須依存と任意連携の詳細は添付範囲では確定できない。

## 実行条件

- READMEの対象環境はWindows 11 x64。既存のHermes Agent環境との併用を想定した導入例がある。ライセンスバッジはMITNC-1.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのEasy Installには、Hermes AgentのセッションにリポジトリURLを渡し、構成と安全性を確認してからローカル導入する依頼文がある。既存のHermes Desktopを残し、設定やプラグインを上書きしないよう指示している。実際の導入コマンドは添付範囲にない。

## 変更履歴

- 2026-12-25: 初回登録
