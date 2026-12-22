---
name: "Flash4DGS: Fast and Compact 4D Gaussian Splatting for Dynamic Scene Rendering"
genre: "article"
url: "https://arxiv.org/abs/2612.30011v1"
published: "2026-12-18"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/dansanburu/status/2135134618307403792"]
fetched_at: "2026-12-22T04:16:35.024927+00:00"
---

# Flash4DGS: Fast and Compact 4D Gaussian Splatting for Dynamic Scene Rendering

## テーマ

- 動的シーンの4D Gaussian Splattingで、各Gaussianに持たせる視点・時間依存の外観表現（4DSH）の容量を選択的に増やす手法。

## 著者の主張

- 論文では、基本色から開始し、候補の4DSHバンドをゼロ係数でプローブして現在の描画を保ったまま勾配を調べ、観測間の勾配一致に基づく有界な更新案を作成すると説明しています。更新案は、その作成に使っていない互いに素な2組の観測で描画損失がともに下がる場合に採用します。著者らはNeural 3D Videoで、同じバックボーン・7,000反復のUniform 4DSHとの比較としてPSNRが0.86 dB高く、非DC係数行の6.4%を有効化、モデルが4.8倍小さく、描画速度1,841 FPSだったと報告しています。これらは論文著者の実験結果です。

## 裏取り・注意点

- arXiv論文の要旨で、ゼロ係数の候補バンド、交差観測の勾配一致、未使用の2組の観測による損失検証を確認しました。公式GitHub READMEにも同じ手法の実装説明と実行手順があり、Ubuntu/WSL2、Python 3.12、PyTorch 2.11（CUDA 12.8）、RTX 4090でテストしたと記載されています。また、CUDA atomic処理の影響で実行間のビット単位の再現性がないとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文本文・要旨（arXiv）：https://arxiv.org/abs/2612.30011v1
公式リポジトリREADME（実装説明・実行条件・再現性の注意）：https://github.com/BinCVER/Flash4DGS

## 変更履歴

- 2026-12-22: 初回登録
