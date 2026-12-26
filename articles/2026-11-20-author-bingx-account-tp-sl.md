---
name: "BingX Account TP/SLの仕組みと先物取引での設定方法"
genre: "finance-quant"
url: "https://bingx.com/en/learn/article/what-is-bingx-account-tp-sl-how-to-use-it-for-futures-trading"
published: "2026-11-20"
flags: ["unverified"]
risk_notes: "記事によると機能は段階的に提供中で、全アカウントで利用可能とは限らず、地域・アカウント・契約によって利用条件が異なる。記事記載の機能や設定手順について、独立した実機確認は行っていない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/joejossy_12/status/2124098519828967539"]
fetched_at: "2026-12-26T11:32:04.942967+00:00"
---

# BingX Account TP/SLの仕組みと先物取引での設定方法

## テーマ

- BingXのAccount TP/SLを使い、対象となる複数の無期限先物ポジションについて、合算未実現PnLを基準に利確・損切りトリガーを設定する方法。

## 著者の主張

- 記事では、BingX Account TP/SLは対象ポジションの合算未実現PnLが設定値に達すると、対象ポジションを閉じる成行注文を送信すると説明している。記事に示された設定手順は、Proモードの「Futures → Positions」で口座PnL概要から「+ Account TP/SL」を開き、Last PriceまたはMark Priceを選択してTP・SL値を入力し、確認するというもの。記事によると、対象はUSDT・USDC無期限先物で、Coin-M先物は対象外。

## 裏取り・注意点

- 上記の機能範囲、設定手順、実行上の挙動はBingX公式記事に記載された内容。記事は、トリガー値が約定結果を保証せず、スリッページ・手数料・市場状況により実際の損益が異なる場合や、一部ポジションが閉じられず残る場合があると説明している。また、未約定の新規注文は自動キャンセルされず、清算がAccount TP/SLより優先されるとしている。これらは記事の説明であり、独立した実機検証結果ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- BingX公式記事「What Is BingX Account TP/SL and How to Use It for Futures Trading?」https://bingx.com/en/learn/article/what-is-bingx-account-tp-sl-how-to-use-it-for-futures-trading

## 変更履歴

- 2026-12-26: 初回登録
