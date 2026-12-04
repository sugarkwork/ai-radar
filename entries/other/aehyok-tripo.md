---
name: "环球寻物"
genre: "other"
url: "https://github.com/aehyok/tripo"
repo: "aehyok/tripo"
license: "unknown"
stars: 2
forks: 0
open_issues: 0
size_kb: 174775
language: "HTML"
created: "2026-11-03"
updated: "2026-11-05"
archived: false
commits_30d: 15
commits_90d: 15
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/KOF97AI/status/2119808830460866692"]
fetched_at: "2026-12-01T05:39:36.938127+00:00"
---

# 环球寻物

## 出来ること

- 3D地球からメキシコの街区に入り、キャラクターを操作して対象の犬を探す一人用ゲーム。PCとスマートフォンの操作に対応する。READMEによると、現在はプログラム生成の占位モデルを使い、正式なTripo資産は未接続。

## 目的・背景

- READMEではPRD v0.4に沿ってCesiumJSへ移行したと説明している。第一关の街区探索、尋物、視線を含む発見判定、結果表示などを実装し、後半の5ステージは制作中としている。

## 依存関係

- Node.js 18以上が必要。Cesiumの静的リソースはプロジェクトに同梱して配置する。フォントはGoogle Fontsを使い、利用できない場合はシステムフォントにフォールバックする。

## 実行条件

- 初回起動にはネットワークが必要。READMEによると、地球のベースマップは実行時にタイル生成し、オンライン地図・画像サービスには依存しないため、オフラインでも第一关に入れる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリで `npm install` の後、`npm run dev` を実行する。本番用ビルドは `npm run build`、ビルド成果物のローカル確認は `npm run preview`。

## 変更履歴

- 2026-12-04: 初回登録
