---
name: "Steppe 2.0: AyVAE-2D、RGBAアップスケーラー、潜在空間トランスレーターの紹介"
genre: "article"
url: "https://www.reddit.com/r/StableDiffusion/comments/1yq3zyn/steppe_20_custom_sota_image_vae_it_is_very_fast/"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "SOTA、速度、品質指標、学習可能性などの比較は記事内の作者の報告であり、独立した再現確認はしていない。記事で紹介されたSteppe 2.0のモデル仕様と現行の公式READMEの掲載内容は同一とは限らないため、利用時は対象モデルと版を確認すること。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/aiaicreate/status/2135376331814895806"]
fetched_at: "2026-12-22T20:16:32.503207+00:00"
---

# Steppe 2.0: AyVAE-2D、RGBAアップスケーラー、潜在空間トランスレーターの紹介

## テーマ

- 作者TensorForgerによるSteppe 2.0のリリース紹介。記事では、画像VAE AyVAE-2D、潜在空間で画像を拡大するSteppe-AyVAE-2D、複数の潜在空間間を変換する11種のモデルを説明している。ComfyUIノード、ブラウザデモ、モデル集、作例ワークフローへのリンクも案内されている。

## 著者の主張

- 作者は、AyVAE-2DがRGBAのアルファチャンネルに対応し、タイル処理を備えること、Steppe-AyVAE-2Dに速度・品質の異なるモデルがあること、500Mモデルが作者のaxis-v1-1kベンチマークで最良だったことなどを報告している。これらは記事の著者による説明・評価である。

## 裏取り・注意点

- 記事自体に具体的な構成説明と利用先・ワークフローへの手がかりがあるため、記事を出典とするナレッジ記事として扱う。独立した実機検証やベンチマーク再現は行っていない。公式ComfyUI-Steppeリポジトリの現行READMEも確認したが、掲載内容には後続版の機能やモデル情報が含まれるため、記事中のSteppe 2.0固有の性能・仕様の独立した裏付けとはみなしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（公開日と作者の説明）: https://www.reddit.com/r/StableDiffusion/comments/1yq3zyn/steppe_20_custom_sota_image_vae_it_is_very_fast/
公式ComfyUIノードのREADME（現行の利用方法・掲載仕様の照合）: https://github.com/TensorForger/ComfyUI-Steppe

## 変更履歴

- 2026-12-22: 初回登録
