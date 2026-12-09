---
name: "LINE経由でMuseを呼び出す中継構成"
genre: "article"
url: "https://x.com/ash_djshu/status/2120078644131561800"
published: "2026-11-10"
flags: ["unverified"]
risk_notes: "この構成の実用性や再現性は独立確認していない。Googleカレンダー連携などの具体的な動作、設定手順や必要条件は投稿の記載だけでは確認できない。"
type: "article"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/tetumemo/status/2121105847518671323"]
fetched_at: "2026-12-09T23:40:53.715349+00:00"
---

# LINE経由でMuseを呼び出す中継構成

## テーマ

- LINEとMuseの間を中継する構成について、著者が仕組みを紹介した投稿。

## 著者の主張

- 著者の説明では、自分用のLINE公式アカウントとMessaging APIのWebhookを用意し、Cloudflare Workersで受信したメッセージをKVにジョブとして保存する。Museが10秒おきにジョブを確認して回答し、結果をLINEへPushで返す。グループではメンション起動、テキスト送受信のみとのこと。これは著者による説明で、独立実測ではない。

## 裏取り・注意点

- LINE Developersの公式記事はMessaging APIをCloudflare Workersで動かすWebhookの構成例を掲載し、Cloudflare公式資料はWorkersからKVを利用できることを説明している。ただし、それらはこの投稿のMuse連携全体や著者の実装を検証するものではない。Museによるジョブ処理やカレンダー連携の実用性・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者の投稿: https://x.com/ash_djshu/status/2120078644131561800
LINE DevelopersのWorkersを使うMessaging APIボット解説: https://developers.line.biz/en/tips/2026/10/01/messaging-api-bot-cloudflare-hono/
Cloudflare Workers KV公式資料: https://developers.cloudflare.com/kv/

## 変更履歴

- 2026-12-09: 初回登録
