---
name: "生成AI研究室(194) MiniMax H3 Pro v0.7——Fast Sampling独立ノードとGPU比較ワークフロー"
genre: "video-gen"
url: "https://make-profit.net/2026/12/14/genai-lab-194-minimax-h3-pro-v0-7-fast-sampling-standalone-model-node-works-with-stock-comfyui-templates-ksampler-rtx-5080-2k-hires-7m02s-to-1m44s-4-06x-768p-i2v-26-8-to-6-7-s-per-step-race-workflows/"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "速度・画質の数値は記事著者の報告で、独立した再現確認はない。対象GPUや設定が異なる環境での結果は未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Phantom_202601/status/2132234424460988724"]
fetched_at: "2026-12-26T21:58:44.526802+00:00"
---

# 生成AI研究室(194) MiniMax H3 Pro v0.7——Fast Sampling独立ノードとGPU比較ワークフロー

## テーマ

- ComfyUI-MiniMax-H3-Pro v0.7.0/v0.7.1で、加速機能を「Fast Sampling」MODEL→MODELノードとして独立させた変更と、純正設定との速度を自分のGPUで比べるワークフロー09/10を紹介する記事。

## 著者の主張

- 記事によると、Fast SamplingはUNETLoader直後に置け、純正テンプレートやKSampler等で利用可能。RTX 5080での著者測定では、2K hi-res passがstock 7分02秒からauto 1分44秒、768p I2Vが26.8秒/stepから6.7秒/stepになったと報告している。dense int8の方がstockに近い画質になる場合があるとも述べる。これらは記事著者の測定・説明である。

## 裏取り・注意点

- 公式GitHub READMEは、Fast SamplingをLoad Diffusion Model（UNETLoader）の後のMODEL線に接続する手順と、例09/10で自身のGPUをベンチマークする案内を掲載。README記載の要件はPython 3.10以上、ComfyUI 0.45.0以上。記事のRTX 5080測定値は独立検証されていないため、環境ごとの速度・画質は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://make-profit.net/2026/12/14/genai-lab-194-minimax-h3-pro-v0-7-fast-sampling-standalone-model-node-works-with-stock-comfyui-templates-ksampler-rtx-5080-2k-hires-7m02s-to-1m44s-4-06x-768p-i2v-26-8-to-6-7-s-per-step-race-workflows/
公式README: https://github.com/bardisty/ComfyUI-MiniMax-H3-Pro

## 変更履歴

- 2026-12-26: 初回登録
