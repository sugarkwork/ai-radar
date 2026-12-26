---
name: "UI Anti Slop Codex"
genre: "coding-agent"
url: "https://github.com/victorbenazzi/ui-anti-slop-codex"
repo: "victorbenazzi/ui-anti-slop-codex"
license: "MIT"
stars: 0
language: "unknown"
created: "2026-07-07"
updated: "2026-07-07"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 23
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2136756114490314891"]
fetched_at: "2026-12-26T23:10:05.121283+00:00"
---

# UI Anti Slop Codex

## 出来ること

- Codexなどのコーディングエージェントに、既存UIの確認、画面種別の分類、参照方針を含むVisual Contractの宣言、契約に沿った実装、可能な場合のブラウザーまたはスクリーンショット確認を促す。CRUD画面の作成方法やDESIGN.mdの扱いも定めている。これはREADMEに記載されたスキルの機能で、実装結果の品質を独立に確認したものではない。

## 目的・背景

- READMEでは、汎用的な画面パターンや未確認のボタン・表・モバイルレイアウトなどを避け、画面の用途とデザイン方針を明確にしてから実装するためのスキルと説明している。

## 依存関係

- READMEに一般的な必須依存関係の一覧はない。インストール方法としてskills.sh CLI、Codexのskill-installer、手動コピーを掲載。DESIGN.mdを変更する場合の任意手順としてGoogle Labsのlintコマンドを記載している。

## 実行条件

- Codex向けに設計され、SKILL.md形式に対応する他のエージェントでも読めるとREADMEに記載。インストール後にエージェントの再起動が必要な場合がある。ブラウザーまたはスクリーンショット確認は可能な環境で行う手順として説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npx skills add victorbenazzi/ui-anti-slop-codex` などREADME記載の方法で導入する。2. エージェントに `$ui-anti-slop-codex` を指定するか、UI作業で使うようプロンプトに記す。3. Visual Contractと既存のDESIGN.md等に沿って作業し、環境が対応する場合はブラウザーまたはスクリーンショットで確認する。

## 変更履歴

- 2026-12-26: 初回登録
