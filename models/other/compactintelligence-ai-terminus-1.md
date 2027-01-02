---
name: "Terminus 1"
genre: "other"
url: "https://huggingface.co/compactintelligence-ai/Terminus-1"
model: "compactintelligence-ai/Terminus-1"
license: "other"
downloads: 1139
likes: 5
created: "2026-12-11"
updated: "2026-12-27"
flags: ["unverified"]
risk_notes: "比較ベンチマークは推論計算量を揃えていないとモデルカードに記載。量子化版の能力と長文脈品質は別途評価が必要。商用利用条件にはCompact Open Model License v1.0が適用される。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/maduraigak/status/2137506691713478688"]
fetched_at: "2027-01-01T23:11:51Z"
---

# Terminus 1

## 出来ること

- 英語、ヒンディー語、ベンガル語、タミル語、テルグ語、マラーティー語、グジャラート語、カンナダ語のテキスト生成に対応するとモデルカードは説明する。多言語アシスタント、翻訳、推論、コード生成などを想定用途として挙げている。BF16のTransformers利用例と、GGUF・MLX・ONNX版への案内がある。

## 目的・背景

- Compact Intelligenceが公開したオープンウェイト多言語モデル。研究構成で約1.57Bの学習対象パラメータを持ち、語彙再構成、多言語継続事前学習、教師ありファインチューニング、on-policy distillationを経たと提供元は説明している。

## 収録ファイル

- 対象のHugging FaceリポジトリはBF16 Safetensorsを掲載。モデルカードからGGUF、MLX、ONNXの派生版を案内している。

## 実行条件

- モデルカードのTransformers手順ではPython 3.10以上、transformers==5.19.0、torch、accelerate、safetensorsを指定し、trust_remote_code=Trueを使う。カードは独自モデルコードを含むため、remote codeの有効化前に確認するよう案内。デスクトップのローカルチャットは8,192-token contextから始める設定例を示す。

対応言語: テキスト入出力の対応言語として英語、ヒンディー語、ベンガル語、タミル語、テルグ語、マラーティー語、グジャラート語、カンナダ語をモデルカードが列挙。（出典: https://huggingface.co/compactintelligence-ai/Terminus-1）
日本語対応: モデルカードが対応言語として列挙する8言語に日本語は含まれていないが、日本語の明示的な対応可否は確認できない。日本語対応は不明。（出典: https://huggingface.co/compactintelligence-ai/Terminus-1）

## 使い方

- 公式カードのQuick startではAutoTokenizer.from_pretrainedとAutoModelForCausalLM.from_pretrainedでモデルを読み込み、apply_chat_templateで入力を整形してgenerateを呼ぶ。thinkingはenable_thinkingとreasoning_effortで切り替える。コード例・追加ランタイム案内はモデルカードを参照。

## 変更履歴

- 2027-01-02: 初回登録
