---
name: "Apple Design Skill"
genre: "prompt-design"
url: "https://github.com/dickwu/apple-design-skill"
repo: "dickwu/apple-design-skill"
stars: 9390
forks: 706
open_issues: 0
size_kb: 1156
language: "JavaScript"
created: "2026-02-27"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 81
commits_90d: 95
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/naka_1717/status/2135669245086470529"]
fetched_at: "2026-12-23T12:01:19.119100+00:00"
---

# Apple Design Skill

## 出来ること

- UIのアクセシビリティ、配色、タイポグラフィ、ナビゲーション、操作性をレビューする。指摘には問題・根拠となるガイドライン・フレームワークに合わせた修正案を含める。コード監査やデザイン改善モードもREADMEに記載されている。

## 目的・背景

- AppleのHuman Interface Guidelinesを参照し、プラットフォームの慣習に沿ったUI改善を支援する独立プロジェクト。Appleの公式製品ではない。

## 依存関係

- CLIによる導入にはnpxとskills CLIを使用する。手動導入やプラグイン経由の導入方法も記載されている。配布方式によって参照資料やスクリプトの同梱範囲が異なる。

## 実行条件

- READMEはClaude Code、Codex、Cursorなどへの導入方法を案内している。Flutter、React Native、Tauri、Electron、SwiftUI、UIKit、AppKit向けの指摘を想定する。マーケットプレイス版にはスクリプトやAppleのガイドライン本文は含まれない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対象プロジェクトで `npx skills add dickwu/apple-design-skill` を実行する。
2. エージェントに対象画面を指定し、「AppleのHIGに照らしてレビューして」と依頼する。
3. 指摘の根拠となるガイドラインと修正案を確認する。Codex専用なら `npx skills add dickwu/apple-design-skill -a codex` を使用できる。

## 変更履歴

- 2026-12-23: 初回登録
