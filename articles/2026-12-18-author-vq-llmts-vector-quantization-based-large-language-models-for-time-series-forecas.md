---
name: "VQ-LLMTS: Vector Quantization-based Large Language Models for Time Series Forecasting and Understanding"
genre: "article"
url: "https://arxiv.org/abs/2612.30433"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "予測精度などの数値は論文著者の報告で、独立した実測ではない。実用性・再現性は未確認。論文自身も、RVQ単独の下流タスクへの寄与を切り分けられていないと記載している。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/arnaudmercier/status/2135053876193608049"]
fetched_at: "2026-12-21T17:33:35.014517+00:00"
---

# VQ-LLMTS: Vector Quantization-based Large Language Models for Time Series Forecasting and Understanding

## テーマ

- 連続値の時系列を、残差ベクトル量子化による階層的な時間コードとしてLLMの入力・出力語彙に組み込む研究。

## 著者の主張

- 著者らは、合成データで時間コードブックを学習し、合成タスクと実データの単変量系列で次トークン予測を整合させる構成を提案している。論文の報告では、M4で回帰版のweighted OWAは未来テキストなしで0.8685、PatchTST予測のL2コンテキストありで0.8485。データセットにより改善幅は異なり、TOTEMベースラインが全体として上回る。

## 裏取り・注意点

- 公開されたarXiv論文の要旨と投稿履歴を確認。数値・性能は著者らの評価報告として扱う。著者らは、再構成・連続潜在表現・テキスト摂動の分析は枠組み全体を支持する一方、RVQの下流タスクへの増分寄与を単独では分離していないと述べている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文ページ: https://arxiv.org/abs/2612.30433

## 変更履歴

- 2026-12-22: 初回登録
