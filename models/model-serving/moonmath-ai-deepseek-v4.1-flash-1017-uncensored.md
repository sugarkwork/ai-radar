---
name: "Abyss 1 · DeepSeek V4.1 Flash 1017 (MoonMath-ai/DeepSeek-V4.1-Flash-1017-uncensored)"
genre: "model-serving"
url: "https://huggingface.co/MoonMath-ai/DeepSeek-V4.1-Flash-1017-uncensored"
model: "MoonMath-ai/DeepSeek-V4.1-Flash-1017-uncensored"
license: "mit"
downloads: 5201
likes: 216
created: "2026-11-04"
updated: "2026-12-09"
flags: ["unverified"]
risk_notes: "利用手順と評価値はモデルカードに記載された内容で、こちらでの実行・独立再現は未確認。カードは認可された安全性研究向けとし、有害な要求に応じる設計であること、非公開での利用を推奨している。性能値はカード記載の同一評価ハーネスによる作者報告であり、一般の利用時の品質を保証しない。モデル規模の「763B」は配布ページ上の値。基盤モデルの公式カードは552B backbone parametersと記載しており、両者の数え方の違いは確認できていない。実行に必要なハードウェア要件は確認した資料に明記なし。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/mingzi206/status/2120344312131227691"]
fetched_at: "2026-12-15T08:12:26Z"
---

# Abyss 1 · DeepSeek V4.1 Flash 1017 (MoonMath-ai/DeepSeek-V4.1-Flash-1017-uncensored)

## 出来ること

- 作者のモデルカードによると、拒否応答を減らす編集を行ったDeepSeek-V4.1-Flash-1017ベースのモデル。作者は一般能力が基盤モデルに近いと説明し、同一ハーネスによる評価値を掲載している。これらは作者の説明・評価で、独立検証された性能ではない。

## 目的・背景

- 作者は、微調整や勾配学習を使わず閉形式の重み編集を行い、384個のルーティング専門家を変更せずに拒否挙動を編集したと説明している。モデルカードでは認可された安全性研究専用とし、有害な要求に応答するため、非公開で利用するよう注意している。

## 収録ファイル

- Hugging Faceのモデル配布物。カードは基盤モデルのネイティブFP8チェックポイントに編集を統合したと説明している。配布ファイルの内容・総容量はここでは個別確認していない。

## 実行条件

- カードにはTransformers、vLLM、SGLang、Docker Model Runnerの利用例がある。カードの手順ではTransformersにtransformersとaccelerate、vLLMにvllm、SGLangにsglangを導入する。必要なGPU・メモリなどの具体的なハードウェア要件は確認した資料に記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載例：Transformersは `pip install -U transformers accelerate` の後、`pipeline("text-generation", model="MoonMath-ai/DeepSeek-V4.1-Flash-1017-uncensored")` または `AutoModelForCausalLM.from_pretrained("MoonMath-ai/DeepSeek-V4.1-Flash-1017-uncensored", device_map="auto")` を使う。vLLMは `pip install vllm` の後に `vllm serve "MoonMath-ai/DeepSeek-V4.1-Flash-1017-uncensored"` を実行。SGLangは `pip install sglang` の後に `python3 -m sglang.launch_server --model-path "MoonMath-ai/DeepSeek-V4.1-Flash-1017-uncensored" --host 0.0.0.0 --port 30000` を実行。Docker Model Runnerは `docker model run hf.co/MoonMath-ai/DeepSeek-V4.1-Flash-1017-uncensored`。記載手順の実用・再現性は未確認。

## 変更履歴

- 2026-12-15: 初回登録
