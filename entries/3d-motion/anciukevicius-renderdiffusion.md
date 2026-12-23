---
name: "RenderDiffusion"
genre: "3d-motion"
url: "https://github.com/Anciukevicius/RenderDiffusion"
flags: ["unverified"]
risk_notes: "READMEではコード、データセット、チェックポイントを今後公開するとしている。現時点で利用可能な配布物、実行条件、依存関係、実用・再現性は確認できない。"
repo: "Anciukevicius/RenderDiffusion"
stars: 297
forks: 9
open_issues: 9
size_kb: 8168
language: "unknown"
created: "2022-11-16"
updated: "2023-12-14"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135752291840041296"]
fetched_at: "2026-12-23T19:15:05.041409+00:00"
---

# RenderDiffusion

## 出来ること

- READMEによると、ノイズを加えた画像をdenoisingする各段階で、denoiserがシーンの3D表現を生成し、体積描画してdenoised画像を得る。著者らは単眼2D教師信号で学習でき、生成した表現を新しい視点から描画できると説明している。READMEでは単眼3D再構成、無条件生成、3D-aware inpaintingを評価対象として挙げている。これらはREADMEに記載された手法・評価の説明であり、独立した実測結果ではない。

## 目的・背景

- READMEの説明では、一般的な画像拡散モデルに3D理解に必要な視点整合性や単一画像からの3D再構成を持たせるため、denoiser内部に3D表現と描画を組み込む。著者らは、対応する3Dアセットや同一対象の複数視点画像を教師として要求しない手法だと述べている。

## 依存関係

- READMEに実装の依存関係は記載されていない。

## 実行条件

- READMEに実行環境、OS、必要なハードウェア、学習済みチェックポイントの入手方法は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに実行手順はない。コード、データセット、チェックポイントは今後公開予定と記載されている。

## 変更履歴

- 2026-12-23: 初回登録
