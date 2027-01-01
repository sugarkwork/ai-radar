---
name: "Language Models Can Rewrite Their Own Weights"
genre: "article"
url: "https://www.jiajunfan.com/projects/self-rewriting/"
published: "2026-11-16"
flags: ["unverified"]
risk_notes: "実用性および独立した再現性は未確認。性能向上や計算コストに関する説明は著者らの報告であり、独立実測ではない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/FanJiajun67938/status/2126161659681255798"]
fetched_at: "2027-01-01T17:54:23.621662+00:00"
---

# Language Models Can Rewrite Their Own Weights

## テーマ

- 言語モデルが自身の推論を使って自身の重みを書き換える「self-rewriting」の研究プロジェクトページ。

## 著者の主張

- 著者らは、モデルが勾配や追加学習を使わず、回答済みの練習問題と隠れ状態を調べて失敗原因を診断し、重み編集を試し、テストで支持された編集だけを採用すると説明している。ページでは、Qwen3.5の27Bモデルで未見問題の精度向上や破損重みの修復を報告し、同一系列の2B・4B・9B・27B比較では自己改善が成立したのは27Bのみとしている。これらは著者らによる報告。

## 裏取り・注意点

- 公式プロジェクトページとarXiv掲載の要旨を確認。arXiv要旨も、勾配なしの重み編集、未見問題での評価、サイズ別の結果を記載している。独立した動作確認や再現性は確認していない。ページは編集を練習問題で評価して採否を決める流れを説明するが、ページ上の説明だけから一般的な実用性を保証するものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [作者本人のプロジェクトページ](https://www.jiajunfan.com/projects/self-rewriting/)
[論文のarXiv要旨](https://arxiv.org/abs/2611.21885)

## 変更履歴

- 2027-01-01: 初回登録
