---
name: "API COST CO. — 出荷前のAPI費用見積もりプロンプト"
genre: "prompt-design"
url: "https://x.com/RealMarvelX/status/2121196301572329949"
prompt_sha1: "f18dc40cd9602833f9d06a0da62f6f7fa6c6ea8d"
target: "機能・技術スタック・想定利用者数から出荷前の月次API関連費用を見積もるLLM"
transcribed_from: "image"
flags: ["unverified"]
risk_notes: "投稿者が述べる「請求額を30%削減する3案」の効果は独立に確認されていない。"
type: "prompt"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/RealMarvelX/status/2121196301572329949"]
fetched_at: "2026-12-10T20:19:28.873987+00:00"
---

# API COST CO. — 出荷前のAPI費用見積もりプロンプト

## 目的

- 機能を出荷する前に、モデル呼び出しや周辺サービスの費用を項目別に見積もる。

## 前提

- 機能、技術スタック、想定利用者数を入力する。価格を示す根拠がない項目は「unverified」と表示する。見積もり値は入力した使用量と価格情報に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## プロンプト本文

```
API COST CO.
estimate before you ship
mail | @realmarvelx

paste [feature + stack + expected users]

1x model calls: $?
avg input + output tokens per request, public price w/ link + date

1x retries + failures: $?
1x embeddings / vector db: $?
1x hosting + db + bandwidth: $?
1x third-party apis: $?
1x hidden stuff: $?
logging, free-tier cliffs, per-seat fees, rate-limit upgrades

subtotal at launch: $?/mo
total at 10x users: $?/mo
cost per user: $?

house rules: show the math. never invent prices — no source, print "unverified". flag the line item that blows up first. end with 3 ways to cut the bill 30%.
```

## 使い方

- 角括弧内に見積もり対象の機能、技術スタック、想定利用者数を入れてLLMに渡す。平均入力・出力トークン数や各サービスの価格根拠を確認し、起動時と利用者10倍時の月額、ユーザー当たり費用、先に膨らむ項目を出させる。価格の出典が提示されない項目は「unverified」とする。

## 注意点

- 画像に記載されたプロンプトと投稿本文に基づく登録。投稿本文は10倍利用時の費用や費用が膨らむ項目の提示、価格出典がない場合の「unverified」表示を説明している。30%削減案は投稿者の説明で、達成効果を示す根拠は確認していない。費用は入力した利用量・価格・条件に基づく見積もりであり、請求額の保証ではない。

## 変更履歴

- 2026-12-10: 初回登録
