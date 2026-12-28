---
name: "/awwwards"
genre: "coding-agent"
url: "https://github.com/juliobsz/skills"
repo: "juliobsz/skills"
license: "MIT"
stars: 2108
language: "JavaScript"
created: "2026-10-12"
updated: "2026-12-23"
forks: 109
open_issues: 2
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 40
size_kb: 1264
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Chenfacai0/status/2125245304110997817"]
fetched_at: "2026-12-28T03:42:56.903227+00:00"
---

# /awwwards

## 出来ること

- READMEによると、/awwwardsは短い依頼からWebサイトを制作するエージェントスキル。複数のコンセプト案を評価し、配色・フォント・グリッド・動きの方針をDESIGN.mdにまとめてから制作する。READMEは、偽の受賞歴や指標を作らず、実在情報がない箇所をプレースホルダーとして明示すると説明している。

## 目的・背景

- READMEでは、汎用的な見た目になりやすいサイト制作依頼に対し、コンセプト立案とデザインシステムの定義を含む制作工程を提供する目的が示されている。品質評価や各工程の効果はREADMEの説明であり、ここでは独立に検証していない。

## 依存関係

- skills CLI経由で導入する場合はNode 22.20以上が必要。補助スクリプトはNode 20以上。スクリーンショットとOG画像生成には対象サイトのプロジェクト内のPlaywright、アクセシビリティ検査にはaxe-coreが必要で、スキルが必要時に開発依存関係として導入するとREADMEにある。画像を読めるモデルが必要。デプロイする場合に限りVercel、Netlify、Cloudflareのいずれかのアカウントが必要と記載されている。

## 実行条件

- README記載の導入例は `npx skills add juliobsz/skills -g`。導入後、新しいエージェントセッションを開いて `/awwwards` を実行するか、Webサイト制作を依頼する。READMEはClaude Code、Codex、Cursorなど複数のエージェントをskills CLIが検出すると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node 22.20以上の環境で `npx skills add juliobsz/skills -g` を実行する。
2. 新しいエージェントセッションを開く。
3. `/awwwards` と入力するか、作りたいサイトを短く依頼する。

## 変更履歴

- 2026-12-28: 初回登録
