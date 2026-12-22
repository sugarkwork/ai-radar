---
name: "No Second Run: Does RSI Stop at Frontier Pre-training?"
genre: "article"
url: "https://arxiv.org/abs/2611.10719"
published: "2026-11-07"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2122511299728859629"]
fetched_at: "2026-12-22T12:17:57.420004+00:00"
---

# No Second Run: Does RSI Stop at Frontier Pre-training?

## テーマ

- フロンティア規模の事前学習で再帰的自己改善（RSI）をどう進めるかを扱う技術報告。単一の事前学習実行を繰り返すのではなく、デバッグ、事後学習後の伸びしろ評価、評価指標の構築など、個別に反復できる小さなループへ分解する考え方を説明している。

## 著者の主張

- 著者らは、801-30B-A3B-Baseをゼロから11.8兆トークン、3か月で学習したと報告し、データ・インフラ・学習レシピにまたがる改善例を示す。評価では、Tiny-SFTなどを使って基盤モデルの事後学習後の伸びしろを測る方法も紹介している。これらの性能・改善値は論文中の著者らの報告であり、独立した再現結果として扱わない。

## 裏取り・注意点

- arXiv本文に、反復可能なループへの分解、各ループの目的、実験の説明がある。公式GitHub READMEも論文の概要と主張を掲載している。一方、READMEでは801-30B-A3B-Baseの公開を「coming soon」としており、投稿に記載されたデータセットページではTiny-SFTデータセットを確認できる。モデル配布状況とデータセット公開状況は区別すること。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文・公開日: https://arxiv.org/abs/2611.10719
論文本文: https://arxiv.org/html/2611.10719
著者らの公式GitHub README: https://github.com/GAIR-NLP/801-30B
Tiny-SFTデータセットの配布ページ: https://huggingface.co/datasets/SII-GAIR-NLP/801-30B-A3B-tiny-sft-dataset

## 変更履歴

- 2026-12-22: 初回登録
