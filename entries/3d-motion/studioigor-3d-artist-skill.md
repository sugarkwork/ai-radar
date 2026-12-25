---
name: "3d-artist-skill"
genre: "3d-motion"
url: "https://github.com/studioigor/3d-artist-skill"
repo: "studioigor/3d-artist-skill"
stars: 37
forks: 3
open_issues: 0
size_kb: 190
language: "unknown"
created: "2026-12-15"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/dextune/status/2133359017598545944"]
fetched_at: "2026-12-25T08:35:12.045562+00:00"
---

# 3d-artist-skill

## 出来ること

- 作者の説明では、参照画像からBlenderの3D環境やキャラクターを制作し、レンダーを参照画像と比較するためのエージェント向けスキル。配布内容は指示文のみ。スクリプト、アドオン、モデルは同梱されない。

## 目的・背景

- CodexまたはClaude Codeに参照画像を渡し、Blenderでの制作と画像比較を進めるために使う。

## 依存関係

- 画像を閲覧できるエージェントが必要。シーン編集や新規レンダーにはエージェントからBlenderへアクセスできる必要がある。

## 実行条件

- 既存レンダーの講評には画像対応のチャットを使用できる。シーン編集・新規レンダーにはBlenderへのアクセスが必要。手動導入先はCodexでは `~/.agents/skills/3d-artist/`、Claude Codeでは `~/.claude/skills/3d-artist/`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. CodexまたはClaude Codeに `Install the 3d-artist skill from https://github.com/studioigor/3d-artist-skill` と送る。
2. 参照画像を添付する。
3. Codexでは `$3d-artist Create a 3D environment in Blender from this reference.`、Claude Codeでは `/3d-artist Create a character in Blender from this reference.` と送る。

## 変更履歴

- 2026-12-25: 初回登録
