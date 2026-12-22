---
name: "Nemotron-Labs-Sigma-3B"
genre: "other"
url: "https://huggingface.co/nvidia/Nemotron-Labs-Sigma-3B"
model: "nvidia/Nemotron-Labs-Sigma-3B"
license: "other"
downloads: 2312
likes: 10
created: "2026-10-05"
updated: "2026-12-06"
flags: []
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122497959438737832"]
fetched_at: "2026-12-22T12:22:13Z"
---

# Nemotron-Labs-Sigma-3B

## 出来ること

- NVIDIAのモデルカードでは、3Bパラメータの連続拡散型言語モデルと説明されている。テキストを連続埋め込み空間でブロック単位に並列生成し、DDPMまたはDDIMの反復ステップで更新する。これはカードに記載された機能説明であり、独立した性能検証結果ではない。

## 目的・背景

- Base（事前学習済み）モデル。NVIDIAは、並列デコードによる言語生成の研究、ファインチューニング、蒸留の出発点として案内しており、指示追従用途には対応するInstruct版を案内している。

## 収録ファイル

- モデルカードのリポジトリ一覧には、重みファイル（model-00001-of-00002.safetensors、model-00002-of-00002.safetensors）、設定ファイル、トークナイザー関連ファイル、推論コードが掲載されている。

## 実行条件

- 公式カード記載ではPyTorch 2.4以上、Transformers 4.55以上、Linux、NVIDIA GPU（bfloat16）が必要。CPU推論はサポートされない。リポジトリの推論コードを読み込むため trust_remote_code=True を指定する。利用はNVIDIA Nemotron Open Model Licenseに従う。

対応言語: モデルカードで明記されている対応言語は英語。（出典: https://huggingface.co/nvidia/Nemotron-Labs-Sigma-3B）
日本語対応: モデルカードの対応言語欄は英語と記載。日本語対応は明記されておらず、この資料だけでは判断できない。（出典: https://huggingface.co/nvidia/Nemotron-Labs-Sigma-3B）

## 使い方

- 公式カードの例では、AutoTokenizer.from_pretrained と AutoModel.from_pretrained にリポジトリ名と trust_remote_code=True を指定して読み込み、モデルをCUDAへ移してbfloat16で評価モードにする。入力文をトークン化し、model.generate に sampler="ddim"、time_schedule="log_snr"、steps=32、block_length=32、guidance_scale=3.0、score_temp=0.3 を渡して生成する。出力トークンはtokenizer.decodeでデコードする。カードは推奨設定としてDDIM-32/16/8/4の値も示し、ステップ数を減らすと生成が速くなる一方、品質が下がる場合があると説明している。

## 変更履歴

- 2026-12-22: 初回登録
