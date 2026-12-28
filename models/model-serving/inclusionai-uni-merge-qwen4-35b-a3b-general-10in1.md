---
name: "Uni-Merge-Qwen4-35B-A3B-General-10in1"
genre: "model-serving"
url: "https://huggingface.co/inclusionAI/Uni-Merge-Qwen4-35B-A3B-General-10in1"
model: "inclusionAI/Uni-Merge-Qwen4-35B-A3B-General-10in1"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "評価値は配布者が記載したベンチマーク結果で、独立した再現確認はしていない。投稿の「35B architecture with just 3B active parameters」はベース名の35B-A3B表記と整合するが、カード上のモデルサイズ表示は57B parametersのため、総パラメータ数と有効パラメータ数の表現には差がある。"
downloads: 170
likes: 19
created: "2026-12-27"
updated: "2026-12-27"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/27_bishal/status/2137171704061596111"]
fetched_at: "2026-12-28T01:03:28Z"
---

# Uni-Merge-Qwen4-35B-A3B-General-10in1

## 出来ること

- 配布者は、コーディング、数学・推論、視覚理解、エージェント関連を含む複数分野の能力を1つのチェックポイントに統合したと説明している。モデルカードには22ベンチマークの比較表が掲載されている。

## 目的・背景

- Qwen4-35B-A3Bを基盤に、10個の専門モデル（フルBF16 3件、PEFT LoRAまたは外科的アダプター7件）を統合したと配布者は説明している。統合手法としてBase-Anchored Zero-Init CalibFlowを挙げ、再学習を行わないとしている。

## 収録ファイル

- Hugging Faceのモデル配布ページにBF16のSafetensorsチェックポイントがある。モデルカードは、別のGGUF配布リポジトリにQ4_K_M、Q5_K_M、Q6_K、Q8_0と視覚プロジェクターを案内している。

## 実行条件

- モデルカードのTransformers例は、AutoModelForImageTextToTextとAutoProcessorを使い、bfloat16でモデルを読み込む。vLLM例ではdtype=bfloat16、tensor-parallel-size=2、max-model-len=32768を指定している。実際に必要なメモリは環境や形式に依存し、ここでは独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのQuick StartにTransformersとvLLMの読み込み例がある。カード記載の評価では、通常の19項目をllama.cpp BF16、max_tokens=8192（該当時thinking有効）で実行し、MLLMの3項目はeffort=low、max_tokens=4096としている。評価値は配布者の報告。

## 変更履歴

- 2026-12-28: 初回登録
