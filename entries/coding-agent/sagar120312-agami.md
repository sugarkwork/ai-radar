---
name: "Agami"
genre: "coding-agent"
url: "https://github.com/Sagar120312/agami"
flags: ["unverified"]
risk_notes: "READMEには60fps、アクセシビリティ、SEO、操作確認などの目標や機能説明があるが、独立した実測結果としては確認していない。"
repo: "Sagar120312/agami"
stars: 9
forks: 0
open_issues: 0
size_kb: 601
language: "Python"
created: "2026-12-09"
updated: "2026-12-17"
archived: false
license: "MIT"
commits_30d: 14
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/CY160909/status/2131600681543078197"]
fetched_at: "2026-12-27T12:35:18.117149+00:00"
---

# Agami

## 出来ること

- READMEによると、UI設計・レビュー・監査を行う agami-ui、Web向けインタラクティブ3Dを扱う agami-3d、アニメーションの計画と実装を扱う agami-motion の3つのスキルを提供する。対象エージェントの例として Claude、Codex、Cursor、Gemini CLI、OpenCode が挙げられている。

## 目的・背景

- 設計の方向性をコードより先に定める方針。READMEは、Product（対象と解決する課題）、Character（具体的な性格語）、World（場面や素材から決める配色と質感）、Moment（重点箇所）、Signature（製品固有の細部）の5項目を先に書くとしている。

## 依存関係

- READMEの推奨導入方法は `npx skills add Sagar120312/agami`。手動導入ではリポジトリをcloneしてスキルフォルダをエージェントのskillsフォルダへコピーする方法も記載されている。

## 実行条件

- READMEには推奨CLI導入に Node.js 18 以降が必要とある。エージェント側はスキルファイルを読み込めることが条件として説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add Sagar120312/agami` を実行する。2. CLIで導入先エージェントを選ぶ。3. デザイン作業を依頼し、必要なら `Use agami-ui ...`、`Use agami-3d ...`、`Use agami-motion ...` のようにスキル名を指定する。README記載の設計手順では、実装前にProduct、Character、World、Moment、Signatureの5項目で方向性を定める。

## 変更履歴

- 2026-12-27: 初回登録
