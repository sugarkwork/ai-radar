---
name: "Qwen4-35B-A3B Multilingual Fix LoRA (Global v3.2)"
genre: "other"
url: "https://huggingface.co/LPFchan/Qwen4-35B-A3B-Multilingual-Fix-LoRA"
model: "LPFchan/Qwen4-35B-A3B-Multilingual-Fix-LoRA"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿本文はこのLoRAを別のLoRAとマージした新モデルを紹介しているが、確認した配布ページはLPFchanの単体LoRA。マージ後モデルの仕様や投稿にある変更内容は、このページでは確認できない。性能値や改善効果は配布者の説明で、独立検証は未確認。"
downloads: 111989
likes: 732
created: "2026-12-04"
updated: "2026-12-19"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/support_huihui/status/2131781420217778478"]
fetched_at: "2026-12-27T08:40:55.945418+00:00"
---

# Qwen4-35B-A3B Multilingual Fix LoRA (Global v3.2)

## 出来ること

- 配布者は、Qwen4-35B-A3Bで生じる多言語出力中の簡体字混入、文字体系の混在、意図しない英単語の混入を抑えるLoRAとして説明している。GGUF版はllama.cpp、PEFT版はTransformers/PEFT向けの使用例がある。

## 目的・背景

- 配布者の説明によると、LoRAは最終出力層の重みに適用し、言語ごとの検出ベクトルとトークン抑制を使う。学習は不要としている。改善効果や能力維持に関する評価値は配布者の報告であり、独立検証は未確認。

## 収録ファイル

- モデルカードにはGGUF形式の `qwen4-35b-a3b-multilingual-fix.gguf` と、`peft/` 以下のPEFTアダプターが記載されている。ページ上の現行版表記はGlobal v3.2、rank 37。

## 実行条件

- 配布者はllama.cppでGGUF版を `--lora` に指定する例、およびTransformers/PEFTでベースモデル `Qwen/Qwen4-35B-A3B` にアダプターを読み込む例を掲載している。vLLM利用時はPEFTアダプターを先に `lm_head` へマージする必要がある旨の記述がある。

対応言語: モデルカードは60以上の言語への漏出抑制を説明し、リポジトリのタグには63 languagesとある。個別言語の完全な対応範囲や品質保証を意味するかは明記されていない。（出典: https://huggingface.co/LPFchan/Qwen4-35B-A3B-Multilingual-Fix-LoRA）
日本語対応: 日本語はリポジトリのタグに含まれる。モデルカードの記述は多言語の漏出抑制を説明するもので、日本語の個別評価結果や保証範囲は確認できない。（出典: https://huggingface.co/LPFchan/Qwen4-35B-A3B-Multilingual-Fix-LoRA）

## 使い方

- llama.cppではモデル起動時に `--lora qwen4-35b-a3b-multilingual-fix.gguf` を指定する。強度調整には `--lora-scaled` の例も掲載されている。Transformers/PEFTでは `PeftModel.from_pretrained` に配布リポジトリと `subfolder="peft"` を指定する。

## 変更履歴

- 2026-12-27: 初回登録
