---
name: "Hermes Field Kit"
genre: "agent-framework"
url: "https://github.com/asimons81/hermes-field-kit"
repo: "asimons81/hermes-field-kit"
license: "Apache-2.0"
stars: 129
language: "Python"
created: "2026-07-20"
updated: "2026-12-27"
forks: 12
open_issues: 1
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 985
archived: false
flags: ["unverified"]
risk_notes: "「実際のワークフローで繰り返し使用」「再現可能」などの品質説明はリポジトリ作者の記述で、独立した動作検証は未実施。提供されたREADME本文は末尾が途中で切れている。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2137398217482306000"]
fetched_at: "2026-12-28T05:52:37.675300+00:00"
---

# Hermes Field Kit

## 出来ること

- Hermes Agentで使う再利用可能なスキルを収録。READMEには、環境移行、ゲートウェイ診断、プロフィール監査、トークン利用監査、更新障害調査などのスキルが掲載されています。

## 目的・背景

- READMEでは、実際のタスクを解決し、実ワークフローで使用され、他者がリポジトリから意図した動作を再現できることを安定版スキルの採用基準として説明しています。これは作者が示す方針・説明です。

## 依存関係

- 個々のスキルごとにプラットフォーム要件やツール要件を示す方針がREADMEにあります。各スキルの具体的な依存関係は、提供されたREADME本文だけでは確認できません。

## 実行条件

- README記載のインストール例は `hermes skills inspect` と `hermes skills install` を使います。インストール後は、既存セッションでスキル検出がキャッシュされる場合があるため、新しいHermesセッションを開始するよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 例: `hermes skills inspect asimons81/hermes-field-kit/hermes-stack-doctor` で確認し、`hermes skills install asimons81/hermes-field-kit/hermes-stack-doctor --yes` でインストールします。ほかの収録スキルにもスキル名を置き換えて使う手順がREADMEにあります。

## 変更履歴

- 2026-12-28: 初回登録
