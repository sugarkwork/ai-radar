---
name: "Compose Skill (Compose Kit)"
genre: "coding-agent"
url: "https://github.com/Meet-Miyani/compose-skill"
repo: "Meet-Miyani/compose-skill"
license: "MIT"
stars: 305
language: "Shell"
created: "2026-03-14"
updated: "2026-11-08"
forks: 25
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 46
size_kb: 2390
archived: false
flags: ["unverified"]
risk_notes: "README記載のスコアや評価結果は作者が報告したもので、この確認では評価データや独立した再現結果を確認していない。READMEはDeepSeekの追加評価モデル群と他モデル群の比較には注意が必要としている。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/BIGBULLapp/status/2119564545387577594"]
fetched_at: "2026-11-26T09:18:39.659788+00:00"
---

# Compose Skill (Compose Kit)

> 出典の確認日時: 2026-11-26 09:18 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、Jetpack ComposeとCompose Multiplatformの開発を支援する7つのエージェントスキルを提供します。アーキテクチャ、機能実装、UI、データ層、プロジェクト設定、プラットフォーム対応などのガイダンスに加え、プロジェクト／機能テンプレートとCI用のシェルガードスクリプトが含まれます。READMEでは、7モデルを使った評価でスコアが改善したと報告していますが、ここでは独立検証していません。

## 目的・背景

- READMEでは、エージェントがコンパイル可能なComposeコードを書いても、状態の配置や画面ごとの実装パターン、エラー処理が一貫しなくなる課題に対し、共通のスタイルと必要な範囲だけを読む仕組みを提供すると説明しています。既存コードベースに一貫したパターンがある場合はそれに従い、移行案は別途提案する方針も記載されています。

## 依存関係

- 導入手段によって必要条件が異なります。README記載のnpx skills経由ではNode 22.20以上、gh skill経由ではGitHub CLI 2.90以上が必要です。

## 実行条件

- READMEはClaude Code、Codex、Cursor、OpenCode、GitHub Copilot、Gemini CLI、Antigravityなどでの利用を案内しています。Android StudioはQuail 1以降で、プロジェクトルートまたはホームディレクトリの.agent/skills/を読み込むと説明されています。導入はプロジェクト単位またはグローバル単位を選べます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのnpx手順では、プロジェクトのルートで `npx skills add Meet-Miyani/compose-skill --skill '*' -a codex` を実行します。グローバル導入では末尾に `-g` を付けます。別の対応エージェントを使う場合は `-a` の値を置き換えます。

## 変更履歴

- 2026-12-05: 初回登録
