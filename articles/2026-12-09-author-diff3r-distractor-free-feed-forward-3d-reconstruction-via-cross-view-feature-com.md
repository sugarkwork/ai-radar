---
name: "DiFF3R: Distractor-Free Feed-Forward 3D Reconstruction via Cross-View Feature Completion"
genre: "article"
url: "https://arxiv.org/abs/2612.15485"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "コードとDistract3Dデータセットはプロジェクトページで「soon」と記載。現時点で公開配布や第三者による再現性は確認していない。性能値は著者らの報告。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2131033697956626851"]
fetched_at: "2026-12-28T01:03:23.063375+00:00"
---

# DiFF3R: Distractor-Free Feed-Forward 3D Reconstruction via Cross-View Feature Completion

## テーマ

- 一時的な物体による遮蔽がある複数画像から、静的シーンの3D形状を復元するDiFF3Rの論文。

## 著者の主張

- 著者らは、3D基盤モデルの特徴空間で遮蔽物に影響された特徴を他視点の情報から補完するflow-matching手法を提案。推論時に遮蔽物マスクを必要とせず、token-wise adaptive inferenceで静的特徴の更新を早く終える設計を説明している。プロジェクトページでは適応推論により実行時間が87.65秒から23.42秒になり、品質低下なしと報告。

## 裏取り・注意点

- 論文要旨と著者のプロジェクトページで手法の概要を確認。プロジェクトページにはMilkCookieのインタラクティブな比較例と評価表がある。コードとDistract3Dは同ページで「soon」と記載されており、一般向けの配布・独立した再現は未確認。数値や効果は著者らの報告として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文と著者のプロジェクトページ。

## 変更履歴

- 2026-12-28: 初回登録
