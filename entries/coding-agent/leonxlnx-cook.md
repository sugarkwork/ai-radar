---
name: "cook"
genre: "coding-agent"
url: "https://github.com/Leonxlnx/cook"
repo: "Leonxlnx/cook"
stars: 1274
forks: 94
open_issues: 1
size_kb: 28
language: "JavaScript"
created: "2026-10-31"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 3
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/0xCarrera/status/2136235598083981460"]
fetched_at: "2026-12-25T01:54:14.177303+00:00"
---

# cook

## 出来ること

- Claude CodeやCodex向けのスキル。参照画像をショットごとに整理し、制作、静止画レンダリング、比較、評価、修正を反復する手順を提供する。READMEでは3D世界、映像、ゲーム、UIなどを用途として挙げている。各ラウンドで静止画を提示し、最終動画は利用者の承認後にレンダリングする設計。

## 目的・背景

- 参照画像を最低品質基準として、構図、照明、色、素材、細部、動きを評価する。READMEでは独立した文脈の批評エージェントによる評価と利用者による採点の調整を説明している。作者は制作例を掲載しているが、品質向上の程度は独立実測されていない。

## 依存関係

- 比較画像生成スクリプトにはNode.js 18以上とPATH上のffmpegが必要。それ以外はMarkdownとREADMEに記載されている。導入方法としてskills CLIまたは手動配置が案内されている。

## 実行条件

- Claude Codeでは ~/.claude/skills/cook、Codex CLIでは ~/.codex/skills/cook に手動配置できる。READMEにOSの明示的な指定はない。利用可能な実行時間やGPU条件に応じたレンダリング方針を設定する設計。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add Leonxlnx/cook` で導入する。
2. 参照画像を添付し、Claude Codeでは `/cook`、Codexでは `$cook` に制作対象と要望を続けて送る。
3. 初回の質問に回答し、各ラウンドの静止画を確認する。
4. 最終動画が必要な場合は静止画を承認する。

## 変更履歴

- 2026-12-25: 初回登録
