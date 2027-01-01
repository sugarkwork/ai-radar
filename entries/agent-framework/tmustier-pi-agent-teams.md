---
name: "pi-agent-teams"
genre: "agent-framework"
url: "https://github.com/tmustier/pi-agent-teams"
repo: "tmustier/pi-agent-teams"
license: "MIT"
stars: 113
language: "TypeScript"
created: "2026-02-07"
updated: "2026-12-21"
forks: 19
open_issues: 17
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 9
size_kb: 677
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/GitTrend0x/status/2126209433537593848"]
fetched_at: "2027-01-01T22:20:05.683140+00:00"
---

# pi-agent-teams

## 出来ること

- Pi上で複数のチームメンバーを起動し、依存関係付きの共有タスクリスト、空きメンバーによるタスク自動取得、個別メッセージや全体通知を使って作業を調整できます。モデルから呼び出せるteams toolもあり、メンバー起動、タスク割当、メッセージ送信、ライフサイクル操作などに対応します。各メンバー用のGit worktreeやリーダー会話のコンテキスト複製は任意機能です。

## 目的・背景

- Claude Codeのagent teamsに相当するチーム作業の仕組みをPi拡張として提供します。READMEではMVP（コマンド操作とステータスウィジェット）と説明されています。

## 依存関係

- Piの拡張として使います。READMEにはnpm経由、開発用の直接読み込み、ローカルフォルダーからの導入方法があります。追加の依存パッケージについてREADMEの提示内容からは確認できません。

## 実行条件

- README記載の導入例は `pi install npm:@tmustier/pi-agent-teams`、または `pi -e ~/projects/pi-agent-teams/extensions/teams/index.ts` です。導入後にPiを通常起動し、`/team id` で確認する手順が示されています。OS要件や必要なPiのバージョンはREADMEの提示内容に記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:@tmustier/pi-agent-teams` で導入します。2. Piを起動し、`/team id` でチーム情報が表示されることを確認します。3. `/swarm build the auth module` のように依頼してチーム作業を始めます。手動操作では `/team spawn alice`、`/team task add ...`、`/team dm alice ...` などが使えます。

## 変更履歴

- 2027-01-01: 初回登録
