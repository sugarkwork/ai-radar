---
name: "Ternary Bonsai 2 27B GGUF"
genre: "model-serving"
url: "https://huggingface.co/prism-ml/Ternary-Bonsai-2-27B-gguf"
model: "prism-ml/Ternary-Bonsai-2-27B-gguf"
license: "apache-2.0"
downloads: 1096974
likes: 3009
created: "2026-09-16"
updated: "2026-11-04"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2134123286292480225"]
fetched_at: "2026-12-22T14:33:05Z"
---

# Ternary Bonsai 2 27B GGUF

## 出来ること

- ローカルで文章生成、推論、コード生成に利用できる。画像入力には別途mmprojが必要。作者は14ベンチマークのthinkingモード平均84.78、FP16比98.2%と報告している。独立実測は未確認。

## 目的・背景

- Qwen3.8-27Bを基に、主な言語モデル重みを−1、0、+1の三値で表現する。128重みごとにFP16スケールを共有し、Hadamard変換を利用する。一部のテンソルは高精度で保持される。

## 収録ファイル

- 作者記載の言語モデルサイズはPTQ1_0が5.95 GB、PQ2_0が7.21 GB、Q2_0が7.63 GB。画像用mmprojはQ8_0が0.63 GB、BF16参照版が0.93 GB。実行時メモリはコンテキスト長などにも依存する。

## 実行条件

- PTQ1_0とPQ2_0にはPrismMLのllama.cpp forkが必要。Q2_0は本家llama.cpp b11556以降に対応すると公式カードに記載。CUDA、Metal、CPU向け。Apple Silicon向けMLX版は別配布。古い本家ビルドはQ2_0を警告なく読み込み、正常でない出力を生成すると作者が警告している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Q2_0を使う場合、まず `llama-cli --version` でバージョンを確認する。`hf download prism-ml/Ternary-Bonsai-2-27B-gguf Ternary-Bonsai-2-27B-Q2_0.gguf --local-dir .` で取得し、`llama-cli -m Ternary-Bonsai-2-27B-Q2_0.gguf -ngl 99 -fa on -c 32768 --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.05 -p "Explain quantum computing in simple terms." -n 16384` で実行する例が掲載されている。CPUのみの場合は `-ngl 0`。実用性・再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録
