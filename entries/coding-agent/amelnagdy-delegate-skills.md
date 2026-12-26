---
name: "delegate-skills"
genre: "coding-agent"
url: "https://github.com/amElnagdy/delegate-skills"
repo: "amElnagdy/delegate-skills"
license: "MIT"
stars: 2943
language: "JavaScript"
created: "2026-06-14"
updated: "2026-12-23"
forks: 241
open_issues: 23
commits_30d: 50
commit_cadence: "daily"
commits_90d: 100
size_kb: 2923
archived: false
flags: ["unverified"]
risk_notes: "書き込み権限やサンドボックスの有無は委譲先CLIと設定によって異なる。READMEの説明に基づく登録で、個々の環境での動作は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132402919962288342"]
fetched_at: "2026-12-26T18:27:57.634191+00:00"
---

# delegate-skills

## 出来ること

- READMEでは、導入済みの実装CLIを検出して `feature`、`tests`、`ui` などの作業レーンに割り当て、レーンまたはCLIを指定して作業を委譲できると説明している。委譲後は差分のレビューとコミットを利用者が行う構成。

## 目的・背景

- タスクごとに適した実装CLIへ作業を振り分けるためのスキル群。READMEは、セットアップ用スキルが利用可能なCLIを検出してレーン案を提示し、承認後に設定を書く一方、作業自体はディスパッチしないと説明している。

## 依存関係

- READMEの導入例は `npx skills add amElnagdy/delegate-skills`。委譲先として使うCLIは各自の環境にインストール済みであることが前提とされている。

## 実行条件

- READMEに掲載されたCLIごとに実行フラグや権限モードが異なる。例としてCodexは `--sandbox workspace-write`、読み取り専用は `--read-only`。一部CLIはサンドボックスや権限モードがない、または読み取り専用がベストエフォートと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add amElnagdy/delegate-skills` で追加する。2. オーケストレーターに `$delegate-setup` を使い、インストール済みCLIを検出して `feature`、`tests`、`ui` 用の構成を作るよう依頼する。3. 提示された設定を確認して承認する。4. 対応する `*-delegate` スキルでレーンまたはCLIを指定して委譲する。

## 変更履歴

- 2026-12-26: 初回登録
