---
name: "Swift Qwen4-35B-A3B"
genre: "coding-agent"
url: "https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B"
model: "ukisai/Swift-Qwen4-35B-A3B"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "性能および思考トークン削減の数値は作者が公開した評価です。評価条件とログの公開は確認しましたが、独立した再現結果は確認できていません。"
downloads: 3300
likes: 499
created: "2026-12-07"
updated: "2026-12-11"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/OLDPANN/status/2131965128505720946"]
fetched_at: "2026-12-15T06:54:28.677249+00:00"
---

# Swift Qwen4-35B-A3B

## 出来ること

- Qwen4-35B-A3Bを基にした推論効率化モデル。作者のモデルカードでは、Terminal-Bench 2.1、DeepSWE v1.1、LiveCodeBench、AIME 2026などの評価結果と、評価時の思考トークン数を掲載しています。これらは作者による評価値で、独立実測を示すものではありません。

## 目的・背景

- 作者は、過剰な思考に関連する高エントロピーのトークンを特定して抑制し、Qwen4のハイブリッドAttention/MoE構造に合わせたモジュール分離型のオンライン蒸留を行ったと説明しています。ルーティングされるMoE/MLPブロックではトークン削減を促し、Attention層ではベースモデルのKL制約を用いる方針です。

## 収録ファイル

- Safetensors形式のモデルがHugging Faceの指定リポジトリで配布されています。作者はApache-2.0ライセンスと記載しています。評価ログは別の作者管理リポジトリに公開されており、この登録対象の配布物とは区別します。

## 実行条件

- モデルカードにはTransformers、vLLM、SGLang、Docker Model Runnerを使う手順があります。vLLMの評価条件としてBF16、vLLMのqwen4イメージ、コンテキスト長262,144、reasoning_effort=xhighが記載されています。必要なハードウェア条件や最小メモリ量は確認できませんでした。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformersでは `pip install -U transformers accelerate` の後、`pipeline("image-text-to-text", model="ukisai/Swift-Qwen4-35B-A3B")` で読み込む例があります。vLLMでは `pip install vllm`、続けて `vllm serve "ukisai/Swift-Qwen4-35B-A3B"` でサーバーを起動し、モデルカード記載のOpenAI互換APIへリクエストします。これらはモデルカードに記載された手順であり、ここでは実機動作を確認していません。

## 変更履歴

- 2026-12-15: 初回登録
