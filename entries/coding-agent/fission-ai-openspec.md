---
name: "OpenSpec"
genre: "coding-agent"
url: "https://github.com/Fission-AI/OpenSpec"
repo: "Fission-AI/OpenSpec"
license: "MIT"
stars: 77832
language: "TypeScript"
created: "2025-08-05"
updated: "2026-12-25"
forks: 5317
open_issues: 279
commits_30d: 45
commit_cadence: "daily"
commits_90d: 100
size_kb: 15381
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Chenfacai0/status/2133207015745110283"]
fetched_at: "2026-12-25T19:34:18.576510+00:00"
---

# OpenSpec

## 出来ること

- 人間とAIがコードを書く前に要求仕様を確認し、変更ごとに提案、仕様、設計、タスクをMarkdownで管理する。探索、変更提案、タスクに沿った実装、変更のアーカイブに対応し、作業中に成果物を更新できる。チーム向けに、仕様と変更計画を別リポジトリで共有するStores機能も案内されている（ベータ）。

## 目的・背景

- AIコーディング支援では要求がチャット履歴だけに残ると曖昧になりやすいという課題に対し、コード着手前に人間とAIが仕様をすり合わせるための軽量な仕様レイヤーを提供する。

## 依存関係

- npmで導入する場合はNode.js 22.20.0以上が必要。READMEにはHomebrew、pnpm、yarn、bun、Nixなどの導入方法も案内されている。

## 実行条件

- macOS/Linuxでは公式インストールスクリプト、WindowsではPowerShell用スクリプト、またはnpmやHomebrewでCLIを導入し、対象プロジェクトで `openspec init` を実行する。利用には対応するAIコーディングツールが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLIを公式手順でインストールし、プロジェクト内で `openspec init` を実行する。未確定のアイデアは `/openspec-explore` で検討し、要件が決まっていれば `/openspec-propose <作りたいもの>` で提案・仕様・設計・タスクを作成する。対応ツールからタスクを実装し、完了後 `/openspec-archive-change` で変更をアーカイブする。

## 変更履歴

- 2026-12-25: 初回登録
