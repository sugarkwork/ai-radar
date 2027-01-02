---
name: "Ostris H3 Image VAE——MiniMax H3 ImageのVAEデコーダを差し替える手順と、動画側VAEとの位置づけ"
genre: "article"
url: "https://x.com/Phantom_202601/status/2126470902737146081"
published: "2026-11-28"
flags: ["unverified"]
risk_notes: "記事内のOstris H3 Image VAEの画質改善効果は作者の説明に基づき、記事著者による実機検証はありません。前後比較の数値、処理時間、学習データの詳細も記事およびモデルカードでは確認できません。記事に記載された動画側VAEとの比較表は著者の整理です。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/Phantom_202601/status/2126470902737146081"]
fetched_at: "2027-01-02T00:52:31.916451+00:00"
---

# Ostris H3 Image VAE——MiniMax H3 ImageのVAEデコーダを差し替える手順と、動画側VAEとの位置づけ

## テーマ

- MiniMax H3 ImageのVAEデコーダ差し替えと、動画側のSol-H3-VAE・LightVAE・Seamless Animeとの位置づけを解説する記事。

## 著者の主張

- 記事著者は、Ostris H3 Image VAEをMiniMax H3 Imageのデコーダだけを追加学習したものと紹介し、ComfyUIではファイルを `ComfyUI/models/vae/` に置き、`Load VAE` で標準VAEの代わりに選ぶ手順を記載しています。記事は作者の説明として、小さな顔や細かい文字の品質改善、過度に鋭い細部の平滑化を挙げています。また、動画モデル向けの高速化・絵柄変更用VAEとの用途の違いを整理しています。

## 裏取り・注意点

- Ostrisのモデルカードは、MiniMax H3 Image VAEのデコーダのみの微調整であること、ComfyUIでの配置先と標準VAEとの置換方法、Diffusersでエンコーダが変更されていないことを記載しています。記事著者は当該モデルを未検証で、画質改善の数値や処理時間、学習データの詳細は確認できていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（著者本人、2026-11-28）: https://make-profit.net/2026/11/28/genai-lab-134-ostris-h3-image-vae-decoder-only-finetune-small-faces-small-text-less-oversharpening-fp16-1-17gb-comfyui-load-vae-drop-in-diffusers-encoder-unchanged-nov-25-2026-16gb/
Ostris公式モデルカード: https://huggingface.co/ostris/ostris_h3_image_vae

## 変更履歴

- 2027-01-02: 初回登録
