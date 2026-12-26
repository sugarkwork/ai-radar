---
name: "Qwen4-35B-A3B LookAtMyQuant 14.7GB"
genre: "other"
url: "https://huggingface.co/shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-14.7GB"
model: "shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-14.7GB"
license: "不明（配布ページで確認できず）"
downloads: 132886
likes: 339
created: "2026-12-05"
updated: "2026-12-15"
flags: ["unverified"]
risk_notes: "ライセンスは配布ページ上で確認できず不明。ベンチマークと速度は配布者が記載した結果で、独立した再測定ではない。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/AIExplorerTim/status/2132371272940364243"]
fetched_at: "2026-12-26T18:48:05+00:00"
---

# Qwen4-35B-A3B LookAtMyQuant 14.7GB

## 出来ること

- Qwen4-35B-A3Bを使ったローカルのテキスト生成・チャット。配布ページはApple SiliconのMLXとNVIDIA CUDAでの推論例を掲載し、MLX LM経由のOpenAI互換サーバー起動例も示している。

## 目的・背景

- 配布者によると、元のQwen4-35B-A3BをLookAtMyQuantで後学習量子化し、再学習・ファインチューニングなしでメモリ使用量を14.7 GBとしたモデル。精度とメモリ容量のバランスを狙った配布物として説明されている。

## 収録ファイル

- 配布ページの説明では、量子化済みレイヤー重み、出力ヘッドと入力埋め込み、ストリーミング用n-gramテーブル、量子化テーブル、manifest/config/tokenizer/chat templateなどを収録。具体的なファイル名として layer_00_packed.safetensors〜layer_39_packed.safetensors、head_packed.safetensors、embed_packed.safetensors、ple_ngram.bin、steering.safetensors、manifest.json等が列挙されている。

## 実行条件

- 配布ページ記載の実行経路はApple Silicon MLXまたはNVIDIA CUDA。LookAtMyQuantランタイムを導入して実行する例がある。配布者は14.7 GBのメモリ、21.69 GBのディスク容量と記載し、24 GB Macおよび16〜24 GB NVIDIA GPU向けと推奨している。実際の必要量は環境や実行設定で変わり得る。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例では `pip install git+https://github.com/ShinMegamiBoson/lookatmyquant.git` の後、Apple Siliconでは `lamq generate shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-14.7GB -p "質問" --stats`、NVIDIA CUDAでは `lamq generate shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-14.7GB --device cuda -p "質問" --stats` を実行する。MLX LMの例として `uv tool install mlx-lm` と `mlx_lm.chat --model "shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-14.7GB"` も掲載されている。

## 変更履歴

- 2026-12-26: 初回登録
