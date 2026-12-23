---
name: "TextureDreamer: Image-guided Texture Synthesis through Geometry-aware Diffusion"
genre: "article"
url: "https://texturedreamer.github.io/"
published: "2024-01-17"
flags: ["unverified"]
risk_notes: "手順と効果の記述は著者らのプロジェクトページ・論文による。独立した実用性・再現性の確認はない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2135661711088931224"]
fetched_at: "2026-12-23T19:55:51.502847+00:00"
---

# TextureDreamer: Image-guided Texture Synthesis through Geometry-aware Diffusion

## テーマ

- 少数の参照画像から、形状の異なる3Dメッシュ向けに再照明可能なテクスチャを合成する研究手法。

## 著者の主張

- 著者らは、3〜5枚の画像でDreamBooth fine-tuningを行い、個人化した拡散モデルを得た後、PGSD（personalized geometry-aware score distillation）で空間変化BRDF場を最適化すると説明している。最適化後にalbedo、metallic、roughnessに対応する高解像度テクスチャマップを抽出できるとしている。ページには異カテゴリ間の転写例、再照明例、ControlNet等の構成を比較するablation例も掲載されている。これらの機能・効果は著者らの説明と提示例に基づく。

## 裏取り・注意点

- 公式プロジェクトページのMethod節で入力画像数、DreamBooth fine-tuning、PGSDによるBRDF場の最適化、出力マップを確認。arXiv論文の要旨も3〜5枚の入力画像、対象形状への転写、ControlNetによる幾何ガイダンスを説明している。公開ページと論文は研究手法の説明であり、独立した再現・実用性検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクトページ: https://texturedreamer.github.io/\n論文（arXiv）: https://arxiv.org/abs/2401.09416

## 変更履歴

- 2026-12-23: 初回登録
