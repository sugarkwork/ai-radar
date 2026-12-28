---
name: "智析单词书（GPT Wordbook）"
genre: "other"
url: "https://github.com/nicejade/gpt-wordbook"
repo: "nicejade/gpt-wordbook"
license: "MIT"
stars: 238
language: "MDX"
created: "2025-12-31"
updated: "2026-12-26"
forks: 54
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 47819
archived: false
flags: ["unverified"]
risk_notes: "語彙データはGPT生成で、READMEは人手で確認・改善したと述べていますが、内容の正確性や学習効果は独立確認していません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/fhwofjow51260/status/2125564733743063418"]
fetched_at: "2026-12-28T21:09:32.596451+00:00"
---

# 智析单词书（GPT Wordbook）

## 出来ること

- 英単語の定義、発音記号、品詞、例文、語根・接辞、文化背景、関連語などを閲覧・検索できます。READMEは核心語彙11,960語以上を収録すると説明しています。

## 目的・背景

- 語の構成や由来、使用場面などを解説し、理解を通じた語彙学習を目指すとREADMEに記載されています。語彙データはGPT生成で、人手による確認・改善を行ったとの説明があります。正確性や記憶定着への効果は独立確認されていません。

## 依存関係

- README記載の技術構成はAstro、Starlight、Svelte、TailwindCSS、MDXです。検索機能にはTypesense連携を使用します。

## 実行条件

- READMEではNode.js 16.0.0以上と、pnpm（推奨）/npm/yarnを前提としています。開発サーバーの起動と本番ビルドは各パッケージマネージャーのスクリプトで実行します。Typesense検索を使うデプロイでは、検索用キー等の環境変数設定が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneして依存関係をインストールし、`pnpm start`（またはnpm/yarnのstart）で開発サーバーを起動します。本番用ファイルは`pnpm build`で`dist/`へ出力できます。Cloudflare Pagesへのデプロイ例とTypesense設定はREADMEに記載されています。

## 変更履歴

- 2026-12-28: 初回登録
