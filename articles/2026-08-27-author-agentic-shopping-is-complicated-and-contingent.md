---
name: "Agentic Shopping is Complicated and Contingent"
genre: "article"
url: "https://gail.wharton.upenn.edu/research-and-insights/technical-report-agentic-shopping/"
published: "2026-08-27"
flags: ["unverified"]
risk_notes: "結果はACESを用いたフィットネスウォッチ選択のシミュレーションで、6モデル、各条件200回、temperature 1.0などページ記載の条件に依存する。実店舗での購買行動や他のエージェントへの一般化は、このページだけでは確認できない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2125046781784322153"]
fetched_at: "2026-12-27T20:28:46.696299+00:00"
---

# Agentic Shopping is Complicated and Contingent

## テーマ

- 買い物エージェントの推薦が、商品情報以外に、先に見たレビューや情報源、その提示順、プロンプトに挿入されたユーザー記憶、ツール呼び出し形式の影響を受けるかを調べた技術レポート。

## 著者の主張

- 著者らは、商品一覧だけを見せた場合は推薦が比較的安定した一方、追加の文脈によって選択が変わり、文脈を増やすほど予測しにくくなったと報告している。単一のWirecutterのスクリーンショットでGemini 3.5 Flashの選択が同サイトの推薦商品へ99ポイント移動した例、情報源の順序や挿入された「I love hiking!」という記憶で一部モデルの選択が変わった例を掲載。著者らは、実環境に近い情報やユーザー文脈を含めてエージェントを評価するよう提案している。

## 裏取り・注意点

- ページ記載の実験では、ACESシミュレーター上で要件を指定しないユーザー向けにフィットネスウォッチを選ばせ、8商品グリッド等の画像を提示。6モデルを各条件200回、temperature 1.0で試したとされる。記載された結果は著者らの実験報告であり、独立した再現・実機検証は未確認。結果を実店舗の購買や別モデルへそのまま一般化できるかは、このページからは判断できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Wharton Generative AI Labs, “Technical Report: Agentic Shopping is Complicated and Contingent” — https://gail.wharton.upenn.edu/research-and-insights/technical-report-agentic-shopping/

## 変更履歴

- 2026-12-27: 初回登録
