---
name: "Introducing Grafana Gavel-1: a decision model for observing your AI agents in Grafana Cloud and beyond"
genre: "eval"
url: "https://grafana.com/blog/introducing-gavel-1/"
published: "2026-12-10"
flags: ["unverified"]
risk_notes: "JudgeBenchはGrafana Labs社内の合成タスクによる評価で、記事は独立再現できないと明記。性能・コスト・速度の数値はGrafanaの報告として扱う。記事は自社のラベル付きセッションでの評価を勧め、確率の校正に限界があること、Nanoは誤セッションの45%を通すため合否判定にはまだ信頼性がないことを記載している。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/TiagerBao/status/2131345776324260323"]
fetched_at: "2026-12-27T17:54:03.728537+00:00"
---

# Introducing Grafana Gavel-1: a decision model for observing your AI agents in Grafana Cloud and beyond

## テーマ

- Grafana Gavel-1は、AIエージェントの会話を読み、依頼どおりにタスクを実行したかを fail／partial／pass の確率として採点する判定モデル群。この記事は、モデルの仕組み、学習、Grafana Labs社内ベンチマークでの評価、導入方法と制約を説明する。

## 著者の主張

- 著者は、Gavel-1がエージェントの見落とされやすい失敗を検出し、人による確認対象の選別や品質追跡に使えると説明する。Grafana Labsの内部JudgeBench（未学習の538セッション、94タスク）ではGavel-1が88.2、Claude Haiku 5.5が66.0。Gavel-1 FlashはHaiku 5.5と同等の評価で推定コスト約4%、Nanoは誤セッションの45%を通すと報告。これらは著者による評価・推定であり、独立実測ではない。

## 裏取り・注意点

- 公式記事は、Flash（5B）とNano（2B）の重みをApache 2.0で公開し、Gavel-1本体はGrafana CloudのPrivate Previewと説明する。自前利用の手順として、FlashまたはNanoを取得し、vLLM等のモデルサーバーで配信し、モデルカード記載形式のセッションを送る方法を提示。Agent Observabilityへカスタムスコアを送る方法、Grafana MCP経由で自分のエージェントに接続する方法も記載する。必要環境の目安はCUDA GPU 1基と構造化判定API対応サーバーで、テキストのみの初期構成ではFlash 24GB、Nano 12GBのGPUメモリ。導入前に自分のラベル付きセッションで評価し、閾値を調整するよう勧めている。ベンチマークは社内評価で独立再現不可、確率は完全には校正されず、判定品質はラベルに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Grafana Labs公式記事](https://grafana.com/blog/introducing-gavel-1/)

## 変更履歴

- 2026-12-27: 初回登録
