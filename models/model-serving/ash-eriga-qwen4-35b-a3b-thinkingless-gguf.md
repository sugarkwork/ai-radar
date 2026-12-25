---
name: "Qwen4-35B-A3B-Thinkingless-GGUF"
genre: "model-serving"
url: "https://huggingface.co/Ash-Eriga/Qwen4-35B-A3B-Thinkingless-GGUF"
model: "Ash-Eriga/Qwen4-35B-A3B-Thinkingless-GGUF"
license: "apache-2.0"
downloads: 7005
likes: 8
created: "2026-12-23"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "実行時に必要なRAM・VRAMや環境別の互換性は、配布ページのファイルサイズ一覧だけでは確定できない。GPQA-Diamondの値は作者による元BF16モデルの評価報告で、GGUF各量子化版の実測値ではない。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/NFT_Chen/status/2136351968239219155"]
fetched_at: "2026-12-25T18:41:56Z"
---

# Qwen4-35B-A3B-Thinkingless-GGUF

## 出来ること

- Qwen4-35B-A3B-ThinkinglessのGGUF量子化版を、対応環境でローカル推論に利用できる。配布ページにはIQ3_XSからQ8_0までの量子化版と、BF16のマルチモーダルvision projectorが掲載されている。

## 目的・背景

- 元モデルの作者は、学習を行わず7層のshared_expert.down_projにWeight-Space Programmingによる更新を適用したと説明している。作者報告のGPQA-Diamond評価は元のBF16版についての値であり、GGUF各量子化版の性能を示すものではない。

## 収録ファイル

- 配布ページには、IQ3_XS（24.4 GiB）、IQ3_M（25.3 GiB）、Q3_K_S（25.0 GiB）、Q3_K_M（26.6 GiB）、IQ4_XS（28.6 GiB）、Q4_K_S（31.9 GiB）、Q4_K_M（33.1 GiB）、Q5_K_M（37.6 GiB）、Q6_K（47.1 GiB）、Q8_0（55.0 GiB）のGGUFが記載されている。ほかにBF16のvision projector（0.8 GiB）がある。

## 実行条件

- 配布ページはllama.cppのllama-server起動例を掲載している。Q4_K_Mの例ではGGUF本体とBF16 vision projectorを指定し、reasoning-formatにdeepseek、温度1.0、top-p 0.95、top-k 20を設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppでGGUFファイルを指定して起動する。配布ページの例：`llama-server -m Qwen4-35B-A3B-Thinkingless-Q4_K_M.gguf --mmproj mmproj-Qwen4-35B-A3B-Thinkingless-BF16.gguf --reasoning-format deepseek --temp 1.0 --top-p 0.95 --top-k 20`。

## 変更履歴

- 2026-12-25: 初回登録
