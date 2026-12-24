---
name: "SplatTransform"
genre: "other"
url: "https://github.com/playcanvas/splat-transform"
repo: "playcanvas/splat-transform"
license: "MIT"
stars: 1478
language: "TypeScript"
created: "2024-12-19"
updated: "2026-12-16"
forks: 188
open_issues: 19
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 67
size_kb: 63473
archived: false
flags: ["unverified"]
risk_notes: "衝突判定用ボクセルデータの生成ガイドへの案内は確認できるが、生成手順の詳細や適用条件は、提供されたREADME本文からは確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Maxdkhye/status/2135635145172648145"]
fetched_at: "2026-12-24T05:13:16.484892+00:00"
---

# SplatTransform

## 出来ること

- PLY、Compressed PLY、SOG、Streamed SOG、SPZ、CSV、SPLAT、KSPLAT、LCC、LCC2などのGaussian Splat形式を読み込み、形式変換、統計要約、複数Splatの結合、変換適用、Gaussianや球面調和バンドのフィルタリング、並べ替えができる。出力形式にはPLY、Compressed PLY、SOG、Streamed SOG、SPZ、GLB、CSV、HTML Viewer、LOD、Voxel、WebPが記載されている。Voxel形式はREADMEで衝突判定用の疎なボクセルオクトリーとして説明され、衝突データ生成ガイドも案内されている。

## 目的・背景

- Gaussian Splatの変換・編集とデータ分析、出力を行うためのオープンソースライブラリ兼CLI。READMEには、単一PLYから複数LODを含むStreamed SOGを作るガイドや、Splatシーンからボクセル・衝突データを生成するガイドへの案内がある。

## 依存関係

- 個別の依存パッケージ一覧は、提供されたREADME本文では確認できない。

## 実行条件

- READMEはNode.jsまたはブラウザー環境でライブラリを利用できると説明している。グローバルCLIの導入例は `npm install -g @playcanvas/splat-transform`、ライブラリ利用の場合は `npm install @playcanvas/splat-transform`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install -g @playcanvas/splat-transform` でCLIを導入する。
2. `splat-transform [GLOBAL] input [ACTIONS] ... output [ACTIONS]` の形式で実行する。READMEによると、入力ファイルが作業対象となり、アクションは順に適用される。最後のファイルが出力先で、`null` を指定するとファイル出力を破棄できる。

## 変更履歴

- 2026-12-24: 初回登録
