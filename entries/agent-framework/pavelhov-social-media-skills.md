---
name: "Social Media Skills"
genre: "agent-framework"
url: "https://github.com/pavelhov/social-media-skills"
flags: ["unverified"]
risk_notes: "READMEの導入コマンドは social-media-skills/skills を参照しており、対象の pavelhov/social-media-skills との同一性は確認できない。導入先の指定には注意が必要。"
repo: "pavelhov/social-media-skills"
stars: 51
forks: 13
open_issues: 0
size_kb: 1696
language: "Shell"
created: "2026-09-01"
updated: "2026-10-05"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Manorgw/status/2134503307658076505"]
fetched_at: "2026-12-21T10:16:22.577519+00:00"
---

# Social Media Skills

## 出来ること

- ブランド情報と文体ガイドを基に、SNSの企画、投稿文、動画台本、画像制作指示、投稿予約、分析を支援するとREADMEは説明している。投稿には利用者の明示的な承認が必要とされる。

## 目的・背景

- SNS運用の各工程をAgent Skills形式のMarkdownで整理し、企画から制作、公開、分析への引き継ぎに利用する。

## 依存関係

- 利用するエージェントのSkills読み込み機能が必要。ClaudeアプリへのZIP登録にはコード実行設定が必要とREADMEに記載されている。

## 実行条件

- ブランドごとに専用フォルダーを用意する。Claude Code、OpenClaw、Hermes Agentなどへの配置方法が記載されている。OS要件はREADME抜粋では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 使用するエージェントのSkillsディレクトリに対象のスキルフォルダーを配置する。\n2. ブランド専用フォルダーで「Set up my brand profile.」と依頼する。\n3. 「build my voice guide」で文体ガイドを作る。\n4. 「Build my content pillars and a two-week content calendar.」で企画する。\n5. 「Write this week's posts.」で下書きを作る。\n6. 「Schedule them.」で予約内容を確認し、承認する。

## 変更履歴

- 2026-12-22: 初回登録
