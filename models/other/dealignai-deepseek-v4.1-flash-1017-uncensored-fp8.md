---
name: "DeepSeek-V4.1-Flash-1017-UNCENSORED-FP8"
genre: "other"
url: "https://huggingface.co/dealignai/DeepSeek-V4.1-Flash-1017-UNCENSORED-FP8"
model: "dealignai/DeepSeek-V4.1-Flash-1017-UNCENSORED-FP8"
license: "mit"
flags: ["unverified"]
risk_notes: "作者は拒否動作を除去したモデルと説明し、危険な要求を含む独自ベンチマークの結果も掲載しているが、いずれも作者による記述で独立検証は未確認。利用には18歳以上などのゲート条件が記載されている。"
downloads: 6755
likes: 834
created: "2026-10-18"
updated: "2026-10-18"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/mingzi206/status/2125192798945374241"]
fetched_at: "2026-12-28T01:43:08.907426+00:00"
---

# DeepSeek-V4.1-Flash-1017-UNCENSORED-FP8

## 出来ること

- モデルカードでは、画像・動画入力、ツール呼び出し、推論強度の指定に対応し、拒否動作を除去したモデルと説明されています。これらの機能説明は配布者による記載です。

## 目的・背景

- DeepSeek-V4.1-Flash-1017を基に、配布者が拒否動作を除去したとして公開した重みです。作者は重みへの変更であり、追加学習やプロンプトテンプレートの改変ではないと説明しています。

## 収録ファイル

- モデルカードによると、FP8 e4m3重み、ue8m0ブロックスケール、FP4エキスパートを含み、safetensors 48 shardとDeepSeekのreference inference/encodingを収録。Hugging Faceのページには763B parametersと表示されています。

## 実行条件

- 作者のreference engine手順ではFP8対応GPUが必要で、検証環境として4×H200を記載。CUDA 12.8、torch cu128などのビルド条件も案内されています。作者はH100/B200/B300を動作見込みとしていますが、記載上の実機検証環境とは区別が必要です。利用にはモデルへのアクセス申請が必要で、配布者の条件として18歳以上、適用法令に従う利用などが記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードには、TransformersのpipelineおよびAutoModelForCausalLMによるロード例、vLLM/SGLangでのサーバー起動例、reference engine向けのHF重み変換と実行例があります。SGLang向けにはreasoning parser、tool-call parser、TP/EP設定などの指定も掲載されています。手順と対応機能はモデルカードの記載に基づき、こちらで実行確認はしていません。

## 変更履歴

- 2026-12-28: 初回登録
