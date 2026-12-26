---
name: "Hatchet"
genre: "agent-framework"
url: "https://github.com/hatchet-dev/hatchet"
repo: "hatchet-dev/hatchet"
stars: 8508
forks: 574
open_issues: 55
size_kb: 255135
language: "Go"
created: "2023-12-15"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2136819507733598261"]
fetched_at: "2026-12-26T14:23:48.612664+00:00"
---

# Hatchet

## 出来ること

- バックグラウンドタスクやAIエージェント、長時間ワークフローの実行を管理する。READMEには、タスクの自動リトライ、将来時刻のスケジュール、イベント・Webhook起動、失敗から回復できるdurable tasks、DAG、監視・ログ機能が挙げられている。これらは公式READMEの機能説明であり、ここでは独立した実機検証をしていない。

## 目的・背景

- タスク実行とワークフローをまとめて管理するオーケストレーション基盤。READMEは、タスク実行と可観測性の耐久レイヤーにPostgresを使い、セルフホストしやすい設計だと説明している。

## 依存関係

- ローカル起動のREADME記載手順ではDockerが必要。

## 実行条件

- READMEはPython、TypeScript、Go、Rubyで書かれたアプリケーションをサポートすると説明している。ローカル起動の最短手順はmacOS、Linux、WSL向けで、Dockerの事前インストールが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCLI手順は、`curl -fsSL https://install.hatchet.run/install.sh | bash`、`hatchet --version`、`hatchet server start`。この手順はインストールスクリプトを取得して実行するため、ここでは実行していない。

## 変更履歴

- 2026-12-26: 初回登録
