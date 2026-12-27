---
name: "Kimi K2.7 Code"
genre: "coding-agent"
url: "https://huggingface.co/moonshotai/Kimi-K2.7-Code"
model: "moonshotai/Kimi-K2.7-Code"
license: "other"
downloads: 60178
likes: 1418
created: "2026-06-11"
updated: "2026-06-15"
flags: []
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/Phantom_202601/status/2132085758005809258"]
fetched_at: "2026-12-27T01:12:52Z"
---

# Kimi K2.7 Code

## 出来ること

- Moonshot AIは本モデルをコーディング向けのエージェントモデルと説明している。モデルカードには画像入力を含む利用例があり、公式APIの動画入力例も掲載されている。動画入力は、公式カードによれば第三者提供のvLLM/SGLang環境では未対応で、公式APIのみの実験的機能。

## 目的・背景

- 公式カードは、長い工程を含む実際のソフトウェア開発タスクの完遂と、Kimi K2.6比での思考トークン削減を目的・改善点として掲げる。ベンチマーク値は提供者掲載の評価結果であり、独立検証済みの性能を意味しない。

## 収録ファイル

- Hugging Face上のモデル重みとモデルカードを配布。カードには総パラメータ数1T、活性化パラメータ数32B、コンテキスト長256Kと記載されている。

## 実行条件

- 公式カードはvLLM、SGLang、KTransformersを推奨推論エンジンとして挙げ、Transformers利用時の要件を>=4.57.1,<5.0.0としている。カードにはvLLM/SGLangの起動例がある。重み規模に対する必要GPUメモリや具体的なハードウェア要件は、確認した記載からは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードの例では、Transformersのimage-text-to-textパイプラインまたはAutoProcessor/AutoModelで読み込み、vLLMやSGLangでサーバーを起動してOpenAI互換APIから呼び出す。公式API利用例も掲載。カードによればpreserve_thinkingは常時有効で無効化できず、第三者APIでは推奨temperature 1.0、top_p 0.95。

## 変更履歴

- 2026-12-27: 初回登録
