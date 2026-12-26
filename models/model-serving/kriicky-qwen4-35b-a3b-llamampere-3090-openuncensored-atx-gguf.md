---
name: "Qwen4-35B-A3B LlamAmpere 3090 OpenUncensored ATX GGUF"
genre: "model-serving"
url: "https://huggingface.co/Kriicky/Qwen4-35B-A3B-LlamAmpere-3090-OpenUncensored-ATX-GGUF"
model: "Kriicky/Qwen4-35B-A3B-LlamAmpere-3090-OpenUncensored-ATX-GGUF"
license: "apache-2.0"
downloads: 10143
likes: 3
created: "2026-12-11"
updated: "2026-12-14"
flags: ["unverified"]
risk_notes: "拒答率・ベンチマーク・速度・メモリ値はモデル作者による報告で、独立検証ではない。作者は一部の評価が単一実行であり、2〜3ポイント程度の差はノイズとして扱うよう記載している。また、この版は実験的としている。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/HeLi8866/status/2132504280716480781"]
fetched_at: "2026-12-26T14:57:27+00:00"
---

# Qwen4-35B-A3B LlamAmpere 3090 OpenUncensored ATX GGUF

## 出来ること

- Qwen4-35B-A3BをベースにOpenUncensoredの編集を重みに適用し、量子化したGGUFモデル。モデルカードにはコード生成などの速度・評価結果が掲載されている。数値は配布者による測定報告で、独立実測ではない。

## 目的・背景

- 作者の説明では、OpenUncensoredの編集をBF16重みに適用してから量子化し、編集対象の78テンソルだけを再エンコードした。残り833テンソルは元のATXファイルとバイト単位で同一とし、実行時LoRAは不要としている。作者はこの版を実験的と説明し、追加調整や検証の余地があるとしている。

## 収録ファイル

- モデルカード記載のGGUF本体は20.47 GB。実行には別配布のqwen4_ple_q8_0.gguf（21.76 GB）が必要とされる。小さいPLEファイルも選択肢として挙げられているが、このモデルでは未テスト。

## 実行条件

- 作者はllamAmpere v0.8.2.x系でテストしたと記載し、標準のllama.cppでは読み込めないとしている。PLEファイルも別途指定する必要がある。RTX 3090での作者報告では、測定スイート中のホストRAMピークは29,352 MB。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、llamAmpereのllama-serverにGGUF本体を-m、PLEファイルを--pleで指定し、-fa on、-ctk sjkvarn4、-ctv sjkvarn4、--jinja、-np 1、-c 32768を付けて起動する。作者は以前のリリースでRTX 3090上の262144コンテキスト実行を報告している。今回のベンチマーク条件は-c 32768と--cache-reuse 256。

## 変更履歴

- 2026-12-26: 初回登録
