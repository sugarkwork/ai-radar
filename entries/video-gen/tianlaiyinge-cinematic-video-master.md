---
name: "Cinematic Video Master"
genre: "video-gen"
url: "https://github.com/tianlaiyinge/cinematic-video-master"
repo: "tianlaiyinge/cinematic-video-master"
stars: 102
forks: 14
open_issues: 1
size_kb: 446
language: "unknown"
created: "2026-12-03"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/Cameronuw5t/status/2134833918503526878"]
fetched_at: "2026-12-21T08:19:48.386867+00:00"
---

# Cinematic Video Master

## 出来ること

- 作者の説明では、自然言語の指示から演技、照明、カメラ移動を設計し、Museの動画生成ツールに渡す。プロンプトや絵コンテのみの出力も指定できる。

## 目的・背景

- 映像の演出と生成指示を整理するSkill。作者によれば Mason Mosen の muse-video-prompt-skill を基に独立開発し、六段式テンプレート、カメラ表現、分割計画、品質確認の流れを継承している。

## 依存関係

- READMEではスクリプトや追加依存関係は不要とされる。SKILL.md、references/visual-language.md、references/directing.md の相対配置を保持する。

## 実行条件

- Muse Video 2で生成する場合、利用可能な入口によってクリップの長さが異なる。README記載の範囲は4〜30秒。人物の一貫性、カット位置、音声同期は生成後に確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. cinematic-video-master フォルダーに SKILL.md と references/ 配下の2ファイルを配置する。既存の導入先はバックアップする。2. 希望する場面を自然言語で指定する。3. 生成を省く場合は「プロンプトのみ」「絵コンテのみ」と指定する。

## 変更履歴

- 2026-12-22: 初回登録
