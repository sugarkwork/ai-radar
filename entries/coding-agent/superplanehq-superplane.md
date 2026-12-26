---
name: "SuperPlane"
genre: "coding-agent"
url: "https://github.com/superplanehq/superplane"
repo: "superplanehq/superplane"
license: "unknown"
stars: 10704
language: "Go"
created: "2025-05-07"
updated: "2026-12-26"
forks: 770
open_issues: 494
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 587003
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132488436095566068"]
fetched_at: "2026-12-26T15:42:51.309539+00:00"
---

# SuperPlane

## 出来ること

- コーディングエージェント、ソース管理、CI、レビューシステムを反復可能なワークフローに接続し、エージェントの計画・実装・検証を各段階で進める。ワークフローには段階、指示、チェック、承認点を定義でき、失敗したチェックの出力をエージェントに戻して再実行する構成も説明されています。実行履歴、成果物、プルリクエスト、コストを確認できます。これらはREADMEに記載された機能説明で、独立した動作検証はしていません。

## 目的・背景

- チーム独自の開発工程をエージェントの周囲に組み立て、利用するツールを維持したまま、作業の選定・検証条件・リリース判断をチーム側で管理するための自動化エンジンです。

## 依存関係

- READMEでは、コーディングエージェント、ソース管理、CI、レビューシステムとの接続を説明しています。特定の依存パッケージ一覧はREADMEに記載されていません。

## 実行条件

- READMEによると、オープンソースエンジンはLinux VM上でDocker Composeを使ってセルフホストできます。KubernetesでAWS、Azure、Google Cloudにデプロイする選択肢はSuperPlane Enterprise向けで、Enterpriseライセンスが必要です。詳細な要件はセルフホストガイドへの案内にとどまり、ここでは確認できていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のSuperPlane Cloud利用手順は、ワークスペースを作成し、GitHubリポジトリと課題の取り込みを接続し、対象タスクを選んで開始し、実装・検証後のプルリクエストをレビューする流れです。セルフホストではLinux VM上のDocker Composeを選べます。

## 変更履歴

- 2026-12-26: 初回登録
