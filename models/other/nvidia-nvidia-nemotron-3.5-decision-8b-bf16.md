---
name: "NVIDIA Nemotron 3.5 Decision 8B BF16"
genre: "other"
url: "https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16"
model: "nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16"
license: "openmdw-1.1"
downloads: 1777
likes: 71
created: "2026-11-06"
updated: "2026-12-15"
flags: ["unverified"]
risk_notes: "Transformers 5.23.0以降、PyTorch、CUDA GPUが必要。公式例ではBF16重みに約17 GBと推論オーバーヘッド分のGPUメモリを見込む。投稿の「128K」はモデルカードに記載された上限と一致する。スループット用の共有状態レイアウトでは予測が変わり精度が下がる場合があると公式資料が説明している。投稿にある用途・効果は投稿者の説明であり、特定ワークロードでの効果は未確認。"
type: "model"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/logang2008/status/2133125072974119233"]
fetched_at: "2026-12-16T15:15:48Z"
---

# NVIDIA Nemotron 3.5 Decision 8B BF16

## 出来ること

- テキストまたはJSONの状態と質問を入力し、候補選択（choice）、真偽（noul）、順序尺度のスコア（score）を返す意思決定モデル。各質問の選択肢について確率を出し、文章を生成しない。モデルカードは、分類・トリアージ、モデルやツールの選択、ゲーティングなどを用途例として挙げる。これらは用途の説明であり、個別タスクでの有効性を保証するものではない。

## 目的・背景

- 大規模モデルに渡す前の判断を担い、エージェントのルーティングやツール選択などに利用するモデルとしてNVIDIAが公開。モデルカードによると、通常は質問ごとに個別の読み取りを行う。複数質問で状態を共有するスループット用レイアウトもあるが、予測が変化し精度が下がる場合があるため、対象タスクで比較するよう記載されている。

## 収録ファイル

- Hugging Faceの公式モデルリポジトリにあるBF16チェックポイント。モデルカードはライセンスをOpenMDW License Agreement 1.1と記載し、ダウンロード条件も同ライセンスに従うとしている。

## 実行条件

- 公式モデルカード記載: Transformers 5.23.0以降、PyTorch、CUDA GPUが必要。BF16重みに約17 GBと推論オーバーヘッド分のメモリを見込む。対応GPUはNVIDIA Ampere以降（compute capability 8.0+）。モデルカードの上限は各モデル読み取りあたり131,072トークン（128K）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードのQuick Startでは、Transformersのdecision pipelineにモデルID `nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16`、`trust_remote_code=True`、CUDAデバイス、`torch.bfloat16`を指定してロードする。基本形: `from transformers import pipeline`、`import torch`、`decide = pipeline("decision", model="nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16", trust_remote_code=True, device=0, dtype=torch.bfloat16)`。これは公式資料の手順であり、この環境での実行確認はしていない。

## 変更履歴

- 2026-12-16: 初回登録
