---
name: "Abyssal Garden"
genre: "3d-motion"
url: "https://github.com/Noniv/abyssal-garden"
repo: "Noniv/abyssal-garden"
license: "MIT"
stars: 3393
language: "JavaScript"
created: "2026-11-12"
updated: "2026-11-14"
forks: 489
open_issues: 20
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 11
size_kb: 1768
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2122239756163547406"]
fetched_at: "2026-12-21T17:57:42.921078+00:00"
---

# Abyssal Garden

## 出来ること

- 公式READMEによると、WebGPUを使ってブラウザー内にコード生成の海底世界を描画し、キーボードとマウスで泳いで探索できます。海藻、沈没船、岩場、魚、エイ、泡などを表示し、音はWeb Audio APIでリアルタイム合成すると説明されています。これらはREADMEの説明であり、独立した動作・性能検証はありません。

## 目的・背景

- READMEは、画像・3Dモデル・音声ファイルを使わず、コードで生成するブラウザー内の海底世界として紹介しています。

## 依存関係

- 配布HTMLを開く利用方法ではインストール不要とREADMEに記載されています。ソースを変更してビルドする場合はNode.js 18以降が必要です。

## 実行条件

- WebGPU対応ブラウザーが必要です。READMEはデスクトップのChromeまたはEdgeでの利用を案内しています。タッチ操作は実験的と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: 1. リポジトリからindex.htmlをダウンロードする。2. デスクトップのChromeまたはEdgeで開く。3. 数秒待って「Dive in」を押し、操作を開始する。ソースを変更して再ビルドする場合はsourceディレクトリで`npm install`、続けて`npm run build`を実行します。

## 変更履歴

- 2026-12-22: 初回登録
