---
name: "生成AI研究室(134) Ostris H3 Image VAE——H3 ImageのVAEデコーダだけを再学習し、小さな顔と細かい文字を直す"
genre: "image-gen"
url: "https://make-profit.net/2026/11/28/genai-lab-134-ostris-h3-image-vae-decoder-only-finetune-small-faces-small-text-less-oversharpening-fp16-1-17gb-comfyui-load-vae-drop-in-diffusers-encoder-unchanged-nov-25-2026-16gb/"
published: "2026-11-28"
flags: ["unverified"]
risk_notes: "小さな顔・文字の品質改善と過剰なシャープさの緩和はモデル作者の説明。記事著者は未検証としており、モデルカードにも比較数値や処理時間の記載は確認できない。記事が述べるFP16ファイル容量1.17GBは今回確認したモデルカード本文では確認できなかった。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Phantom_202601/status/2126470714610135392"]
fetched_at: "2027-01-02T01:52:10.314010+00:00"
---

# 生成AI研究室(134) Ostris H3 Image VAE——H3 ImageのVAEデコーダだけを再学習し、小さな顔と細かい文字を直す

## テーマ

- MiniMax H3 ImageのVAEデコーダだけを追加学習したOstris H3 Image VAEについて、モデル作者の説明と利用手順を紹介する記事。

## 著者の主張

- 記事は、細かすぎるシャープさをなだらかにし、小さな顔や文字の品質を上げるという作者の説明を紹介している。記事著者は、同じlatentを公式VAEと差し替えたVAEでデコードして比較する方法を提案している。記事著者自身は未検証と記載。

## 裏取り・注意点

- Ostrisのモデルカードは、デコーダのみをfine-tuneしたこと、エンコーダが無変更であること、ComfyUIではostris_h3_image_vae_fp16.safetensorsをComfyUI/models/vae/に置いて標準VAEの代わりに選ぶ手順を記載している。Diffusers向けにはリポジトリルートがAutoencoderKLMiniMaxH3Imageチェックポイントであり、該当クラスはdiffusersのmainにあると説明している。画質改善はモデル作者の説明で、独立した性能測定や記事著者による動作確認は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://make-profit.net/2026/11/28/genai-lab-134-ostris-h3-image-vae-decoder-only-finetune-small-faces-small-text-less-oversharpening-fp16-1-17gb-comfyui-load-vae-drop-in-diffusers-encoder-unchanged-nov-25-2026-16gb/
モデル作者のカード: https://huggingface.co/ostris/ostris_h3_image_vae

## 変更履歴

- 2027-01-02: 初回登録
