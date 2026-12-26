---
name: "LLM-jp-4.2-8b-thinking-FP8"
genre: "other"
url: "https://huggingface.co/llm-jp/llm-jp-4.2-8b-thinking-FP8"
model: "llm-jp/llm-jp-4.2-8b-thinking-FP8"
license: "apache-2.0"
downloads: 23
likes: 1
created: "2026-12-22"
updated: "2026-12-25"
flags: ["unverified"]
risk_notes: "モデルカードに必要なGPU・メモリなどの具体的なハードウェア要件は記載されていない。ローカル実行できる環境は利用者側で確認が必要。公式評価の数値は元の llm-jp-4.2-8b-thinking についての記載で、FP8版固有の独立評価とは確認できない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/mei_dai7158/status/2136371072442437673"]
fetched_at: "2026-12-26T05:00:00+00:00"
---

# LLM-jp-4.2-8b-thinking-FP8

## 出来ること

- テキスト生成用のLLM。モデルカードにはTransformersでの直接読み込み、pipeline利用、vLLMまたはSGLangでのサーバー起動例が掲載されている。

## 目的・背景

- 国立情報学研究所 大規模言語モデル研究開発センターが開発したLLM-jp-4.2 8B ThinkingのFP8量子化版。研究開発モデルとして公開されており、モデルカードは本モデル群を本番サービスへ直接使うことを想定していないと説明している。

## 収録ファイル

- Hugging Face上のFP8版モデルリポジトリ。モデルカードのtensor type表示はBF16およびF8_E4M3。

## 実行条件

- モデルカードにTransformersとvLLM、SGLangでの実行例がある。Transformers例では transformers と accelerate、サーバー例では vLLM または SGLang を使う。GPU・メモリ等の具体的な必要量は記載なし。

対応言語: モデルカードのタグにEnglishおよびJapaneseがある。タグ表記に基づく確認で、各言語の性能水準を示すものではない。（出典: https://huggingface.co/llm-jp/llm-jp-4.2-8b-thinking-FP8）
日本語対応: 日本語を含むモデルタグがあり、公式告知はLLM-jp-4.2を「日本語に強い」モデルシリーズと説明。FP8版固有の言語別性能は別途確認できていない。（出典: https://llmc.nii.ac.jp/topics/llm-jp-4-2-8b/）

## 使い方

- モデルカードの例では、Transformersでpipeline('text-generation', model='llm-jp/llm-jp-4.2-8b-thinking-FP8')を利用する方法と、AutoTokenizer/AutoModelForCausalLMで読み込んでチャットテンプレートを適用し生成する方法を掲載。vLLMでは pip install vllm の後に vllm serve "llm-jp/llm-jp-4.2-8b-thinking-FP8" を実行する例がある。

## 変更履歴

- 2026-12-26: 初回登録
