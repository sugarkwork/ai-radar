---
name: "Qwen4-35B-A3B GSQ-RCO GGUF"
genre: "other"
url: "https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF"
model: "ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF"
license: "apache-2.0"
downloads: 4500767
likes: 2191
created: "2026-12-05"
updated: "2026-12-08"
flags: ["unverified"]
risk_notes: "性能値は配布者によるベンチマーク報告で、ここでは独立に再現・検証していない。対応言語、日本語対応、無検閲性は確認できない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/tamanekokoro/status/2130185460446335216"]
fetched_at: "2026-12-15T07:34:11.305280+00:00"
---

# Qwen4-35B-A3B GSQ-RCO GGUF

## 出来ること

- Qwen4-35B-A3Bの非一様量子化GGUFを4種類（IQ2_S、Q2_K_XL、IQ3_XXS、IQ3_S）提供する。配布元の説明では、IQ3_XXSは平均3.25 bit/weight、IQ3_Sは3.50 bit/weight。モデルカードには画像入力用のvision projectorも案内されている。

## 目的・背景

- ISTA-DASLabが、テンソルごとに異なる量子化方式を割り当てるGSQ-RCO量子化として公開。投稿者は高品質・無検閲や言語が混じらないことを希望しているが、配布元資料からそれらの性質は確認できない。

## 収録ファイル

- 各量子化モデルはGGUFの分割ファイル構成で、共通のn-gramテーブル（BF16またはQ8_0）を別途組み合わせる。配布元の表ではモデル本体のサイズはIQ2_Sが13.39 GB、Q2_K_XLが14.46 GB、IQ3_XXSが15.54 GB、IQ3_Sが16.61 GB。BF16 n-gramテーブルは40.96 GB、Q8_0版は21.76 GB。

## 実行条件

- 配布元はQwen4対応のllama.cppを必要条件として記載し、llama.cppの必要バージョンは特定していない。IQ3_XXSで全層をGPUに載せる設定（-ngl 99）のモデル本体VRAM目安として14.03 GBを掲載。実際の必要メモリは実行環境や設定にも左右される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元の例では、huggingface_hub[cli]を導入し、`hf download ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF --include "*IQ3_XXS*.gguf" "ngram/*BF16*" --local-dir .`でIQ3_XXSとBF16 n-gramテーブルを取得する。次にn-gramテーブルを`Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-00002-of-00002.gguf`としてリンクまたはコピーし、`llama-cli -m Qwen4-35B-A3B-GSQ-RCO-IQ3_XXS-00001-of-00002.gguf -p "Explain mixed-precision quantization." -ngl 99`で起動する手順を示している。これは配布元の記載手順であり、実用・再現性は独立確認していない。

## 変更履歴

- 2026-12-15: 初回登録
