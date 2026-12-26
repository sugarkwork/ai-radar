---
name: "SLM4ALL-v1"
genre: "model-serving"
url: "https://huggingface.co/slm4all/SLM4ALL-v1"
model: "slm4all/SLM4ALL-v1"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "意図分類やAgentルーティングなど個別用途での精度・実用性は、モデルカードに独立した評価結果がなく未確認。投稿にあるvLLM、SGLang、MLX、Ollama互換版の対応は、このモデルカードで確認できた範囲に含めていない。"
downloads: 93649
likes: 3
created: "2026-12-10"
updated: "2026-12-14"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/TiagerBao/status/2132631451703398418"]
fetched_at: "2026-12-26T11:59:08.307053+00:00"
---

# SLM4ALL-v1

## 出来ること

- 作者は、ローカル推論、エッジ展開、軽量なチャット・指示タスク向けのモデルと説明している。モデルカードにはTransformersを使うPythonの読み込み・生成例がある。用途ごとの精度や実用性は未確認。

## 目的・背景

- HuggingFaceTB/SmolLM2-135M-Instructを基にSLM4ALLがファインチューニングしたモデル。モデルカード記載の構成はLlamaForCausalLM、コンテキスト長8192、重みサイズ約257 MB。

## 収録ファイル

- モデルカードのファイル一覧にはmodel.safetensors、tokenizer.json、tokenizer_config.json、vocab.json、merges.txt、chat_template.jinjaなどが掲載されている。

## 実行条件

- モデルカードの例はPython、PyTorch、Transformersを使用し、torch_dtypeにbfloat16、device_mapにautoを指定する。モデルカードの例で使われる依存パッケージのバージョンや最低ハードウェア要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードのQuickstartでは、AutoTokenizer.from_pretrainedとAutoModelForCausalLM.from_pretrainedでモデルを読み込み、tokenizer.apply_chat_templateで入力を整形し、model.generateで生成する。これはモデルカードに掲載された手順であり、ここでは実機実行していない。

## 変更履歴

- 2026-12-26: 初回登録
