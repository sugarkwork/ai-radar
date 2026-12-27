---
name: "ScaleWorld: High-Resolution World Generation through Shared Prediction and Refinement"
genre: "video-gen"
url: "https://arxiv.org/abs/2611.26615"
published: "2026-11-19"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2124601312201310646"]
fetched_at: "2026-12-27T04:35:59.550153+00:00"
---

# ScaleWorld: High-Resolution World Generation through Shared Prediction and Refinement

## テーマ

- ScaleWorldによる、カメラ制御の映像世界予測と高解像度精細化を単一の共有バックボーンで行う手法。

## 著者の主張

- 論文では、各映像チャンクについて低解像度の予測を完了した後、その予測を条件に同じバックボーンで一段階の高解像度精細化を行うと説明している。予測側には長い低解像度履歴、精細化側には短い高解像度履歴を持たせる。著者らは、この構成が別の精細化モデルを必要とせず、高解像度映像をストリーミング生成し、計算量とメモリ使用を改善すると主張している。

## 裏取り・注意点

- 手法の構成と効果は論文に記載された著者らの説明・実験結果に基づく。独立した再現確認や実用環境での動作確認は未実施。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- ScaleWorld論文（arXiv）。

## 変更履歴

- 2026-12-27: 初回登録
