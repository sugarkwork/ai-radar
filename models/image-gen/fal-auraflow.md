---
name: "AuraFlow"
genre: "image-gen"
url: "https://huggingface.co/fal/AuraFlow"
model: "fal/AuraFlow"
license: "apache-2.0"
downloads: 1018
likes: 657
created: "2024-07-11"
updated: "2024-07-18"
flags: []
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/cloneofsimo/status/2136455225162830325"]
fetched_at: "2026-12-26T04:39:32Z"
---

# AuraFlow

## 出来ること

- テキストプロンプトから画像を生成するモデル。Hugging FaceのページはDiffusersからの利用例を掲載しています。

## 目的・背景

- 配布者はAuraFlow v0.1をflow-basedなテキスト画像生成モデルと説明し、GenEvalでstate-of-the-artの結果を達成したと記載しています。これはモデルカード上の配布者による説明です。ページにはベータ版との記載もあります。

## 収録ファイル

- ページ上でSafetensors形式、モデル規模7Bパラメータと表示されています。

## 実行条件

- 掲載手順ではPython環境にTransformers、Accelerate、Protobuf、SentencePieceとGitHub版Diffusersをインストールし、CUDAデバイスで実行します。ページ上部の例ではDiffusers、Transformers、Accelerateをインストールし、Apple端末ではデバイスをmpsに切り替えるコメントがあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例ではAuraFlowPipeline.from_pretrained("fal/AuraFlow")でモデルを読み込み、CUDAへ移動します。プロンプトと高さ・幅1024、推論ステップ数50、guidance_scale 3.5を指定して画像を生成します。

## 変更履歴

- 2026-12-26: 初回登録
