---
name: "PMTiles"
genre: "other"
url: "https://github.com/protomaps/PMTiles"
repo: "protomaps/PMTiles"
license: "unknown"
stars: 3335
language: "TypeScript"
created: "2021-02-16"
updated: "2026-12-21"
forks: 230
open_issues: 26
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 22879
archived: false
flags: ["unverified"]
risk_notes: "READMEでは参照実装と仕様のライセンスを別々に説明しているため、利用対象に応じて確認が必要。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2135753797452595323"]
fetched_at: "2026-12-24T05:16:54.503154+00:00"
---

# PMTiles

## 出来ること

- PMTilesはタイルデータ用の単一ファイルアーカイブ形式。READMEは、S3などのストレージに置き、独自のタイルバックエンドや第三者プロバイダーを使わない地図アプリケーションで利用できると説明している。JavaScriptからLeaflet、MapLibre GL JS、OpenLayersで利用する案内のほか、Go、Python、AWS Lambda、Cloudflare Workers向けの参照先がある。

## 目的・背景

- READMEは、単一ファイル形式を使ったホスティングを、低コストで保守負担の少ない「serverless」な地図アプリケーションの手段として紹介している。これはREADMEに記載された説明であり、個別環境での費用や運用効果を独立に検証したものではない。

## 依存関係

- アーカイブ作成にはシステムに合った`pmtiles`バイナリをリリースページから取得する手順が記載されている。S3へのアップロード例では`AWS_ACCESS_KEY_ID`と`AWS_SECRET_ACCESS_KEY`環境変数が必要。デモはMapLibre GL JS v1.15以降が必要とREADMEにある。

## 実行条件

- 作成例は`pmtiles convert INPUT.mbtiles OUTPUT.pmtiles`。アップロード例は`pmtiles upload OUTPUT.pmtiles s3://my-bucket?region=us-west-2`。利用時はJavaScript、Go、Pythonなどの案内先を参照する。クラウドストレージ上のアーカイブをViewerで開く場合、READMEは`https://protomaps.github.io`を許可するCORS設定が必要になる場合を示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. OSに合う`pmtiles`バイナリを公式リリースから取得する。2. `pmtiles convert INPUT.mbtiles OUTPUT.pmtiles`で変換する。3. 必要なら認証情報を設定し、`pmtiles upload OUTPUT.pmtiles s3://my-bucket?region=us-west-2`でアップロードする。S3互換ストレージ向けの例やRCloneを使う例もREADMEに掲載されている。

## 変更履歴

- 2026-12-24: 初回登録
