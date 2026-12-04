---
name: "Guizang PPT Skill"
genre: "coding-agent"
url: "https://github.com/op7418/guizang-ppt-skill"
repo: "op7418/guizang-ppt-skill"
license: "AGPL-3.0"
stars: 30611
language: "HTML"
created: "2026-04-23"
updated: "2026-10-30"
forks: 2100
open_issues: 52
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 5567
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/Y0urDumble/status/2120197632500887856"]
fetched_at: "2026-11-30T00:30:52.206321+00:00"
---

# Guizang PPT Skill

## 出来ること

- Claude Code / CodexなどのAgent環境で、単一HTMLファイルの横向きスライド、PPT用画像、多平台向けカバーを作成するスキル。READMEでは電子雑誌風とスイス国際主義風の2種類のビジュアルシステム、左右移動、複数のレイアウト、演者モード、リハーサル機能を説明しています。Codexでは画像生成を任意で利用できます。

## 目的・背景

- 作者は、オフラインの発表などで得た知見をスキルにまとめ、AgentがHTML / CSSを直接読み書きしてプレゼンを作成・修正できるワークフローとして紹介しています。

## 依存関係

- READMEは、プレゼン本体が単一のHTMLファイルで、ビルドやサーバーを必要とせずブラウザーで開けると説明しています。Codexでの画像生成は任意機能として記載されています。

## 実行条件

- Claude Code / Codexでの利用を案内しています。CursorなどのローカルAgentでは、ファイルの読み書きとshellコマンド実行が必要と説明しています。生成したHTMLはブラウザーで開きます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンドで導入します: `npx skills add https://github.com/op7418/guizang-ppt-skill --skill guizang-ppt-skill`。導入後、スタイルやページ数、画像の要否をAgentに伝えて作成を依頼します。

## 変更履歴

- 2026-12-04: 初回登録
