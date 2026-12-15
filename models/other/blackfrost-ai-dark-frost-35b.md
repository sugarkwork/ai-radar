---
name: "Dark-Frost-35B"
genre: "other"
url: "https://huggingface.co/Blackfrost-AI/Dark-Frost-35B"
model: "Blackfrost-AI/Dark-Frost-35B"
license: "apache-2.0"
downloads: 518
likes: 19
created: "2026-12-06"
updated: "2026-12-07"
flags: ["unverified"]
risk_notes: "実機での動作、性能、再現性は独立に確認していない。配布者は本モデルを実験的リリースと説明している。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Blackfrost_AI/status/2129991675598831897"]
fetched_at: "2026-12-15T07:42:27.973794+00:00"
---

# Dark-Frost-35B

## 出来ること

- Qwen4-35B-A3Bを基にしたBF16の実験的モデル。ページでは画像・テキスト入力に対応するモデルとして掲載され、Transformers、vLLM、SGLang、Docker Model Runnerでの利用例が示されている。配布者はMTP（Multi-Token Prediction）重みを更新したと説明している。

## 目的・背景

- 配布者によると、Qwen4-35B-A3Bを基にLayer-1 PLE bridgeを調整した実験的モデルで、2026-12-07にQwenのMTP重みを更新した。作者は捜査・OSINT、許可されたセキュリティ研究、研究開発を用途として挙げている。これらの説明や性能評価は配布者の主張であり、独立確認ではない。

## 収録ファイル

- モデルページによると、BF16の重み、config、tokenizer/processorを含む。モデルファイルは113.7 GB、33シャードと記載。Apache-2.0。

## 実行条件

- モデルページ記載のvLLM例は `vllm/vllm-openai:qwen4` コンテナ、GPU、共有メモリ16 GB以上を使う。配布者のBF16参照構成では4 GPUのテンソル並列を指定し、モデル重みのほかPLEテーブルを含むメモリ要件があると記載。ハードウェアや実行環境による動作は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルページのTransformers例: `pip install -U transformers accelerate` の後、`pipeline("image-text-to-text", model="Blackfrost-AI/Dark-Frost-35B")` を利用するか、`AutoProcessor.from_pretrained("Blackfrost-AI/Dark-Frost-35B")` と `AutoModelForMultimodalLM.from_pretrained("Blackfrost-AI/Dark-Frost-35B", device_map="auto")` でロードする。ページにはvLLMとSGLangでのサーバー起動例も掲載されている。

## 変更履歴

- 2026-12-15: 初回登録
