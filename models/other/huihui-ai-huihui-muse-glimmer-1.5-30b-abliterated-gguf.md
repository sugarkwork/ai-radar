---
name: "Huihui-Muse-Glimmer-1.5-30B-abliterated-GGUF"
genre: "other"
url: "https://huggingface.co/huihui-ai/Huihui-Muse-Glimmer-1.5-30B-abliterated-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "配布者は安全性フィルタリングの低減を警告し、研究・テストなどの管理された環境での利用を推奨している。パッチの対応範囲は配布者の記述に基づく。README の節見出しは UD-IQ1_M だが、実行例は UD-Q4_K_XL を指定している。"
model: "huihui-ai/Huihui-Muse-Glimmer-1.5-30B-abliterated-GGUF"
downloads: 0
likes: 13
created: "2026-12-24"
updated: "2026-12-25"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/support_huihui/status/2136357867615818048"]
fetched_at: "2026-12-25T08:30:15Z"
---

# Huihui-Muse-Glimmer-1.5-30B-abliterated-GGUF

## 出来ること

- 配布者によると、llama.cpp 上で abliteration を施した GGUF を利用できる。付属パッチは Unsloth 版の UD-IQ2_M から BF16、標準 llama-quantize 版、および ISTA-DASLab・ggml-org 版の量子化モデルにも対応すると説明されている。

## 目的・背景

- 量子化済み GGUF に変更を適用し、派生モデルの重みを個別に保存する容量を抑える方式。配布者は入力モデルの重みに応じてパッチ側が適切な重みを選び、層範囲を指定できると説明している。

## 収録ファイル

- モデルカードには GGUF の量子化版と BF16 が掲載されている。patch-unsloth/ には適用用 Python スクリプト、README-patch-unsloth.md、patch-unsloth-all/ のパッチが案内されている。README の表ではパッチを 53.18 GB とし、対象重みを attn_output と ffn_down としている。パッチ単体は推論用モデルとしてロードできない。

## 実行条件

- README は Windows での Python 実行例を掲載。入力 GGUF、パッチ一式、出力先の空き容量が必要。推論にはモデルカードが案内する最新の llama.cpp を使用できる。具体的な最小 RAM・VRAM と Python 依存パッケージの版は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- README に従い、hf download で対象の Unsloth GGUF を取得し、別途 --include "patch-unsloth/*" でパッチを取得する。例では models ディレクトリから python patch-unsloth/patch-unsloth-Muse-Glimmer-1.5-30B-dec.py --input-path UD-Q4_K_XL --patch-path patch-unsloth/patch-unsloth-all --output-path UD-Q4_K_XL-abliterated --start-layer 20 --end-layer 40 を実行する。層指定は 0〜52 の範囲と README に記載されている。

## 変更履歴

- 2026-12-25: 初回登録
