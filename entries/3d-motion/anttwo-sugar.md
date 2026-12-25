---
name: "SuGaR"
genre: "3d-motion"
url: "https://github.com/Anttwo/SuGaR"
repo: "Anttwo/SuGaR"
flags: ["unverified"]
risk_notes: "READMEではWindows非対応と記載されている。元投稿のスマートフォン動画からの一括変換は添付READMEでは確認できない。ライセンスは取得済みメタデータでは不明。添付範囲ではGPU要件、導入コマンド、入力データの具体的な準備方法も確認できない。 GitHub APIでライセンスを確認できていません。"
stars: 3613
forks: 311
open_issues: 186
size_kb: 100378
language: "C++"
created: "2023-11-27"
updated: "2024-09-24"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/RoundtableSpace/status/2133491138975973845"]
fetched_at: "2026-12-25T06:24:41.185756+00:00"
---

# SuGaR

## 出来ること

- 3D Gaussian Splattingの再構成結果からメッシュを抽出する。メッシュとGaussiansを共同で最適化し、メッシュ操作を介した編集、リギング、アニメーションを可能にする構成を提供する。専用Blenderアドオンと、ハイブリッド表現・テクスチャ付きメッシュ・ワイヤーフレームを表示するビューアーへの案内がある。

## 目的・背景

- 最適化後のGaussiansをシーン表面に整列させ、Poisson再構成でメッシュを抽出する手法。著者は抽出時間とレンダリング品質の改善を報告している。

## 依存関係

- 元の3D Gaussian Splattingコードの一部を内包し、そのモデルをラップする実装。Blenderでの合成・アニメーション用に別リポジトリのSuGaR Frosting Blender add-onが案内されている。

## 実行条件

- READMEのTo-doではパス表記の都合で現行コードはWindows非対応とされている。標準の処理では最初に通常の3DGSを7000反復最適化する。具体的なGPU・メモリ要件は添付範囲に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 全工程用のtrain_full_pipeline.pyを使用する。READMEの工程は通常の3DGS最適化、SuGaR最適化、メッシュ抽出、SuGaR refinementの順。必要に応じてテクスチャ付きメッシュを抽出し、Blenderアドオンで編集する。添付範囲には実行引数がない。

## 変更履歴

- 2026-12-25: 初回登録
