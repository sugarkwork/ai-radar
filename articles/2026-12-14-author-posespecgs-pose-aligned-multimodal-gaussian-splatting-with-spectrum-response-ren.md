---
name: "PoseSpecGS: Pose-Aligned Multimodal Gaussian Splatting with Spectrum-Response Rendering"
genre: "article"
url: "https://arxiv.org/abs/2612.22300"
published: "2026-12-14"
flags: ["unverified"]
risk_notes: "実装コードはプロジェクトページで「coming soon」とされており、再現性や実用時の動作は未確認。PSNR等の結果は論文著者による評価報告で、独立実測ではない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2133759163406877163"]
fetched_at: "2026-12-24T12:55:35.141702+00:00"
---

# PoseSpecGS: Pose-Aligned Multimodal Gaussian Splatting with Spectrum-Response Rendering

## テーマ

- 複数センサーで撮影された画像から共通の3D Gaussianシーンを構成し、RGB・モノクロ・近赤外・偏光・マルチスペクトル・熱画像などの新規視点を合成するPoseSpecGSを扱う論文。

## 著者の主張

- 論文では、既知のカメラ内部パラメータを使い、補助モダリティのカメラをRGBのStructure-from-Motion再構成に登録して、RGB誘導の再投影整合性でカメラ姿勢とシーンを共同調整すると説明している。既知のカメラリグ外部パラメータや同期フレーム対応を前提としない。共有Gaussianのスペクトル特徴を学習済みのモダリティ・チャネル応答で出力画像に変換し、熱画像には共有形状と専用特徴を使う。著者の32シーン評価では、マルチスペクトルPSNRはPoseSpecGSが32.51 dB、MMSが30.05 dB。これは論文内のベンチマーク結果であり、独立検証値ではない。

## 裏取り・注意点

- 論文の要旨・表4と著者のプロジェクトページで手法および32シーンの数値を照合した。プロジェクトページのコード欄は「coming soon」。論文とページに示された結果は著者による報告で、コードによる再現や実用環境での動作は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文: https://arxiv.org/abs/2612.22300
プロジェクトページ（手法・表4・コード公開状況）: https://zju3dv.github.io/PoseSpecGS/

## 変更履歴

- 2026-12-24: 初回登録
