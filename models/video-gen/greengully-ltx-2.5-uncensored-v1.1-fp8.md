---
name: "LTX-2.5-uncensored-v1.1-FP8"
genre: "video-gen"
url: "https://huggingface.co/GreenGully/LTX-2.5-uncensored-v1.1-FP8"
model: "GreenGully/LTX-2.5-uncensored-v1.1-FP8"
license: "unknown"
downloads: 4456
likes: 9
created: "2026-12-07"
updated: "2026-12-07"
flags: ["unverified"]
risk_notes: "投稿にある「RTX 3090 16GBで実行可能」という条件はモデルカードで確認できず、実行可否は未確認。ライセンスもHugging Face上でunknown。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ggboy16888/status/2132200131126825062"]
fetched_at: "2026-12-26T22:46:44Z"
---

# LTX-2.5-uncensored-v1.1-FP8

## 出来ること

- 配布者のモデルカードでは、テキストからの動画生成、画像からの動画生成、動画から動画への制御、音声入力を含む生成モードを案内している。カードはEros10 NSFW LoRAなど5種の調整を重みへ統合したと説明し、4ステップ生成例とIC-LoRA用プロンプト形式も掲載。これらの品質・効果の説明は配布者の主張で、独立検証はしていない。

## 目的・背景

- 配布者はLTX Video-2.5をベースに、複数の調整を統合したuncensored版として公開している。

## 収録ファイル

- モデルカード記載の構成は、FP8 scaled Transformer（約21.5 GB）、int8 Gemma4 12Bテキストエンコーダー（約13.2 GB）、音声VAE（約365 MB）、動画VAE（約1.47 GB）。GGUF版の量子化サイズも案内されている。

## 実行条件

- 配布者の推奨設定は1280×720、124フレーム、24 fps、8ステップ（最大16）、CFG 1.0〜4.0。ComfyUIで最新のcomfyui-gguf-loader nightlyを使うよう記載がある。RTX 3090 16GBで動作するという投稿の記述は、カード上で確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードはComfyUIでの利用を案内し、ComfyUI Managerのchannelを「Channel (remote)」に変更してcomfyui-gguf-loaderを検索し、最新nightlyを導入する手順を示す。4ステップのテキスト動画例と、画像・台本を使う画像動画例も掲載。IC-LoRAを使う場合は[VISUAL]、[SPEECH]、[SOUNDS]のタグでプロンプトを構成するよう説明している。

## 変更履歴

- 2026-12-26: 初回登録
