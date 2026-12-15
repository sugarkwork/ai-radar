---
name: "Quark-150M-1M-RL"
genre: "other"
url: "https://huggingface.co/empero-ai/Quark-150M-1M-RL"
model: "empero-ai/Quark-150M-1M-RL"
license: "apache-2.0"
downloads: 595
likes: 18
created: "2026-12-07"
updated: "2026-12-07"
flags: ["unverified"]
risk_notes: "作者によると、1Mトークンのコンテキストは128Kを超える範囲での検証が限定的。モデルは継続中のRL訓練のスナップショットで、本番用途の評価や安全性評価はされていない。llama.cpp用GGUFは現時点でupstream未マージのQuark対応forkが必要で、標準リリース版では読み込めないと配布者が説明している。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/EmperoAI/status/2130082812791341504"]
fetched_at: "2026-12-15T07:37:10Z"
---

# Quark-150M-1M-RL

## 出来ること

- 約1億6500万パラメータ、最大1,048,576トークンのコンテキストを持つチャットモデル。モデルカードには、会話、ツール呼び出し、長文脈処理の用途が説明されている。Transformers、vLLM、SGLangなどから利用する手順も掲載されている。ベンチマークや性能値は作者が記載した評価であり、独立した実測ではない。

## 目的・背景

- 小規模言語モデルのアーキテクチャ、訓練動態、長文脈、基盤モデルからの強化学習を研究するための研究用モデルとして公開されている。モデルカードでは、運用製品ではなく、本番用途の評価や安全性評価を実施していないと説明されている。

## 収録ファイル

- 対象リポジトリにはmodel.safetensors、Quark用の構成・モデル実装コード、tokenizer関連ファイル、チャットテンプレート、LICENSEがある。モデルカードはApache-2.0を表示。Base、SFT、RLの各チェックポイントとRLのGGUFは別リポジトリとして案内されている。

## 実行条件

- Transformers例はtrust_remote_code=Trueを指定し、パイプライン利用ではtransformersとaccelerateをインストールする手順。モデルカードにはvLLMおよびSGLangのサーバー起動例もある。GGUFをllama.cppで使う場合は、配布者の説明ではQuark対応quarkブランチのforkをビルドする必要があり、CUDA、CPU-only、AMD HIP、Vulkan、macOS Metalのビルド例が掲載されている。必要なメモリやOSごとの完全な対応条件はモデルカードに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformersの例：`from transformers import pipeline`、`pipe = pipeline("text-generation", model="empero-ai/Quark-150M-1M-RL", trust_remote_code=True)`としてから、`[{"role":"user","content":"Who are you?"}]`形式のメッセージを渡す。公式モデルカードにはvLLMで`pip install vllm`後に`vllm serve "empero-ai/Quark-150M-1M-RL"`を実行する例もある。モデルカード記載の手順であり、この環境での実行確認はしていない。

## 変更履歴

- 2026-12-15: 初回登録
