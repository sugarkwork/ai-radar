---
name: "NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF"
genre: "other"
url: "https://huggingface.co/niruai/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF"
license: "other"
flags: ["unverified"]
risk_notes: "量子化品質の百分率は配布者のKLD由来の指標で、推論精度ではない。標準GGUF対応だけでは実行できず、Dory2対応ビルドが必要。メモリ要件は配布者の概算。"
model: "niruai/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF"
downloads: 12
likes: 10
created: "2026-12-23"
updated: "2026-12-24"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2136284803771126111"]
fetched_at: "2026-12-25T02:34:24Z"
---

# NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF

## 出来ること

- NVIDIAの4B言語モデルDory2.0を量子化したテキスト生成用GGUF。配布者によると、共有ブロックの反復回数を設定し、推論時の計算量を調整できる。

## 目的・背景

- BF16 GGUFを基に、メモリ容量に応じて量子化形式を選べるようにした配布。配布者はBF16との次トークン確率の近さをKLDで評価し、Q6_Kを推奨している。評価条件は50チャンク、コンテキスト512、ループ2回。

## 収録ファイル

- Q2_KからQ8_0までの9種類の量子化GGUFを掲載。例はQ4_K_Mが2.69 GB、Q6_Kが3.39 GB。独自量子化用のDory2.0-4B-imatrix.ggufと、CUDA 7.5向けのllama.cppバイナリアーカイブも収録。

## 実行条件

- 配布者はDory2対応のllama.cppビルドを指定。ソース版はshan18/llama.cppのc7a2009584dce855eb7dece379010e89f1ceb521を案内している。CPU実行に対応するとし、GPUオフロードには対応ビルドが必要。メモリ目安はファイルサイズにコンテキスト用の1～2 GBを加えた量。

対応言語: モデルカードは英語専用と明記。（出典: https://huggingface.co/niruai/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Dory2対応ビルドでllama-cliに量子化GGUFを指定する。カードには--override-kvでdory2.num_loops=int:2を指定する例がある。低メモリCPU環境では、配布者はピークメモリ削減策として--no-repackを案内している。

## 変更履歴

- 2026-12-25: 初回登録
