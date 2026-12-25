---
name: "Ling-3.3-flash"
genre: "model-serving"
url: "https://huggingface.co/inclusionAI/Ling-3.3-flash"
flags: ["unverified"]
risk_notes: "ベンチマーク結果の独立再現は未確認。公式カードではSGLangの8×H200/B200構成と4×GB300構成、vLLMの手順を案内しているが、利用環境での実用性は環境依存。"
model: "inclusionAI/Ling-3.3-flash"
downloads: 0
likes: 129
created: "2026-12-24"
updated: "2026-12-25"
license: "mit"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/petercat721/status/2136464156337291671"]
fetched_at: "2026-12-25T17:30:25Z"
---

# Ling-3.3-flash

## 出来ること

- 公式モデルカードによると、テキスト・画像・動画入力に対応し、コンテキスト長は100万トークン。SGLangまたはvLLMでのローカル推論手順が掲載されている。

## 目的・背景

- inclusionAIのネイティブマルチモーダルMoEモデル。公式カードはLing-3.2-flashと同規模として複数のベンチマーク改善を報告している。これらは配布者の評価結果で、独立検証済みの結果ではない。

## 収録ファイル

- Hugging Faceのモデルリポジトリで重みとモデルカードを配布。カード記載のモデル規模は合計560B、トークンあたり25B活性化。

## 実行条件

- 公式カードのSGLang標準手順は、H200またはB200の141GB級GPU 8基を案内。4基のGB300構成も記載されている。vLLM手順はソースからの環境構築と1Mコンテキスト構成を掲載。実際の必要メモリや性能は構成に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードのQuickstartを参照。SGLangでは `lmsysorg/sglang:ling-3.3-flash` を使い、モデルパスに `inclusionAI/Ling-3.3-flash` を指定してサーバーを起動する。DSpark利用時は `inclusionAI/Ling-3.3-flash-dspark` をドラフトモデルとして指定する。vLLMの環境構築・起動例も同カードに掲載。

## 変更履歴

- 2026-12-25: 初回登録
