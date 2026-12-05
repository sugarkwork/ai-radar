---
name: "Mediabunny"
genre: "other"
url: "https://github.com/Vanilagy/mediabunny"
repo: "Vanilagy/mediabunny"
license: "MPL-2.0"
stars: 7543
language: "TypeScript"
created: "2024-09-01"
updated: "2026-11-19"
forks: 353
open_issues: 61
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 117809
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/flxrnc/status/2119404082184003956"]
fetched_at: "2026-11-23T08:14:24.055343+00:00"
---

# Mediabunny

> 出典の確認日時: 2026-11-23 08:13 UTC ～ 2026-11-23 08:14 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEでは、MP4、MOV、WebM、MKV、HLS、WAVE、MP3などの読み書き、25種類以上の動画・音声・字幕コーデックのエンコードとデコード、トランスマックスやトランスコード、リサイズ、回転、クロップ、リサンプリング、トリミングなどを案内しています。ブラウザー内でのメディア処理を目的とするJavaScriptライブラリで、Node、Bun、Denoでも利用可能と記載されています（サーバー環境では `@mediabunny/server` を使用）。

## 目的・背景

- READMEは、Web向けの高性能なメディア処理ツールキットとして説明し、FFmpegに似た用途をWeb向けに一から構築したライブラリと位置づけています。

## 依存関係

- READMEによると、TypeScriptで実装され、依存パッケージはありません。エンコード・デコードではWebCodecs APIを利用すると記載されています。

## 実行条件

- ECMAScript 2021以降を実行できるJavaScript環境が必要です。READMEは最新のブラウザーでの利用を想定し、型情報の利用にはTypeScript 5.7以降が必要としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmで `npm install mediabunny` を実行して導入します。READMEの例では `Input` と `BlobSource` でメディアを読み込み、`Output` と出力形式・ターゲットを指定して新規作成や変換を行います。詳細は https://mediabunny.dev/guide/quick-start を参照してください。

## 変更履歴

- 2026-12-05: 初回登録
