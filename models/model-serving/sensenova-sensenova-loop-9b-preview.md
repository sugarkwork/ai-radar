---
name: "SenseNova-Loop-9B-Preview"
genre: "model-serving"
url: "https://huggingface.co/sensenova/SenseNova-Loop-9B-Preview"
model: "sensenova/SenseNova-Loop-9B-Preview"
license: "apache-2.0"
downloads: 2918
likes: 317
created: "2026-10-28"
updated: "2026-11-14"
flags: ["unverified"]
risk_notes: "投稿の512Kコンテキストやベンチマーク値は、対象のPreviewモデルカードでは確認できない。公式モデルカードの学習コンテキスト上限は262,144 tokens。投稿にある16GB環境での動作も未確認。比較性能や実行環境の条件をPreviewモデルの確認済み仕様として扱わないこと。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/NFT_Chen/status/2122695972341899760"]
fetched_at: "2026-12-23T02:18:10Z"
---

# SenseNova-Loop-9B-Preview

## 出来ること

- 公式モデルカードでは、テキストと画像を入力し、テキストを出力するマルチモーダル言語モデルと説明されている。文書理解、コーディング、外部ツールとの対話を含む用途を想定。これらは公式の説明であり、個別タスクでの性能を独立に確認したものではない。

## 目的・背景

- SenseNovaの公式説明によると、32層のうち中間24層を共有重みで2回実行し、1回のforward passで56層分の計算を行うlooped decoderと、2-stream mHCを組み合わせる。公式モデルカードは学習コンテキストを最大262,144 tokensと記載している。

## 収録ファイル

- Hugging Faceの対象リポジトリにはBF16のモデル重みが掲載され、モデルカードはApache License 2.0と記載している。

## 実行条件

- 公式モデルカードの確認済み推論環境はTransformers 5.18.0、PyTorch 2.11.0、CUDA 13.0。PyTorchはCUDA環境に適合するビルドを先に導入するよう記載されている。必要なGPUメモリ量や16GB機での動作は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカード掲載の手順例：CUDA環境に適合するPyTorchを導入後、`python -m pip install "transformers==5.18.0" accelerate safetensors` を実行する。モデルID `sensenova/SenseNova-Loop-9B-Preview` を指定し、Transformersで `AutoModelForCausalLM.from_pretrained(..., trust_remote_code=True, device_map="auto")` として読み込む。これは文書に記載された手順であり、この環境での実行確認はしていない。

## 変更履歴

- 2026-12-23: 初回登録
