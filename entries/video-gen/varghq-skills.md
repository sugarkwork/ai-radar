---
name: "vargHQ/skills"
genre: "video-gen"
url: "https://github.com/vargHQ/skills"
repo: "vargHQ/skills"
license: "MIT"
stars: 137
language: "Python"
created: "2026-01-22"
updated: "2026-12-21"
forks: 25
open_issues: 10
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 100
size_kb: 6308
archived: false
flags: ["unverified"]
risk_notes: "元投稿の「Code 3d Explainer」という名称や、事実シート作成・サブエージェントによる検証の手順は、提示されたREADME部分では確認できません。READMEにはFable 5.2動画向けの blender-code-film スキルと解説へのリンクがありますが、投稿の個別説明との同一性や具体的な3D解説手順は未確認です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Rucyinthefire/status/2124993380245819436"]
fetched_at: "2026-12-27T18:23:35.514260+00:00"
---

# vargHQ/skills

## 出来ること

- READMEは85本のオープンソースエージェントスキルを掲げ、UGC広告、商品動画、ミュージックビデオ、キャラクター動画、字幕、モーショングラフィックス、FFmpeg編集などの例を紹介しています。Fable 5.2動画の例では blender-code-film スキルと関連ガイドへのリンクがあります。

## 目的・背景

- 動画制作の依頼をエージェントスキルで実行し、完成したMP4などを作るためのスキル集としてREADMEで説明されています。

## 依存関係

- READMEには、プロバイダーのAPIキーを使う例と、HyperFrames・Remotion・FFmpegを使う無料・ローカルの例があります。個々のスキルで必要な依存関係は各スキルの説明に従います。

## 実行条件

- README記載の導入例は npx skills add vargHQ/skills です。対応エージェント例として Claude Code、Codex、Grok、Cursor、Gemini CLI、GitHub Copilot、OpenCode が挙げられています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 全体から選ぶ場合は `npx skills add vargHQ/skills`、Codexに caption-styles を追加する例は `npx skills add vargHQ/skills --skill caption-styles -a codex` です。

## 変更履歴

- 2026-12-27: 初回登録
