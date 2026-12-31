---
name: "FastGHA: Generalized Few-Shot 3D Gaussian Head Avatars with Real-Time Animation"
genre: "3d-motion"
url: "https://studios.disneyresearch.com/2026/04/22/fastgha-generalized-few-shot-3d-gaussian-head-avatars-with-real-time-animation/"
published: "2026-04-22"
flags: ["unverified"]
risk_notes: "投稿にある4視点で0.98秒・62 FPS、6視点で1.40秒・32 FPSという数値は、確認できた公式記事本文では確認できなかった。数値は投稿者の記述として扱い、公式記事で確認済みの測定値とは区別する。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138296554066702689"]
fetched_at: "2026-12-30T23:50:38.912363+00:00"
---

# FastGHA: Generalized Few-Shot 3D Gaussian Head Avatars with Real-Time Animation

## テーマ

- 少数の入力画像から3D Gaussian頭部アバターを生成し、表情コードに応じてリアルタイムに変形させるFastGHAの研究紹介。

## 著者の主張

- Disney Researchの公式記事は、画像特徴をTransformerベースのエンコーダで統合してGaussian表現を生成し、軽量なMLPベースの動的ネットワークで表情コードから3D Gaussianの変形を予測すると説明している。また、幾何形状の滑らかさを高めるため、事前学習済み大規模再構成モデルのpoint mapを幾何監督に使うとしている。記事は推論効率と描画品質の改善、リアルタイムの動的アニメーションを主張する。

## 裏取り・注意点

- 公式プロジェクト記事で確認できたのは研究の概要と手法の説明。投稿にある視点数ごとの再構成時間・FPSは、確認できた記事本文には掲載されていないため、投稿者の記述として区別する。実用・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Disney Research Studios公式プロジェクト記事。記事内に論文PDFとデモ動画へのリンクがある。

## 変更履歴

- 2026-12-31: 初回登録
