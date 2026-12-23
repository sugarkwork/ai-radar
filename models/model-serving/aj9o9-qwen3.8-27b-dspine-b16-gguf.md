---
name: "Qwen3.8-27B-DSpine-b16-GGUF"
genre: "model-serving"
url: "https://huggingface.co/aj9o9/Qwen3.8-27B-DSpine-b16-GGUF"
model: "aj9o9/Qwen3.8-27B-DSpine-b16-GGUF"
license: "apache-2.0"
downloads: 19581
likes: 64
created: "2026-11-08"
updated: "2026-11-19"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 本文に記載した事項。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2122979006521672048"]
fetched_at: "2026-12-23T22:30:40Z"
---

# Qwen3.8-27B-DSpine-b16-GGUF

## 出来ること

- Qwen3.8-27B向けのDSpineドラフトモデルをllama.cppで利用するためのGGUF変換版。配布者によれば、対象モデルの5層の隠れ状態を利用して16トークンの候補を並列生成する。対象モデルのGGUFは別途必要。

## 目的・背景

- 投機的デコードの候補生成を改善する目的のモデル。配布者はRTX 3090 24GB、対象モデルQ4_K_M、CUDA、単一スロットの短いコンテキストで、温度0の混合タスク平均90.1 tok/s、投機的デコードなしで28.2 tok/sと報告。速度はGPUやタスクによって変わり、追加メモリも必要。実用性・再現性は独立には未確認。

## 収録ファイル

- Qwen3.8-27B-DSpine-b16-Q4_K_M.gguf（1.26 GB、配布者推奨）、Qwen3.8-27B-DSpine-b16-Q8_0.gguf（2.20 GB）、Qwen3.8-27B-DSpine-b16-BF16.gguf（4.06 GB、再量子化用）。いずれもドラフトモデルのみ。

## 実行条件

- モデルカードはAjay9o9/llama.cppのdspineブランチを指定。配布者は通常の上流版では非対応と説明している。CUDAビルド例はGit、CMake、CUDA対応ビルド環境を使用。別途Qwen3.8-27Bの対象GGUFが必要。24GB GPUのコンテキスト上限は設定やドラフト長に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布者のREADMEに従い、dspineブランチをビルドし、対象GGUFとドラフトGGUFの両方を指定する。
```bash
git clone -b dspine https://github.com/Ajay9o9/llama.cpp.git
cd llama.cpp
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release -j
./build/bin/llama-server \
  -m Qwen3.8-27B-Q4_K_M.gguf \
  -md Qwen3.8-27B-DSpine-b16-Q4_K_M.gguf \
  --spec-type draft-dflash --spec-draft-n-max 15 \
  -ngl 999 --spec-draft-ngl 999 \
  -fa on -c 32768 -np 1 \
  --cache-type-k q8_0 --cache-type-v q8_0 \
  --spec-draft-type-k q8_0 --spec-draft-type-v q8_0
```
モデルファイルのパスは配置先に合わせる。配布者はGPUに応じてドラフト長とコンテキスト長を調整するよう案内している。

## 変更履歴

- 2026-12-23: 初回登録
