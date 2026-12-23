---
name: "Sage-A1.5-27B"
genre: "model-serving"
url: "https://huggingface.co/InternScience/Sage-A1.5-27B"
model: "InternScience/Sage-A1.5-27B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "モデルカードの手順に沿った実機動作、必要な計算資源、再現性は独立に確認していない。性能値もカード記載の評価結果であり、評価条件は記載範囲に限られる。"
downloads: 353
likes: 13
created: "2026-12-22"
updated: "2026-12-23"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2135708888020176917"]
fetched_at: "2026-12-23T21:35:28Z"
---

# Sage-A1.5-27B

## 出来ること

- モデルカードでは、複数段階の科学的調査・分析・検証向けの27Bモデルと説明され、画像を含むTransformers利用例、vLLM/SGLangのサーバ起動例が掲載されている。著者はサブエージェントへのタスク委譲、検証モード、ツール利用などの機能を説明している。これらの効果や性能は配布者の説明・評価結果であり、独立に確認したものではない。

## 目的・背景

- 配布者は、複数段階の調査・分析・検証を要する科学タスク向けとして説明している。

## 収録ファイル

- Hugging Face Transformers形式の重みと設定ファイルを含むとモデルカードに記載。

## 実行条件

- モデルカードにはTransformersのpipelineおよびAutoProcessor/AutoModelForMultimodalLMの例がある。サーバ利用例はvLLMまたはSGLangで、標準設定のコンテキスト長は262,144トークンと記載。SGLang例にはtrust-remote-code指定が含まれる。必要GPUメモリなどの具体的な要件は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのTransformers例では、pipeline("text-generation", model="InternScience/Sage-A1.5-27B")を作成して画像とテキストを含むメッセージを渡す方法、およびAutoProcessorとAutoModelForMultimodalLMで読み込んでgenerateする方法を掲載。サーバ例ではvLLMの`vllm serve InternScience/Sage-A1.5-27B`、SGLangの`sglang serve --model-path InternScience/Sage-A1.5-27B`などを案内している。手順の出典は公式モデルカード。

## 変更履歴

- 2026-12-23: 初回登録
