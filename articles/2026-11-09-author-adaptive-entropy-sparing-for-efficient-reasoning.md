---
name: "Adaptive Entropy-Sparing for Efficient Reasoning"
genre: "article"
url: "https://arxiv.org/abs/2611.11901"
published: "2026-11-09"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2134119780353184038"]
fetched_at: "2026-12-22T15:04:11.541714+00:00"
---

# Adaptive Entropy-Sparing for Efficient Reasoning

## テーマ

- AES は GRPO による追加学習で、同じ問題への回答群から最短の正解を基準に選び、それを超えた正解回答の末尾にある高エントロピーのトークンに選択的なペナルティを適用する手法。論文第3節にトークンの特定と学習時の重み付けを記載している。

## 著者の主張

- 著者は8つの推論ベンチマークで、ベースモデルに比べ推論長を最大52.9%短縮し、平均正解率を最大3.8%向上させたと報告している。短い正解や誤答、基準より前の高エントロピートークンはペナルティの対象から外す。

## 裏取り・注意点

- 論文本文と著者が案内する README で手法の説明を照合した。README には vLLM 等の依存関係、AES-1.5B の推論例、AES-7B の評価コマンドがある。成果の数値は著者の実験報告。unverified。実用環境での効果と再現性は未確認。コードの実行や独立実測は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [論文・公開日](https://arxiv.org/abs/2611.11901) / [論文全文](https://arxiv.org/html/2611.11901v1) / [著者のリポジトリ・README](https://github.com/MobiusDai/AES)

## 変更履歴

- 2026-12-22: 初回登録
