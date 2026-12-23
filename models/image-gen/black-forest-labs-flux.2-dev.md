---
name: "FLUX.2 [dev]"
genre: "image-gen"
url: "https://huggingface.co/black-forest-labs/FLUX.2-dev"
model: "black-forest-labs/FLUX.2-dev"
license: "other"
downloads: 328443
likes: 2707
created: "2025-11-22"
updated: "2026-11-19"
flags: ["unverified"]
risk_notes: "投稿者はFP8混合主モデル35.5GBとテキストエンコーダー18GBを挙げ、48GB GPUでオフロードすれば実行可能と述べているが、公式モデルカード／READMEではこの構成の容量・実行条件を確認できない。公式Diffusers記事の別構成ではCPUオフロード時も約62GBとされており、投稿の数値や48GBでの実行可否は未検証。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/wquguru/status/2122910450111443289"]
fetched_at: "2026-12-24T00:00:00+09:00"
---

# FLUX.2 [dev]

## 出来ること

- 公式モデルカードは、FLUX.2 [dev]をテキスト指示による画像生成、画像編集、複数画像の組み合わせに対応する32Bパラメータのrectified flow transformerと説明している。モデルカードにはDiffusersで画像を読み込み、promptとともに処理する例が掲載されている。

## 目的・背景

- Black Forest Labsは、研究やクリエイティブ用途のワークフロー開発向けに重みを公開したと説明している。利用条件はFLUX [dev] Non-Commercial License等に従う。

## 収録ファイル

- 公式Hugging FaceリポジトリにはREADME、LICENSE.md、モデル重みなどが掲載されている。モデルカード上でリポジトリはgatedと表示され、重みへのアクセスにはHugging Face情報の共有同意が必要とされている。

## 実行条件

- 公式モデルカードの例はDiffusers、Transformers、Accelerateをインストールし、モデルをbfloat16・CUDAで読み込む。消費者向けGPUでのローカル実行案内は公式リポジトリのDiffusers資料に誘導されている。投稿者が挙げたFP8混合重み構成のVRAM条件は公式資料で確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードの例では、DiffusionPipeline.from_pretrainedでblack-forest-labs/FLUX.2-devを読み込み、画像とpromptを渡して実行する。公式READMEはローカル利用について専用Diffusers資料を案内している。

## 変更履歴

- 2026-12-23: 初回登録
