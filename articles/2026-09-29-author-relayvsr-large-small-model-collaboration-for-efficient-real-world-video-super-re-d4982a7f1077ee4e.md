---
name: "RelayVSR: Large-Small Model Collaboration for Efficient Real-World Video Super-Resolution"
genre: "article"
url: "https://arxiv.org/abs/2609.37850"
published: "2026-09-29"
flags: ["unverified"]
risk_notes: "速度・メモリ・品質に関する数値は論文の著者らによる実験報告であり、独立した再現確認ではない。比較条件は論文記載の設定に基づく。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/superfang119/status/2118692694662987940"]
fetched_at: "2026-12-04T11:38:36.359569+00:00"
---

# RelayVSR: Large-Small Model Collaboration for Efficient Real-World Video Super-Resolution

## テーマ

- 実世界動画の超解像（VSR）を、疎なキーフレームに対する大規模生成モデルの参照生成と、小型VSRネットワークによる全フレーム処理で行うストリーミング方式。

## 著者の主張

- 論文によると、Dual-Memory Video Transformerがキーフレーム情報と直近の動画情報を再利用する。Video-Aware Reference Optimization（VARO）は、生成動画の品質とデコードしたキーフレームの品質という二種類の報酬を用いて大規模モデルを更新する。著者らは、1080p・単一NVIDIA A100 80GB・15フレーム間隔のdual-endpoint設定で29.29 FPS、ピークGPUメモリ13.82 GB、初回フレームのモデル処理遅延0.327秒を報告し、FlashVSR-Tinyの同条件比較値として7.80 FPS、24.447 GB、2.83秒を示している。

## 裏取り・注意点

- arXiv掲載の要旨と提出履歴で、手法の概要および公開日を確認した。性能値は論文著者の実験報告であり、今回独立に再測定した値ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2609.37850

## 変更履歴

- 2026-12-04: 初回登録
