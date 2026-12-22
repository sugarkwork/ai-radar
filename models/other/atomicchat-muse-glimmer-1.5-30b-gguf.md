---
name: "Muse-Glimmer-1.5-30B-GGUF"
genre: "other"
url: "https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-GGUF"
model: "AtomicChat/Muse-Glimmer-1.5-30B-GGUF"
license: "apache-2.0"
downloads: 90062
likes: 22
created: "2026-12-18"
updated: "2026-12-21"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/aiaicreate/status/2134475568553054247"]
fetched_at: "2026-12-21T11:01:16Z"
---

# Muse-Glimmer-1.5-30B-GGUF

## 出来ること

- AtomicChatが配布するMuse Glimmer 1.5 30BのGGUF量子化版。テキスト生成と画像を入力した文章生成の実行例がある。配布者は各量子化版の速度とBF16版との一致度を報告している。

## 目的・背景

- ローカル推論向けに、容量と量子化精度の異なるファイルを選べる。配布者の測定はA100 80GBと特定のllama.cpp版による短いテキスト試験であり、他の機器や長文で同じ速度を保証しない。

## 収録ファイル

- モデルカードにはIQ2_XXSからQ8_0までの13種類の量子化版が掲載されている。例としてIQ4_XSは15.22 GB、Q4_K_Mは16.94 GB。画像入力用には別のvision projectorが案内されている。

## 実行条件

- モデルカードはllama.cpp、Docker Model Runner、vLLM、Ollamaなどの実行例を掲載。実行時メモリはファイルサイズに加え、コンテキスト長、キャッシュ、計算用バッファに依存する。配布者は画像入力でBF16 projectorをCUDA向けに、F16をCPU向けに案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 対応するllama.cppを用意し、`llama serve -hf AtomicChat/Muse-Glimmer-1.5-30B-GGUF:Q4_K_M` でローカルサーバーを起動する。端末で直接推論する例は `llama cli -hf AtomicChat/Muse-Glimmer-1.5-30B-GGUF:Q4_K_M`。画像入力には対応するprojectorの設定が必要。

## 変更履歴

- 2026-12-22: 初回登録
