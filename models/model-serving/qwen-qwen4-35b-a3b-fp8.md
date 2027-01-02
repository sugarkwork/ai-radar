---
name: "Qwen4-35B-A3B-FP8"
genre: "model-serving"
url: "https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8"
model: "Qwen/Qwen4-35B-A3B-FP8"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "MTP更新による生成速度向上と出力品質への影響なしはモデルカード上の作者説明で、独立した実測結果は確認していない。必要なGPUメモリなど具体的な実行要件は、確認したモデルカード範囲に明記がない。"
downloads: 582644
likes: 1196
created: "2026-12-03"
updated: "2026-12-08"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ai_hakase_/status/2130226858411065406"]
fetched_at: "2027-01-02T05:25:50.841531+00:00"
---

# Qwen4-35B-A3B-FP8

## 出来ること

- Qwen公式モデルカードでは、FP8量子化済みウェイトと設定ファイルを公開し、Hugging Face Transformers形式で利用できるとしている。Transformers、vLLM、SGLang、TokenSpeedとの互換性を記載。モデルカードはQwen4をVision Encoder付きのCausal Language Modelと説明し、ネイティブのコンテキスト長を1,048,576トークンとしている。これらは配布者の仕様説明であり、ここでは独立実測していない。

## 目的・背景

- Qwen4-35B-A3BモデルをFP8ウェイトで利用し、対応する推論環境で実行するための配布ページ。モデルカードによると、2026-12-07にMulti-Token Prediction（MTP）モジュールを更新し、メインモデルのウェイトは変更していない。配布者は生成速度の改善と出力品質への影響なしを説明している。

## 収録ファイル

- モデルカードの説明では、FP8量子化済みモデルウェイトと設定ファイルを収録。モデルカードにはQwen4 Tokenizer/Processorの参照実装も案内されており、tokenizerインスタンス生成時はtiktoken依存とtrust_remote_code=Trueが必要と記載されている。

## 実行条件

- 公式モデルカードはTransformers、vLLM、SGLang、TokenSpeedなどとの互換性を記載し、vLLMとSGLangの起動例を掲載している。具体例としてvLLMではpipでvllmを導入後、vllm serve "Qwen/Qwen4-35B-A3B-FP8"を実行する。必要GPUメモリ、推奨GPU、最小バージョンなどの具体的なハードウェア・バージョン要件は確認したモデルカード範囲に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の例では、Transformersのpipeline("image-text-to-text", model="Qwen/Qwen4-35B-A3B-FP8")でパイプラインを作成する。また、vLLMの場合はpip install vllmの後にvllm serve "Qwen/Qwen4-35B-A3B-FP8"を実行し、localhost:8000のOpenAI互換APIへリクエストする。SGLangの起動例もモデルカードに掲載されている。実行例は公式記載の手順であり、この確認では実機実行していない。

## 変更履歴

- 2027-01-02: 初回登録
