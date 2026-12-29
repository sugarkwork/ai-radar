---
name: "Blotato Free Claude Skills"
genre: "coding-agent"
url: "https://github.com/Blotato-Inc/blotato-skills"
repo: "Blotato-Inc/blotato-skills"
license: "unknown"
stars: 243
language: "Shell"
created: "2026-07-08"
updated: "2026-11-23"
forks: 50
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 60
archived: false
flags: ["unverified"]
risk_notes: "READMEはスキルがContentSkills by Blotatoへ移転したと明記し、新規導入には移転先リポジトリを使うよう案内している。このリポジトリの現行性や各スキルの実用性は独立確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/falconhere1/status/2130698247207276569"]
fetched_at: "2026-12-29T02:48:06.750579+00:00"
---

# Blotato Free Claude Skills

## 出来ること

- READMEでは、content-coach、brand-brief、post-writer、post-grader、post-scheduler、repurpose、viral-hooks、generateの8スキルを案内している。投稿作成、下書き評価、Blotato経由の投稿予約、既存記事の再利用、フック案の利用、静止画から動画を作ってBlotatoへ渡すワークフローが記載されている。

## 目的・背景

- READMEは、白紙の状態からソーシャル投稿の作成・予約までをClaudeとの会話で進めるためのClaude Codeプラグインマーケットプレイスと説明している。スキルファイルはBlotatoヘルプのソースページから生成され、変更はヘルプ側で行うよう案内されている。

## 依存関係

- README記載の導入方法はClaude Codeのプラグインコマンドを使う。generateスキルの説明にはkie.aiを通じた動画アニメーションとBlotatoへの引き渡しがある。その他の依存条件はREADMEに記載がない。

## 実行条件

- READMEではClaude Codeでマーケットプレイスを追加し、blotatoプラグインをインストールした後に /blotato を入力する手順を示している。claude.ai webまたはCoworkでファイルシステムにアクセスできない場合は、ヘルプページからZIPを取得し、SKILL.mdを個別にアップロードする方法を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで `/plugin marketplace add Blotato-Inc/blotato-skills`、続けて `/plugin install blotato@blotato-skills` を実行し、`/blotato` を入力する。READMEは更新時に `/plugin update` を案内している。なおREADMEには移転済みとの告知があり、新規導入先として別リポジトリを案内している。

## 変更履歴

- 2026-12-29: 初回登録
