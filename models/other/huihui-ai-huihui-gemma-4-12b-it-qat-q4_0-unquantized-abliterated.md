---
name: "Huihui-gemma-4-12B-it-qat-q4_0-unquantized-abliterated"
genre: "other"
url: "https://huggingface.co/huihui-ai/Huihui-gemma-4-12B-it-qat-q4_0-unquantized-abliterated"
model: "huihui-ai/Huihui-gemma-4-12B-it-qat-q4_0-unquantized-abliterated"
license: "apache-2.0"
flags: ["low-quality", "unverified"]
risk_notes: "作者自身がREADMEで「crude, proof-of-concept implementation」と説明している。 モデルカードによると、安全性の最適化は十分に行われておらず、標準的な安全保証はない。生成内容の安全性や実用性は独立検証していない。"
downloads: 621
likes: 25
created: "2026-06-08"
updated: "2026-06-09"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132401188536455260"]
fetched_at: "2026-12-26T19:13:29Z"
---

# Huihui-gemma-4-12B-it-qat-q4_0-unquantized-abliterated

## 出来ること

- Gemma 4 12B instruct系モデルをベースに、拒否応答を減らすabliterationを施したモデル。作者はthinking modeとnon-thinking modeの両方に処理を適用し、対象レイヤーは23〜36と説明しています。

## 目的・背景

- 作者は、TransformerLensを使わずにLLMの拒否応答を除去する概念実証として公開しています。効果や生成品質は独立に確認していません。

## 収録ファイル

- Hugging Faceのモデルリポジトリにsafetensors形式の重み、設定ファイル、tokenizer、processor設定、chat template、READMEがあります。

## 実行条件

- モデルカードにはTransformersとAccelerateを使う例があります。12Bパラメータのモデルで、必要メモリや対応ハードウェアの具体的な要件は確認できませんでした。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、`pip install -U transformers accelerate`の後、`AutoProcessor.from_pretrained(...)`と`AutoModelForMultimodalLM.from_pretrained(..., device_map="auto")`で読み込みます。Ollama利用時は最新バージョンを使うよう作者が案内しています。

## 変更履歴

- 2026-12-26: 初回登録
