---
name: "Introducing Inkling 2 Mini"
genre: "article"
url: "https://thinkingmachines.ai/news/inkling-2-mini/"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "ベンチマーク結果、性能比較、実行速度や利用体験はThinking Machines Labによる報告。記事は評価設定がモデルごとに異なる場合があると記しており、独立検証の結果ではない。記事中の言語対応、ライセンス、利用制限は確認できていない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/thepirateface/status/2124672021770785250"]
fetched_at: "2026-12-04T10:37:42.707648+00:00"
---

# Introducing Inkling 2 Mini

## テーマ

- Thinking Machines Labによる、オープンウェイトモデル「Inkling 2 Mini」の発表と、ループ構造、評価、実行方法に関する解説。

## 著者の主張

- 同社は、Inkling 2 Miniを総パラメータ数26.4B、活性パラメータ数3.4BのMixture-of-Expertsモデルと説明する。24層のうち中央の2ブロックを3回実行するループ構造を持ち、重みは主にNVFP4、最後の4層はMXFP8で配布・実行され、総メモリ使用量は約20GBとしている。同社の評価では、同規模のオープンウェイトモデルと比べてエージェント型コーディングなどに強みがある一方、知識集約型の評価では同規模モデル相当としている。ローカル推論について、少なくとも32GB RAMのMacでOllamaを使う方法、DGX Spark、Unslothおよびllama.cpp向けGGUF版に言及。Hugging Faceでモデル重みを公開し、Tinkerで推論・ファインチューニングを提供すると述べている。

## 裏取り・注意点

- 公開日、モデル構造、記載された実行条件および配布先は公式記事で確認。性能・速度・研究上の評価値は発表者の報告で、独立測定としては確認していない。記事自身が評価設定はモデル間で異なる場合があると記載している。日本語を含む対応言語、ライセンス、利用制限は記事から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Thinking Machines Lab公式記事「Introducing Inkling 2 Mini」: https://thinkingmachines.ai/news/inkling-2-mini/

## 変更履歴

- 2026-12-04: 初回登録
