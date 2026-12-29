---
name: "anti-slop"
genre: "coding-agent"
url: "https://github.com/miqdadbadjuber/anti-slop"
repo: "miqdadbadjuber/anti-slop"
license: "MIT"
stars: 12009
language: "Python"
created: "2026-08-07"
updated: "2026-12-28"
forks: 800
open_issues: 1
commits_30d: 38
commit_cadence: "daily"
commits_90d: 94
size_kb: 10458
archived: false
flags: ["unverified"]
risk_notes: "READMEの前後比較や効果の説明は作者による提示で、独立した実機検証ではありません。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/GitTrend0x/status/2137511548037865937"]
fetched_at: "2026-12-29T01:49:50.480963+00:00"
---

# anti-slop

## 出来ること

- AIコーディングエージェントがUI、Webページ、利用者向け文章、コードコメントを生成・編集・レビューする際に参照するルール集。READMEでは40のルールを3段階に分け、Liveliness Toolkit、PASS/FAILレポート、必要に応じて読み込む7つのスキルを含むと説明している。色・フォント・レイアウトを指定するスタイルガイドではなく、視覚的な方向性はDESIGN.mdで与える設計。

## 目的・背景

- READMEは、生成物にありがちな定型的なUI・文章・コードを避けるためのフィルターとして紹介している。作者の説明では、antislop単体でデザインの方向性を作ることはなく、出荷予定のUI作業ではDESIGN.mdを必須としている。README掲載の前後比較は作者が示した例であり、効果の独立検証を示すものではない。

## 依存関係

- 推奨インストーラーはnpx antislop-ai。READMEはNode.js 20.12以上と記載している。

## 実行条件

- READMEには、プロジェクト内または全体へのインストール先と、使用するエージェントを選ぶインストーラーが記載されている。Claude Code、Antigravity、Codex向けのプラグイン導入手順も掲載。利用するエージェントごとに導入方法が異なるため、READMEの該当手順を確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の推奨手順は、ターミナルで `npx antislop-ai` を実行し、導入するスキル、インストール先、利用エージェントを選ぶこと。READMEには `npx skills add miqdadbadjuber/anti-slop` を使う方法もある。

## 変更履歴

- 2026-12-29: 初回登録
