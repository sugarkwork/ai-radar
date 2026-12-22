---
name: "TrainRadar"
genre: "other"
url: "https://github.com/CodeSarthak/trainradar"
flags: ["unverified"]
risk_notes: "列車の遅延、新規サービス、運休が反映されていない場合があります。移動前にNTESで確認するようREADMEが案内しています。"
repo: "CodeSarthak/trainradar"
stars: 48
forks: 13
open_issues: 12
size_kb: 138092
language: "TypeScript"
created: "2026-12-16"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 15
commits_90d: 15
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134967138108506262"]
fetched_at: "2026-12-21T20:24:00.555493+00:00"
---

# TrainRadar

## 出来ること

- インドの地図で列車を探し、経路、車両、過去の運行状況を確認できます。位置情報または地図上の長押し位置から通過列車の候補を比較でき、自然言語で地図を検索できます。駅を選ぶと発着案内や報告情報を確認できます。READMEによると、列車の位置や速度は時刻表、過去の区間所要時間、利用可能な報告から推定されます。

## 目的・背景

- 通過した列車を地図で見つけて経路をたどるための独立プロジェクトです。3Dビューでは、実際の経路形状、地形、選択された衛星画像と、イラストで表現された構造物・車両を組み合わせています。

## 依存関係

- ローカル実行にはNode.js 24とnpmが必要です。READMEでは、アプリの実行にアカウント、APIキー、データベース、Blender、Pythonのインストールは不要とされています。地図データのセットアップでチェックサム検証済みのファイルを2つ取得します。

## 実行条件

- リポジトリのルートで `npm ci`、`npm run setup:map`、`npm run dev` を実行し、Viteが表示するURLを開きます。位置情報とクリップボード機能にはlocalhostまたはHTTPSが必要です。地図データには非商用利用の制限があるため、READMEはセットアップ前にSurvey of Indiaの条件を確認するよう案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/CodeSarthak/trainradar.git`、`cd trainradar`、`npm ci`、`npm run setup:map`、`npm run dev` の順に実行します。

## 変更履歴

- 2026-12-22: 初回登録
