---
name: "Banana Claude"
genre: "image-gen"
url: "https://github.com/AgriciDaniel/banana-claude"
repo: "AgriciDaniel/banana-claude"
license: "MIT"
stars: 1347
language: "Python"
created: "2026-03-13"
updated: "2026-12-25"
forks: 292
open_issues: 8
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 8
size_kb: 28353
archived: false
flags: ["unverified"]
risk_notes: "画像生成・編集は有料のGemini APIを使い、課金が有効なGoogle AIプロジェクトとAPIキーが必要。READMEは出力の一貫性、綴り、形状、権利確認などを保証しないと明記。実機での独立検証は未実施。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131662840637341999"]
fetched_at: "2026-12-27T12:35:55.853247+00:00"
---

# Banana Claude

## 出来ること

- Claude CodeからGemini画像の生成、編集、継続制作、最大3プロンプト×3モデル経路の比較、出力レビューを行う。READMEによると、Nano Banana 2.1（既定）、Nano Banana 2 Lite、Nano Banana Proを利用し、非推奨のNano Banana 2は512ドラフト用に残されている。

## 目的・背景

- 自然言語の制作依頼を、プロンプト・モデル・データ設定・出力先・概算を事前に確認できるGemini画像ワークフローにする。生成結果は自動的に正しい、または本番利用可能とは扱わず、出力画像を確認する流れをREADMEが案内している。

## 依存関係

- Claude Code 2.1.199以降、PATH上のPython 3.11以降、課金が有効なGoogle AIプロジェクトのGemini APIキーが必要。

## 実行条件

- 画像生成・編集はLinuxとmacOSで動作するとREADMEに記載。ネイティブWindowsは未対応で、WSLの利用を案内。プラグインは初期状態で無効。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeで `/plugin marketplace add AgriciDaniel/banana-claude`、`/plugin install banana-claude@banana-claude-marketplace`、`/plugin enable banana-claude@banana-claude-marketplace`、`/reload-plugins` を実行し、`/banana-claude:banana generate ...` の形式で依頼する。READMEでは、オフラインで計画を作成し内容を確認した後、有料リクエストを承認する手順を示している。

## 変更履歴

- 2026-12-27: 初回登録
