---
name: "Claude 3D Shorts"
genre: "3d-motion"
url: "https://github.com/CodeAndroid1590/claude-3d-shorts"
repo: "CodeAndroid1590/claude-3d-shorts"
stars: 2
forks: 0
open_issues: 0
size_kb: 150
language: "JavaScript"
created: "2026-12-24"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136537463393022148"]
fetched_at: "2026-12-26T04:23:45.915498+00:00"
---

# Claude 3D Shorts

## 出来ること

- READMEによると、短い指示からBlenderシーンを作成し、キャラクターの動きや複数のカメラショットを含む短編アニメーションを制作するClaude Code向けスキル。コンタクトシートでフレームを確認するツールと、再開可能なEEVEEレンダースクリプトが含まれる。縦向き・横向きの出力にも対応すると説明されている。これらはREADMEの説明であり、独立した動作確認はしていない。

## 目的・背景

- READMEでは、短い指示からBlenderシーンを作成し、プレビューを確認して修正した後に最終レンダーを行う用途として紹介されている。最初の作例について、Claude Opus 5.6で29分、GPUのないノートPCでレンダーに約2時間かかったと作者が記載している。

## 依存関係

- README記載の必要ソフトはClaude Code、Blender、Node.js、FFmpeg。Claude CodeにはPro以上の有料Claudeプランが必要と記載されている。

## 実行条件

- READMEではBlender 5.2をWindowsでテストしたと記載。インストール手順はWindows、macOS、Linuxのターミナルで使えると説明されており、Blenderを通常と異なる場所にインストールした場合はBLENDER環境変数にフルパスを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Blender、Node.js、FFmpegをインストールする。2. リポジトリをClaude Codeのスキルフォルダ`$HOME/.claude/skills/claude-3d-shorts`へcloneする。3. 空のフォルダでClaude Codeにスキルを指定して短い場面の指示を出す。生成されたシーンをコンタクトシートで確認・修正し、Claude Codeが案内するレンダーコマンドを実行する。

## 変更履歴

- 2026-12-26: 初回登録
