---
name: "Unslop Godot"
genre: "coding-agent"
url: "https://github.com/DeadInternetStudios/unslop-godot"
repo: "DeadInternetStudios/unslop-godot"
license: "MIT"
stars: 1349
language: "JavaScript"
created: "2026-12-03"
updated: "2026-12-20"
forks: 22
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3937
archived: false
flags: ["unverified"]
risk_notes: "READMEにある検出例や効果は配布者の説明。独立した実用性・再現性の確認はしていない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2134312841754632246"]
fetched_at: "2026-12-21T18:04:46.635672+00:00"
---

# Unslop Godot

## 出来ること

- READMEでは、Godotのスクリプト、シーン、プロジェクト設定をオフラインでスキャンし、Codex、Claude Code、Cursorから利用できると説明されています。問題の確認や修正案のプレビュー、Godotを使ったシーンのテスト手順も掲載されています。これらの機能・効果はREADME上の配布者の説明です。

## 目的・背景

- READMEは、AIエージェントが修正を「直った」と判断する前にゲームをテストし、Godotのエラーを直接読めるようにすることを目的として説明しています。

## 依存関係

- README記載のクイックスタートではNode.js 20以上とGitが必要です。パッケージのインストールは不要と記載されています。ゲームを実行するには、そのゲームが使うGodotのバージョンを別途インストールします。

## 実行条件

- READMEの手順は、Godotプロジェクトのproject.godotがあるフォルダでターミナルを開いて実行します。READMEではスキャナーはオフラインで動作すると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：
```sh
git clone --depth 1 https://github.com/DeadInternetStudios/unslop-godot.git ../unslop-godot
node ../unslop-godot/skills/unslop-godot/scripts/unslop.mjs init --copy --codex --workspace .
```
Claude Codeでは`--codex`を`--claude`に、Cursorでは`--cursor`に置き換えるとREADMEにあります。インストール後はゲームフォルダで新しいチャットを開始し、確認したい問題をエージェントに依頼します。

## 変更履歴

- 2026-12-22: 初回登録
