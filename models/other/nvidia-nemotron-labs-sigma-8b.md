---
name: "Nemotron-Labs-Sigma-8B"
genre: "other"
url: "https://huggingface.co/nvidia/Nemotron-Labs-Sigma-8B"
model: "nvidia/Nemotron-Labs-Sigma-8B"
license: "other"
downloads: 1951
likes: 10
created: "2026-10-05"
updated: "2026-12-06"
flags: []
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122497959438737832"]
fetched_at: "2026-12-22T12:21:33Z"
---

# Nemotron-Labs-Sigma-8B

## 出来ること

- NVIDIAのモデルカードは、連続空間拡散によるテキスト生成モデルと説明している。トークンをブロック単位で並列に生成し、DDPMまたはDDIMのデノイズ設定を調整できる。これはベースモデルで、指示追従用ではなく、研究・ファインチューニング等の出発点として案内されている。

## 目的・背景

- カード記載の用途は、拡散ベースの並列テキスト生成の研究、サンプリング、蒸留、軌道誘導、下流アシスタントへのファインチューニング。性能に関する記述と速度値はNVIDIAの説明・報告であり、ここで独立に検証した結果ではない。

## 収録ファイル

- Hugging Faceの公式モデルリポジトリにSafetensors形式の重みが掲載されている。

## 実行条件

- モデルカード記載ではLinux、PyTorch 2.4以上、Transformers 4.55以上、CUDA対応のNVIDIA GPU、bfloat16が必要。CPU推論はサンプラーの数値劣化により利用不可とされる。リポジトリの推論コードを読み込む例ではtrust_remote_code=Trueを指定する。

対応言語: モデルカードは入力・出力を英語対応と記載。（出典: https://huggingface.co/nvidia/Nemotron-Labs-Sigma-8B）
日本語対応: モデルカードに明記された対応言語は英語。日本語対応の記載は確認できず、対応可否は不明。（出典: https://huggingface.co/nvidia/Nemotron-Labs-Sigma-8B）

## 使い方

- カードの例では、AutoTokenizer.from_pretrained(repo, trust_remote_code=True)とAutoModel.from_pretrained(repo, trust_remote_code=True)で読み込み、モデルをCUDA・bfloat16に設定してgenerateを呼ぶ。例の設定はDDIM、log_snr、steps=32、block_length=32。カードにはTransformersのパイプライン例やvLLM・SGLangのサービング例もある。実行成功は独立確認していない。

## 変更履歴

- 2026-12-22: 初回登録
