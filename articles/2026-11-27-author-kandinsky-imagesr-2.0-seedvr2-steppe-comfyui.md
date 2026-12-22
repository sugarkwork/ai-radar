---
name: "Kandinsky ImageSR 2.0・SeedVR2・SteppeのComfyUI比較"
genre: "article"
url: "https://www.reddit.com/r/StableDiffusion/comments/1y6ic85/kandinsky_imagesr_20_vs_seedvr2_vs_steppe_on_a_16/"
published: "2026-11-27"
flags: ["unverified"]
risk_notes: "画質や処理時間は投稿者がRTX 4070 Ti SUPER 16 GBで行った比較の報告で、独立検証ではない。SeedVR2の実装差に関するコメントもあり、数値を一般的な性能比較として扱わないこと。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/SlipperyGem/status/2134853252495880454"]
fetched_at: "2026-12-21T22:36:26.318351+00:00"
---

# Kandinsky ImageSR 2.0・SeedVR2・SteppeのComfyUI比較

## テーマ

- ComfyUIでKandinsky ImageSR 2.0、SeedVR2、Steppeを画像アップスケーラーとして比較した記事。投稿者は960×1280の画像を使い、RTX 4070 Ti SUPER 16 GB、RAM 32 GBの環境を記載している。

## 著者の主張

- 投稿者の報告では、顔の画像ではKandinskyのcreativityを0〜4に抑えること、Steppeを4倍にするには2段階で処理し、イラストでは2段目のhffを0.6に下げることを提案している。16 GB環境で4Kのデコードがメモリを使い切る場合があるため、VAE Decode (Tiled)を使うとも述べている。投稿者が記録した暖機後の処理時間は、2倍でSteppe 2.5秒、SeedVR2 7B int8 4.7秒、Kandinsky 13秒、4倍でそれぞれ23.6秒、15.7秒、43秒。これらは記事内の実行結果の報告である。

## 裏取り・注意点

- 比較手順と設定は記事本文に記載されている。処理時間や出力の印象は投稿者の環境・設定での報告で、別環境での再現性や一般的な優劣は確認されていない。コメントではSeedVR2のComfyUI版と旧実装で挙動が異なる可能性が指摘され、投稿者も比較対象をComfyUI内蔵7B int8テンプレートと明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（比較条件・結果・設定）：https://www.reddit.com/r/StableDiffusion/comments/1y6ic85/kandinsky_imagesr_20_vs_seedvr2_vs_steppe_on_a_16/

## 変更履歴

- 2026-12-22: 初回登録
