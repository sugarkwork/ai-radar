---
name: "Ternary Bonsai 2.5 27B — GGUF"
genre: "coding-agent"
url: "https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF"
model: "prism-ml/Ternary-Bonsai-2.5-27B-GGUF"
license: "apache-2.0"
downloads: 1715200
likes: 1782
created: "2026-11-24"
updated: "2026-11-24"
flags: ["unverified"]
risk_notes: "性能・速度の数値は配布者による評価報告で、独立検証ではない。5.93 GBはPTQ1_0本体の記載値。公式デモREADMEでは、PQ2_0本体にMTP用ドラフトヘッドとビジョンプロジェクターを加えた取得量を約7.6 GB、PTQ1_0構成を約6.4 GBとしており、構成によって必要容量が異なる。長いコンテキストではモデルファイル以外にRAM/VRAMが必要。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2125560130276327436"]
fetched_at: "2026-12-28T23:01:02Z"
---

# Ternary Bonsai 2.5 27B — GGUF

## 出来ること

- Qwen3.8-27Bをベースにした27.36Bパラメータの三値重みモデル。テキスト生成、画像入力、推論、ツール呼び出しをうたう。重みは−1、0、+1で、128個ごとに共有FP16スケールを使い、Hadamard回転を組み合わせるとモデルカードに記載。作者評価ではツール呼び出し5ベンチマーク平均が77.2（FP16版77.7）、エージェント向けコーディング3ベンチマークではFP16版比約90%。これらは配布者の評価値。

## 目的・背景

- ローカル環境での長い作業やツール駆動のエージェント利用を想定したモデルとして公開。モデルカードは262,144トークンのコンテキスト長を掲げる。重み容量を小さくしても性能が保たれるという説明は配布者の主張であり、利用環境やタスクでの結果を保証するものではない。

## 収録ファイル

- GGUFのPTQ1_0、PQ2_0、Q2_0形式と、MTPドラフトヘッド付きバリアントがある。PTQ1_0は5.93 GBと記載され、PrismML版llama.cppが必要。PQ2_0もPrismML版が必要。Q2_0は上流llama.cpp b11556以降で実行可能。画像入力用のvision projectorは別ファイル。

## 実行条件

- モデルカード記載のバックエンドはllama.cpp（CUDA、Metal、CPU、SYCL）とMLX。GGUFのPTQ1_0/PQ2_0にはPrismML版llama.cppが必要で、Q2_0は上流版b11556以降。公式デモREADMEはMac（Metal）、Linux/Windows（CUDA、Vulkan、ROCm）、CPUの案内を掲載。モデルファイル容量と実行時の総RAM/VRAMは異なり、コンテキスト長やKVキャッシュ等で追加メモリが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードのQ2_0手順では、llama.cpp b11556以降を用意し、`hf download prism-ml/Ternary-Bonsai-2.5-27B-GGUF Ternary-Bonsai-2.5-27B-Q2_0.gguf --local-dir .`で取得後、`llama-cli -m Ternary-Bonsai-2.5-27B-Q2_0.gguf -ngl 99 -fa on -c 32768 --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0 -p "質問" -n 16384`の形で実行する。PTQ1_0/PQ2_0を使う場合はPrismML版ランタイムが必要。公式デモREADMEにはリポジトリを取得して`./setup.sh`、続けて`./scripts/start_llama_server.sh`を起動するmacOS/Linux手順と、PowerShell用`setup.ps1`および`start_llama_server.ps1`の手順がある。

## 変更履歴

- 2026-12-28: 初回登録
