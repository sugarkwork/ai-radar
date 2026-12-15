---
name: "Qwen3.8-27B"
genre: "model-serving"
url: "https://huggingface.co/Qwen/Qwen3.8-27B"
model: "Qwen/Qwen3.8-27B"
license: "apache-2.0"
downloads: 3986003
likes: 21514
created: "2026-08-05"
updated: "2026-11-07"
flags: []
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2120414479074673075"]
fetched_at: "2026-12-15T08:08:41.675906+00:00"
---

# Qwen3.8-27B

## 出来ること

- 公式モデルカードでは、27Bパラメータの視覚言語モデルとして、画像・動画の理解、コーディング、調査、複数段階のエージェントタスクなどを説明している。思考モードは既定で有効で、リクエストごとに無効化でき、reasoning_effortで深さを調整できるという説明もある。これらはモデル提供者の記述であり、独立した実測結果ではない。

## 目的・背景

- Qwenのオープンモデル系列のモデルとして公開されている。公式カードの説明では、ネイティブのコンテキスト長は262,144トークンで、YaRNを使った拡張手順も掲載されている。

## 収録ファイル

- 公式ページは、Hugging Face Transformers形式のモデル重みと設定ファイルを含むと記載。Safetensors、BF16、ページ表示上のモデルサイズは28B params。

## 実行条件

- 公式カードにはTransformers、vLLM、SGLangなどの利用例がある。Transformers例ではtransformersとaccelerateをインストールし、AutoProcessorとAutoModelForMultimodalLMで読み込む。vLLM例ではpipでvllmをインストールしてvllm serveを実行する。必要なハードウェア資源や各例の実環境での動作は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式ページの例では、Transformersでpipeline("image-text-to-text", model="Qwen/Qwen3.8-27B")を使う方法、およびvLLMで pip install vllm の後に vllm serve "Qwen/Qwen3.8-27B" を実行する方法が示されている。長文向けには、vLLM等でYaRN設定を与えて最大1,000,000トークンに拡張する手順も掲載されている。

## 変更履歴

- 2026-12-15: 初回登録
