---
name: "DWD UltraFrame——MiniMax H3のVideo VAEを省くRef2VA蒸留アダプタの紹介と比較"
genre: "video-gen"
url: "https://make-profit.net/2026/12/08/genai-lab-163-dwd-ultraframe-zero-vae-minimax-h3-ref2va-distilled-3-step-2-plus-1-1080p-2k-direct-pixel-decode-saves-10gb-vram-rtx-3090-24gb-multi-ref-r2v-speckle-minus-96-100-pct-vs-pi-h3-relic-studi/"
published: "2026-12-08"
flags: ["unverified"]
risk_notes: "VRAM削減量、生成速度、斑点の減少率、画質比較などの数値は記事が配布ページ由来と記す主張で、記事著者による実測ではなく第三者による再現も未確認。"
type: "article"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/Phantom_202601/status/2130031441115533465"]
fetched_at: "2026-12-08T09:38:09.341694+00:00"
---

# DWD UltraFrame——MiniMax H3のVideo VAEを省くRef2VA蒸留アダプタの紹介と比較

## テーマ

- MiniMax H3向けDWD UltraFrameを、pi-H3との違い、VAEを介さず画素を出す仕組み、推奨GPU条件と配布ページ記載の数値を中心に紹介する記事。

## 著者の主張

- 記事によると、UltraFrameは公式Ref2VAから蒸留したDWDアダプタで、DiTの隠れ状態から画素を直接生成し、Video VAEのデコードを省く構成。2+1の3ステップまたは3+1の4ステップ、T2V・I2V・F2L・1〜9枚参照のR2Vを扱うと説明している。記事が配布ページの記載として紹介する数値では、RTX 5090で5秒1080pが45.6秒、2Kが68.1秒、斑点がpi-H3比で96〜100%減。3090/3090 Ti 24GBではRAM 32〜64GBとブロックオフロードを前提にした構成が掲載され、16GB GPUは対応表にない。

## 裏取り・注意点

- 記事の公開日をページ上で確認。記事本文は速度・斑点・VRAM削減量などの数値を配布ページ由来と区別し、著者自身の実測はないと明記している。第三者再現も記事記載時点では確認されていない。記事中に具体的なインストールや実行コマンド一式はなく、構成・条件・比較の知識をまとめた記事として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文および公開日: https://make-profit.net/2026/12/08/genai-lab-163-dwd-ultraframe-zero-vae-minimax-h3-ref2va-distilled-3-step-2-plus-1-1080p-2k-direct-pixel-decode-saves-10gb-vram-rtx-3090-24gb-multi-ref-r2v-speckle-minus-96-100-pct-vs-pi-h3-relic-studi/

## 変更履歴

- 2026-12-08: 初回登録
