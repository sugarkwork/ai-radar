---
name: "GLM-5.4"
genre: "coding-agent"
url: "https://huggingface.co/zai-org/GLM-5.4"
model: "zai-org/GLM-5.4"
license: "other"
downloads: 328
likes: 202
created: "2026-12-01"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "モデルページは754Bパラメータと記載しているが、具体的なGPUメモリなどの実行要件は確認できない。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AsumaCodes/status/2135753924867199335"]
fetched_at: "2026-12-23T15:40:43+00:00"
---

# GLM-5.4

## 出来ること

- Z.aiはGLM-5.4をLoop Transformerアーキテクチャに基づくモデルと説明し、コードを基盤として幅広いタスクを解く「Generalized Coding」を掲げている。これは提供元の説明であり、独立した性能検証を示すものではない。

## 目的・背景

- Z.aiのモデルカードによると、GLM-5.4は同社初のLoop Transformer採用フラッグシップモデル。

## 収録ファイル

- Hugging FaceのモデルページでSafetensors形式を確認。モデルカードには754Bパラメータ、BF16・F8_E4M3・F32と記載されている。

## 実行条件

- モデルカードにTransformers、vLLM、SGLangでの利用例がある。モデルページは754Bパラメータと記載しているが、具体的なGPUメモリなどの必要条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルページ掲載の例では、Transformersで`pipeline("text-generation", model="zai-org/GLM-5.4")`を使う。vLLMでは`pip install vllm`後に`vllm serve "zai-org/GLM-5.4"`でサーバーを起動し、OpenAI互換のChat Completions APIを呼び出す例がある。SGLangの起動例も掲載されている。これらはモデルページ上の手順で、実機での動作は確認していない。

## 変更履歴

- 2026-12-23: 初回登録
