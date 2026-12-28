---
name: "2×RTX 3090でMiniMax H3のマルチGPU方式を比較し、Turbo推論を高速化した記録"
genre: "article"
url: "https://make-profit.net/2026/12/10/genai-lab-173-two-rtx-3090-nvlink-minimax-h3-four-multi-gpu-schemes-compared-buqi-ulysses-sp-50s-124f-raylight-xdit-65s-comfyui-multigpu-distorch2-gpu1-idle-int8-convrot-ref2v-turbo-3-step-sp-20s-in-8/"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "記事内のベンチマーク値、画質評価、原因分析は著者の測定・調査報告であり、独立検証されていない。著者自身も別環境での追試はしていないと記載しているため、結果の再現性と他環境への適用性は未確認。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Phantom_202601/status/2130731741640118346"]
fetched_at: "2026-12-28T09:22:24.131047+00:00"
---

# 2×RTX 3090でMiniMax H3のマルチGPU方式を比較し、Turbo推論を高速化した記録

## テーマ

- 2×RTX 3090（NVLink）環境でMiniMax H3の4種類のマルチGPU構成を比較し、buqiのUlysses sequence parallelism（SP）、xDiT系、ComfyUI-MultiGPU（DisTorch2）の計測値とGPU使用状況を記録した記事。さらにINT8 convrot、ref2v Turbo LoRA、SPを組み合わせた推論と、VAE・cache設定によるデコード時間の変化を扱う。

## 著者の主張

- 著者は、832×480・4ステップ・simple・fp8_scaledの比較で、124フレーム時にbuqiが50.0秒、raylightとxDiTが各65.0秒、ComfyUI-MultiGPU（DisTorch2）が55.1秒だったと報告。DisTorch2ではGPU1がほぼ使われず、実質1枚で処理したとの見立てを示す。別の本番配線では736×416、int8 convrot、ref2v Turbo 4step LoRAを3ステップで使用、buqi SPを組み合わせ、480フレームを81.1秒で処理したと報告する。10秒のデコードは`--fp16-vae`で27.3秒から15.5秒へ、cacheをOffにして12.5秒へ短縮したという。これらは記事執筆者の実測・解釈である。

## 裏取り・注意点

- 記事に示された比較条件は832×480、4ステップ、simple、fp8_scaled。記載環境はUbuntu 24.04、ComfyUI 0.47.0（HEAD 5732bd4）、torch 2.13.0+cu130、2×RTX 3090（NVLink NV2、PCIe 3.0 x8+x8）。著者は別のGPU・解像度・土台による自身の計測と直接比較していないと明記している。記事は設定例、比較条件、ログ・ベンチマーク資料の手がかりを提供するが、個別環境での再現性や画質・速度の一般性は確認されていない。著者はHyperFlow INT8の再梱包形式で`qkv_proj`が通常のLinearでなくなり、SPローダーで属性エラーになると調査した旨を述べ、通常の事前量子化int8 convrotはbuqiが対応すると記す。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（公開日・比較条件・環境・設定・著者の測定値）：https://make-profit.net/2026/12/10/genai-lab-173-two-rtx-3090-nvlink-minimax-h3-four-multi-gpu-schemes-compared-buqi-ulysses-sp-50s-124f-raylight-xdit-65s-comfyui-multigpu-distorch2-gpu1-idle-int8-convrot-ref2v-turbo-3-step-sp-20s-in-8/

## 変更履歴

- 2026-12-28: 初回登録
