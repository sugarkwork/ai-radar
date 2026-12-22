---
name: "Nemotron-Labs-Sigma-8B-instruct"
genre: "other"
url: "https://huggingface.co/nvidia/Nemotron-Labs-Sigma-8B-instruct"
model: "nvidia/Nemotron-Labs-Sigma-8B-instruct"
license: "other"
downloads: 2281
likes: 8
created: "2026-10-05"
updated: "2026-12-06"
flags: []
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122497959438737832"]
fetched_at: "2026-12-22T12:21:46Z"
---

# Nemotron-Labs-Sigma-8B-instruct

## 出来ること

- NVIDIAのモデルカードによると、8Bパラメータのinstruction-following向け連続拡散言語モデル。会話、質問応答、推論、コード生成を用途として挙げ、テキストをブロック単位で並列生成すると説明している。これらはモデル提供元の説明であり、独立した性能評価ではない。

## 目的・背景

- 対応するBaseモデルを教師あり微調整したInstruct版。提供元は、拡散方式による並列デコードや少ステップ生成の研究・利用を想定用途としている。

## 収録ファイル

- Hugging Faceの対象リポジトリにモデルカードと重みが掲載されている。モデルカードはSafetensors形式とBF16/F32のテンソル型を表示。全ファイル構成はここでは列挙しない。

## 実行条件

- モデルカード記載ではPyTorch 2.4以上、Transformers 4.55以上が必要。CUDA対応NVIDIA GPU上でbfloat16を使用し、Linuxが対応OSとして記載されている。CPU推論は非対応。会話入力は同梱chat templateを使い、入力と生成の合計上限は8,192 tokens。対応言語として英語が記載されている。

対応言語: モデルカードの入力欄では英語を対応言語として記載。（出典: https://huggingface.co/nvidia/Nemotron-Labs-Sigma-8B-instruct）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、`AutoTokenizer.from_pretrained` と `AutoModel.from_pretrained` に対象リポジトリ名と `trust_remote_code=True` を指定し、モデルをCUDAへ移してbfloat16・evalモードにする。会話履歴を `apply_chat_template` で整形し、トークン化した後、`generate` を呼び出す。例の推奨設定は `sampler="ddim"`、`time_schedule="log_snr"`、`steps=32`、`block_length=32`、`guidance_scale=3.0`、`score_temp=0.3`。コードは出典ページ掲載の手順であり、この登録では実行確認していない。

## 変更履歴

- 2026-12-22: 初回登録
