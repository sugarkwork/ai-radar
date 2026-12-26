---
name: "DeepSeek-V4.1-Flash-1214-abliterated-GGUF"
genre: "other"
url: "https://huggingface.co/orcarouter/DeepSeek-V4.1-Flash-1214-abliterated-GGUF"
model: "orcarouter/DeepSeek-V4.1-Flash-1214-abliterated-GGUF"
license: "mit"
downloads: 13140
likes: 112
created: "2026-12-14"
updated: "2026-12-15"
flags: ["malicious", "unverified"]
risk_notes: "配布者は安全性の調整を大幅に減らしたモデルで、元モデルが拒否する有害・違法な依頼にも応じる場合があると説明し、独自の安全対策を求めている。 一次資料で未確認: 本文に記載した事項。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/OrcaCyberHQ/status/2132751515282784637"]
fetched_at: "2026-12-26T10:29:22Z"
---

# DeepSeek-V4.1-Flash-1214-abliterated-GGUF

## 出来ること

- DeepSeek V4.1 Flash 1214を基にしたGGUFモデル。配布者は、llama.cppなどを使ったローカル推論向けのMix-256G、Mix-128Gビルドを案内している。

## 目的・背景

- 配布者はabliteratedモデルとして公開し、安全性の調整を減らした研究・評価用途を掲げている。元モデルと同等の挙動や品質を独立に確認したものではない。

## 収録ファイル

- Mix-256Gはダウンロード346.4 GB、モデル本体などのメモリ使用量235.8 GB。Mix-128Gはダウンロード224.6 GB、メモリ使用量114.0 GB。どちらもEngramテーブル110.6 GBは別途ダウンロードされディスク上に置かれると配布者が説明している。

## 実行条件

- 配布者の目安ではMix-256GはRAM・統合メモリ・VRAMのいずれか256 GB、Mix-128Gは128 GB。llama.cppでの起動例を掲載。Mix-128Gは配布者の評価で非量子化版とのperplexity差が44.4%で、品質上の制約があるとされる。実機での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのllama.cpp例：`llama serve -hf orcarouter/DeepSeek-V4.1-Flash-1214-abliterated-GGUF:BF16`でローカルサーバーを起動、または`llama cli -hf orcarouter/DeepSeek-V4.1-Flash-1214-abliterated-GGUF:BF16`でCLI推論。配布ページにはOS別インストール例もある。

## 変更履歴

- 2026-12-26: 初回登録
