---
name: "MiniMax H3 Pro v0.6.1：ComfyUI標準H3をSampling Presetで加速する手順と注意点"
genre: "article"
url: "https://make-profit.net/2026/12/12/genai-lab-183-minimax-h3-pro-v0-6-1-comfyui-node-pack-sampling-preset-speed-auto-sparse-attention-sol-attn-chunked-int8-dense-mlp-chunking-rtx-5080-16gb-768p-25-9-to-10-9-s-per-step-2k-hires-111-9-to/"
published: "2026-12-12"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/Phantom_202601/status/2131546919818473514"]
fetched_at: "2026-12-27T14:03:15.875465+00:00"
---

# MiniMax H3 Pro v0.6.1：ComfyUI標準H3をSampling Presetで加速する手順と注意点

## テーマ

- MiniMax H3 Pro v0.6.1のSampling PresetによるComfyUI標準H3経路の加速。記事は加速処理の構成、適用条件、画質への影響を説明している。

## 著者の主張

- 記事によると、加速処理はmodulation索引の圧縮、MLP分割と融合、INT8密attention、および条件に応じたSol-Attn疎attentionを組み合わせる。記事が紹介するRTX 5080 16GBでの作者計測では、768pの文章から動画生成で標準25.9秒/stepからauto 10.9秒/step、2K高解像度パスで111.9秒/stepから25.6秒/step。2Kの標準画像に対するSSIMはdense int8で0.98、autoで0.95と報告され、768pでは同一構図の比較にならず別テイクになると記載。ComfyUI標準のH3経路が対象で、Tela経路は対象外。

## 裏取り・注意点

- 記事はREADMEとaccelerate.pyを出典として挙げ、記事著者は未検証と明記している。速度・SSIMは記事内で紹介された配布作者の計測報告であり、独立実測ではない。疎attentionはauto設定で動画トークン数が12,288以上の場合に使われ、序盤20%のstepは密attentionで処理すると記事は説明する。ComfyUI側に必要な機能がない場合はdense int8にフォールバックすると記載。記事内の続報はv0.7以降の情報を含むため、ここでは対象版v0.6.1の記述と区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [記事本文](https://make-profit.net/2026/12/12/genai-lab-183-minimax-h3-pro-v0-6-1-comfyui-node-pack-sampling-preset-speed-auto-sparse-attention-sol-attn-chunked-int8-dense-mlp-chunking-rtx-5080-16gb-768p-25-9-to-10-9-s-per-step-2k-hires-111-9-to/)

## 変更履歴

- 2026-12-27: 初回登録
