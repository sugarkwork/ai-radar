---
name: "PoseSpecGS: Pose-Aligned Multimodal Gaussian Splatting with Spectrum-Response Rendering"
genre: "article"
url: "https://zju3dv.github.io/PoseSpecGS/"
published: "2026-12-01"
flags: ["unverified"]
risk_notes: "比較値は著者らが掲載したベンチマーク結果であり、独立実測ではない。コードは公式ページで「Coming soon」とされており、実用・再現性は未確認。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2133759163406877163"]
fetched_at: "2026-12-24T12:55:25.566466+00:00"
---

# PoseSpecGS: Pose-Aligned Multimodal Gaussian Splatting with Spectrum-Response Rendering

## テーマ

- 異なるセンサーで撮影した画像を一つの3D Gaussianシーンに整列し、RGB・モノクロ・近赤外・マルチスペクトル・熱画像などの新規視点を合成する研究。

## 著者の主張

- 公式ページの説明では、既知のカメラ内部パラメータを使って補助モダリティのカメラをRGBの再構成に登録し、RGB誘導の再投影整合性でカメラ姿勢とシーンを同時に調整する。既知のセンサー間外部パラメータや同期フレーム対応を必要としない。反射光モダリティ間ではアンカーベースのGaussianが形状とスペクトル特徴を共有し、センサー各チャンネル用の学習済み応答演算子がレンダリング特徴を出力強度へ写像する。熱画像枝は基底形状を共有し、別の特徴を学習する。公式ページ掲載の32シーン平均では、マルチスペクトルのPSNRはPoseSpecGS 32.51 dB、MMS 30.05 dB。これは著者らが提示した評価値。

## 裏取り・注意点

- 公式プロジェクトページとarXiv論文要旨で、手法の概要・著者・論文日付を確認した。公式ページには実装コードが「Coming soon」とあり、本文の手順やベンチマークを第三者が再現できる状態かは確認できていない。効果の説明と数値は著者らの報告として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [公式プロジェクトページ](https://zju3dv.github.io/PoseSpecGS/) ／ [arXiv論文](https://arxiv.org/abs/2612.22300)

## 変更履歴

- 2026-12-24: 初回登録
