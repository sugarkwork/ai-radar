---
name: "生成AI研究室(127) MiniMax H3の条件づけをQwen3.5-9Bで置き換えるComfyUIノード"
genre: "video-gen"
url: "https://make-profit.net/2026/11/26/genai-lab-127-qwen3-5-9b-as-minimax-h3-conditioning-encoder-projection-4096-5120-rank16-lora-tap-20-replaces-qwen3-vl-32b-ref2va-comfyui-node-v0-2-7-text-cos-0-956-vision-0-902-psnr-18-to-11db-nov-25/"
published: "2026-11-26"
flags: ["unverified"]
risk_notes: "記事の比較PSNR値は公式READMEのEpoch 3（v1）比較値で、記事が別途示すv2の一致度とは別の結果。公式READMEは更新されておりv2を既定重みにしている。速度・VRAMの実測値は掲載されておらず、記事の独立動作検証もないため、実用性能は未確認。"
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/Phantom_202601/status/2125684901701931371"]
fetched_at: "2026-12-29T01:51:19.740386+00:00"
---

# 生成AI研究室(127) MiniMax H3の条件づけをQwen3.5-9Bで置き換えるComfyUIノード

## テーマ

- MiniMax H3 Ref2VAの文章・参照画像の条件づけを、Qwen3-VL-32BからQwen3.5-9Bへ置き換えるComfyUIノードと、射影・rank-16 LoRAの使い方。

## 著者の主張

- 記事は、Qwen3.5-9Bの中間表現を4096→5120の射影とrank-16 LoRAで32B教師の表現に合わせ、ComfyUIのLoad CLIPからApply Qwen3.5-H3 Projection & LoRAを経てMiniMax H3 Reference to Videoへ接続する手順を紹介。作者公開値としてv2のtext cosine 0.956、vision cosine 0.902、総合0.929を記載し、LoRAは読み込み時に重みへ融合されるため推論時の追加計算はないとしている。

## 裏取り・注意点

- 対象作者のGitHub READMEで、tap 20、4096→5120射影、rank-16 LoRA、use_lora/auto_download設定、ノード接続手順を確認。README記載のEpoch 3動画比較はPSNR 1参照18.353dB、2参照14.858dB、3参照14.743dB、4参照11.104dBで、記事のv2一致度とは異なる版・評価項目。Hugging FaceのREADMEはv2を最新既定重みとして案内し、v2のtext 0.9562・vision 0.9021・score 0.9292を記載。これらは配布者側の報告であり、独立実測ではない。記事自身も未検証としており、速度とVRAMの実測値は示されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://make-profit.net/2026/11/26/genai-lab-127-qwen3-5-9b-as-minimax-h3-conditioning-encoder-projection-4096-5120-rank16-lora-tap-20-replaces-qwen3-vl-32b-ref2va-comfyui-node-v0-2-7-text-cos-0-956-vision-0-902-psnr-18-to-11db-nov-25/
GitHub README: https://github.com/alisson-anjos/ComfyUI-Qwen3.5-H3
Hugging Face README・重み: https://huggingface.co/Alissonerdx/Qwen3.5-9B-Minimax-H3

## 変更履歴

- 2026-12-29: 初回登録
