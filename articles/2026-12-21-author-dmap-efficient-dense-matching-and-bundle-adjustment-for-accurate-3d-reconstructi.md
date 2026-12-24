---
name: "DMap: Efficient Dense Matching and Bundle Adjustment for Accurate 3D Reconstruction"
genre: "article"
url: "https://dmap.observer/"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "プロジェクトページ本文は今回取得できず、記事自体の手順・記載内容は直接確認できていない。技術概要と公開日は著者らのarXiv論文で確認。性能値は論文著者のベンチマーク報告で、独立実測ではない。公式READMEではLinux、NVIDIA GPU、Python 3.12以降、CUDA版PyTorch 2.13以降、Triton 3.7以降を要求し、モデル・重み・matcherには個別の非商用ライセンスがあると記載されている。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/tokufxug/status/2135911499990446423"]
fetched_at: "2026-12-24T16:00:37.061507+00:00"
---

# DMap: Efficient Dense Matching and Bundle Adjustment for Accurate 3D Reconstruction

## テーマ

- 複数画像または動画からの3D再構成。DMapは凍結済みのマルチビュー基盤モデルの特徴を使って密な対応点を求め、密なbundle adjustmentでカメラ姿勢や深度を最適化する手法として著者らが説明している。

## 著者の主張

- 論文では、ビューごとの特徴計算を共有して画像ペアごとの対応付けを軽量化し、規則的な画素グリッド上で深度変数を並列に消去するGPU向け最適化を提案。ETH3Dなどの評価結果も報告している。これらは著者らの論文中の手法・実験報告であり、独立した実測ではない。

## 裏取り・注意点

- arXiv掲載の著者論文で手法の概要と2026-12-21の投稿日を確認。公式GitHub READMEには写真・動画からの再構成コマンド、必要環境、モデル別の導入手順がある。プロジェクトページ自体は取得できなかったため、そのページ固有の説明や操作手順は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者論文（arXiv）: https://arxiv.org/abs/2612.35478
公式リポジトリREADME: https://github.com/cvg/dmap

## 変更履歴

- 2026-12-24: 初回登録
