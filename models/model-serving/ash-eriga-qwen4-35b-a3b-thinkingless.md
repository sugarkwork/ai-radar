---
name: "Qwen4-35B-A3B-Thinkingless"
genre: "model-serving"
url: "https://huggingface.co/Ash-Eriga/Qwen4-35B-A3B-Thinkingless"
model: "Ash-Eriga/Qwen4-35B-A3B-Thinkingless"
license: "apache-2.0"
downloads: 971
likes: 20
created: "2026-12-22"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "GPQA-Diamondの評価値や推論トークン削減率はモデル作者の報告で、独立した再現確認はしていない。必要なGPU・メモリなどの具体的な実行条件はモデルカードに記載がなく不明。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/NFT_Chen/status/2136351968239219155"]
fetched_at: "2026-12-25T18:40:04Z"
---

# Qwen4-35B-A3B-Thinkingless

## 出来ること

- Qwen4-35B-A3Bを基に、推論時の出力トークン削減を狙った重み編集済みモデル。作者はGPQA-Diamondで、BF16・reasoning_effort=highの条件において平均総トークン数を6,921から4,423に削減し、正答率は87.37%から84.85%だったと報告している。これはモデルカード上の作者報告であり、独立実測ではない。

## 目的・背景

- 作者は、追加学習をせずに推論トークンを抑える目的でWeight-Space Programmingを適用したと説明している。性能・効率の数値は作者が示したGPQA-Diamond評価に基づく。

## 収録ファイル

- Hugging FaceリポジトリにBF16モデルを掲載。モデルカードは別リポジトリの量子化GGUFチェックポイント（IQ3_XSからQ8_0、mmproj-BF16）と、PEFT/GGUF形式の任意アダプターも案内している。

## 実行条件

- モデルカードにvLLM、Transformers、SGLangでの利用例がある。BF16での実行例とllama.cpp用GGUFの例を掲載。必要なGPU、メモリ、各ソフトウェアの対応バージョンはモデルカードから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- BF16の例: `vllm serve Ash-Eriga/Qwen4-35B-A3B-Thinkingless --dtype bfloat16`。モデルカードの推奨設定は`reasoning_effort="high"`、`temperature=1.0`、`top_p=0.95`、`top_k=20`。GGUFの場合はモデルカード記載の量子化配布先からファイルを取得し、例として`llama-server -m Qwen4-35B-A3B-Thinkingless-Q4_K_M.gguf --reasoning-format deepseek`を実行する。

## 変更履歴

- 2026-12-25: 初回登録
