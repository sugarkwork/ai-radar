---
name: "JPYC決済の始め方 — AIエージェントが買えるお店にする x402 入門"
genre: "article"
url: "https://www.exdirect.net/mind/jpycpay"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "紹介ページでは本の導入手順の全容は読めず、購入者向けです（掲載時点の表示価格は税込3,300円）。facilitator や店舗側部品、本番決済・試験の説明は著者・販売者の記述であり、独立には検証していません。"
type: "article"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/xb_bittensor/status/2134621844359832017"]
fetched_at: "2026-12-21T02:02:05.060799+00:00"
---

# JPYC決済の始め方 — AIエージェントが買えるお店にする x402 入門

## テーマ

- JPYC と x402 を使い、AIエージェントが商品や有料 API を購入できるようにする手順を扱う電子書籍の紹介ページ。書籍は下書き 0.5版で、facilitator、PHP の店舗、Node.js API への組み込み、試験、公開前点検、運用を扱うと説明されています。

## 著者の主張

- 著者・販売者は、書籍を Claude Code に追加して説明を受けながら導入できると説明しています。ページにある手順は、購入後に専用 URL を受け取り、`claude mcp add --transport http jpycpay-book <あなた専用の URL>` を実行し、AI に導入を依頼するというものです。著者は、買い手にガス代が不要で店舗サーバーに秘密鍵を置かない構成、本物の Polygon 上での支払い確認も書籍に含むと述べています。

## 裏取り・注意点

- 紹介ページには具体的な MCP 登録コマンドと書籍の対象範囲が記載されています。書籍本文と導入手順一式は購入者向けで、Kurage JPYC Pay のプログラム・部品は別途販売と記載されています。決済機能や試験結果は著者側の説明であり、独立検証はありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 書籍の記載言語は日本語。MCP 登録手順とClaude Codeで利用する方法を掲載。（出典: https://www.exdirect.net/mind/jpycpay）

## 出典

- 一次資料：記事・書籍紹介ページ https://www.exdirect.net/mind/jpycpay
改訂履歴（初版公開日） https://www.exdirect.net/mind/jpycpay/history
著者による技術記事 https://exbridge.jp/vibeblog/2026-12-15-x402-jpyc-jissou.html

## 変更履歴

- 2026-12-21: 初回登録
