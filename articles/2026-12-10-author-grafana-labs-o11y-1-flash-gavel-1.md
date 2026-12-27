---
name: "Grafana LabsのO11y-1 FlashとGavel-1発表"
genre: "article"
url: "https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "性能・費用・速度の数値はGrafana Labsの発表に記載された評価結果。O11y-1 Flashの比較は同社が示す公開ベンチマーク上の結果、Gavel-1の比較は同社内テストであり、独立した再現確認はしていない。実用環境での効果や再現性は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Romka2x/status/2131895387321725357"]
fetched_at: "2026-12-27T08:22:11.928314+00:00"
---

# Grafana LabsのO11y-1 FlashとGavel-1発表

## テーマ

- Grafana Labsが発表した、観測用途のオープンウェイトモデルGrafana O11y-1 Flashと、AIエージェントの会話を評価するGrafana Gavel-1について。

## 著者の主張

- Grafana Labsは、O11y-1 FlashをGrafana Assistantの内部評価タスクから生成した合成データによる11,976件のアシスタント応答例でQwen3.8-27Bをファインチューニングしたと説明している。ダッシュボード作成、メトリクス・ログ・トレースを横断するインシデント調査、データソース選択とクエリ作成を用途として挙げる。公開ベンチマークo11y-benchで64タスク中52件を3試行すべてで正解し、同社が比較対象としたQwen3.8-27Bの41件を上回ったと発表している。O11y-1 Flashの重みはApache 2.0で公開すると記載。

Gavel-1については、AIエージェントの会話を読み、依頼どおりに実行したかを判定するモデル群と説明。大規模版はGrafana CloudのPrivate Preview、FlashとNanoは自前インフラで動かせるオープンウェイト版として紹介している。同社内のJudgeBenchでは94タスク・数百セッションで88/100、従来モデルの66/100を得たとし、判定時間やセッション当たり推定費用の比較も掲載している。

## 裏取り・注意点

- 記事本文で確認できるのはGrafana Labsによるモデル構成、用途、提供形態、評価結果の発表。ベンチマーク数値は独立実測ではなく、Gavel-1のJudgeBenchは同社内テストと明記されている。記事は具体的な導入・実行手順を掲載するものではないため、実環境での効果や再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Grafana Labs公式発表（2026-12-10）: https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/

## 変更履歴

- 2026-12-27: 初回登録
