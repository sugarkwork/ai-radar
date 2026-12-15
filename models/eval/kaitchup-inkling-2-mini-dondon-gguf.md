---
name: "Inkling 2 Mini dondon GGUF"
genre: "eval"
url: "https://huggingface.co/kaitchup/Inkling-2-Mini-dondon-GGUF"
model: "kaitchup/Inkling-2-Mini-dondon-GGUF"
license: "apache-2.0"
downloads: 11512
likes: 15
created: "2026-11-23"
updated: "2026-12-03"
flags: ["unverified"]
risk_notes: "評価値は配布者本人による測定で、独立した再現は未確認。モデルカードはGPQAの多くの差が実行間のばらつきの範囲内と記載しており、同カードの比較結果でもdondon Q2_K_XSのGPQA値はBF16を上回ることが示されていない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/bnjmn_marie/status/2126371842541965727"]
fetched_at: "2026-12-15T08:30:34Z"
---

# Inkling 2 Mini dondon GGUF

## 出来ること

- Inkling 2 Miniを低ビット量子化したGGUFチェックポイントを提供する。作者はkaiLLMでの評価として、held-outデータのEAR@10、KL@10、GPQA Diamondの値を掲載している。これらは作者による報告値で、独立実測ではない。

## 目的・背景

- 作者の説明では、既存のGGUFファイルを再量子化し、量子化スケールを再学習したモデル。UnslothのUD GGUFなどを出発点にしたと述べている。

## 収録ファイル

- モデルカードにはdondon Q2_K_XS（約8.00 GB）、Q3_K_S（約10.00 GB）、Q3_K_M（約11.66 GB）などを掲載。画像入力用のmmproj-BF16.ggufも別ファイルとして案内されている。

## 実行条件

- モデルカードのllama.cpp手順ではb12611以降を指定。部分GPUオフロードまたはCPU上のexpertsではNaNが返るため、モデル全体をGPUに載せる必要があると作者は記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppでの例: `hf download kaitchup/Inkling-2-Mini-dondon-GGUF Inkling-2-Mini-dondon-Q2_K_XS.gguf --local-dir .` の後、`llama-server --model Inkling-2-Mini-dondon-Q2_K_XS.gguf --n-gpu-layers 99 --ctx-size 8192 --port 8080` を実行。画像入力ではmmproj-BF16.ggufも取得し、`--mmproj mmproj-BF16.gguf` を追加する。これはモデルカードに記載された手順で、ここでは実行確認していない。

## 変更履歴

- 2026-12-15: 初回登録
