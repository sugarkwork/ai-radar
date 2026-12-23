---
name: "Supra2.5-Pro Base"
genre: "other"
url: "https://huggingface.co/SupraLabs/Supra2.5-Pro-Base"
model: "SupraLabs/Supra2.5-Pro-Base"
license: "apache-2.0"
downloads: 3271
likes: 17
created: "2026-11-16"
updated: "2026-11-26"
flags: ["unverified"]
risk_notes: "ベンチマーク値や学習・品質に関する説明は配布者の報告で、独立検証ではない。カードはモデルが小さく事実の正確性を保証できないこと、base modelのため質問応答向けではないこと、英語以外は十分に学習されていないことを説明している。日本語対応は明記されていない。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2122677608437477376"]
fetched_at: "2026-12-23T02:07:42Z"
---

# Supra2.5-Pro Base

## 出来ること

- 配布者はファインチューニング、実験、研究、アブレーション研究などを用途として挙げている。モデルカードにはTransformersでモデルとトークナイザーを読み込み、文章を生成する例がある。このモデルは指示チューニングやチャット調整をしていないbase modelで、カードは質問応答向けではないと説明している。

## 目的・背景

- 配布者は、Qwen3アーキテクチャを用いた約65Mパラメータのモデルで、100Bトークンで事前学習したと説明している。学習データ、学習設定、ベンチマーク比較もモデルカードに記載されているが、いずれも配布者の報告である。

## 収録ファイル

- Hugging FaceのモデルリポジトリにSafetensors形式のmodel.safetensorsが掲載されている。

## 実行条件

- モデルカードの利用例はPythonでPyTorchとTransformersを使い、bfloat16とdevice_map="auto"を指定している。OS、ライブラリのバージョン、最小メモリ要件はカードに明記されていない。

対応言語: モデルカードは英語を主言語としており、ドイツ語・フランス語・スペイン語などもデータに含まれたが十分には学習されていないと説明している。（出典: https://huggingface.co/SupraLabs/Supra2.5-Pro-Base）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、AutoTokenizer.from_pretrained("SupraLabs/Supra2.5-Pro-Base")とAutoModelForCausalLM.from_pretrained(...)で読み込み、tokenizer(prompt, return_tensors="pt")で入力を作成し、model.generate(...)で生成、tokenizer.decode(...)で出力を文字列化する。例ではtorch_dtype=torch.bfloat16、device_map="auto"、max_new_tokens=384、do_sample=Trueなどを指定している。

## 変更履歴

- 2026-12-23: 初回登録
