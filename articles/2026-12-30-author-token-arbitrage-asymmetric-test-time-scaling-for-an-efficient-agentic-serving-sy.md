---
name: "Token Arbitrage: Asymmetric Test-Time Scaling for an Efficient Agentic Serving System"
genre: "article"
url: "https://arxiv.org/abs/2612.48596"
published: "2026-12-30"
flags: ["unverified"]
risk_notes: "TokenArbの評価値は論文著者の報告であり、ここでは独立再現を確認していない。対象は2つのオープンウェイトfrontierモデル、2つの小型モデル、2つのエージェントベンチマークでの評価。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2139188119744495920"]
fetched_at: "2027-01-02T10:13:36.614366+00:00"
---

# Token Arbitrage: Asymmetric Test-Time Scaling for an Efficient Agentic Serving System

## テーマ

- エージェントの各ターンでfrontierモデルが生成を始め、出力の不確実性が下がった時点で小型モデルに続きを引き継ぐ、学習不要の推論サービング方式TokenArbを提案する論文。

## 著者の主張

- 論文によると、frontierモデルは各ターンの冒頭を生成し、直近64トークンの平均エントロピーが閾値を下回ると小型モデルへ引き継ぐ。小型モデルは複数の試行を並列に行い、最初に有効な出力を採用する。著者らは2つのオープンウェイトfrontierモデル、2つの小型モデル、2つのエージェントベンチマークで、frontierモデル単独に比べタスクあたりの費用を34〜65%削減し、解決数は単独時の85.1〜99.5%、費用あたりの解決数は1.4〜2.9倍だったと報告している。

## 裏取り・注意点

- 方式と数値はarXiv掲載論文の要旨・本文に記載された著者報告。ここでは独立した実装や再現結果を確認していない。閾値はモデルに依存し得るため利用者が設定するパラメータと論文は説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文: https://arxiv.org/abs/2612.48596

## 変更履歴

- 2027-01-02: 初回登録
