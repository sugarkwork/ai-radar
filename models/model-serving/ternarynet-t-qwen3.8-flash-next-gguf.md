---
name: "T-Qwen3.8-Flash-Next-GGUF"
genre: "model-serving"
url: "https://huggingface.co/TernaryNet/T-Qwen3.8-Flash-Next-GGUF"
model: "TernaryNet/T-Qwen3.8-Flash-Next-GGUF"
license: "other"
downloads: 15078
likes: 13
created: "2026-12-13"
updated: "2026-12-26"
flags: []
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/ren_ai_coach/status/2138060204101042642"]
fetched_at: "2026-12-31T21:41:45Z"
---

# T-Qwen3.8-Flash-Next-GGUF

## 出来ること

- Qwen3.8-Flash-NextをGGUF形式に変換したモデル。モデルカードは262,144トークンのコンテキストと画像入力への対応を説明している。精度、速度、メモリ使用量の数値は配布者による測定・評価の報告。

## 目的・背景

- モデルカードによると、コア重みは2.41 bits per weight、37.81 GBで、その96%に三値または五値の重み形式を使用。28.8 GBのn-gramテーブルは別ファイルで、システムRAMに置く構成が説明されている。

## 収録ファイル

- モデルGGUFとn-gramテーブルを収録。vision encoderとdraft modelは任意ファイルで、チェックサムはSHA256SUMSに記載されている。

## 実行条件

- モデルカード指定のTernaryNet/llama.cpp、リリース t-qwen3.8-v2-4fa92f1 が必要。通常版llama.cppおよび同forkの以前のリリースでは読み込めないと記載。配布者の測定では、48 GB GPUで単一の262Kコンテキスト会話に44.8 GBのGPUメモリを使用し、n-gramテーブルはシステムRAM側に置く。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カード記載の手順は、指定リリースのTernaryNet/llama.cppを取得し、CUDAを有効にしてllama-serverをビルド、Hugging Face CLIでモデルとn-gramテーブルを取得して起動する。例では -ngl 999、-c 262144、--jinja などを指定。画像入力にはvision encoder、投機的デコードにはdraft modelを追加指定する。

## 変更履歴

- 2026-12-31: 初回登録
