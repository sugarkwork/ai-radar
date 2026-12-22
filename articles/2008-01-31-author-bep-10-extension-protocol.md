---
name: "BEP 10: Extension Protocol"
genre: "article"
url: "https://www.bittorrent.org/beps/bep_0010.html"
published: "2008-01-31"
flags: ["unverified"]
risk_notes: "規格本文を根拠にした未検証の手順です。個別クライアントでの実用性や再現性は確認していません。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/joejossy_12/status/2135103696971481369"]
fetched_at: "2026-12-22T06:01:37.026284+00:00"
---

# BEP 10: Extension Protocol

## テーマ

- BitTorrent Extension Protocol（BEP 10）。標準BitTorrentプロトコル上で拡張メッセージを運ぶための仕様です。

## 著者の主張

- BEP 10は拡張機能のための薄い転送層として設計されています。本文の仕様では、予約バイトのビットで対応を示し、メッセージID 20のextendedメッセージで拡張handshakeを送ります。handshakeのbencoded辞書の「m」は拡張名とメッセージIDを対応づけ、未知の拡張名は無視します。IDはピアごとに管理し、値0で拡張を無効化できます。拡張名には導入クライアントを示す短い接頭辞を付ける慣例も説明されています。

## 裏取り・注意点

- これらの手順と仕様はBEP 10本文で確認しました。本文はpeer exchangeやmetadata exchange自体を定義せず、拡張を運ぶ仕組みを定めると説明しています。投稿の「旧クライアントが影響を受けない」という要約は規格の設計意図に沿いますが、特定クライアントでの動作を独立に検証したものではありません。実用性・再現性は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [BEP 10: Extension Protocol](https://www.bittorrent.org/beps/bep_0010.html)（公式規格。著者: Arvid Norberg、Ludvig Strigeus、Greg Hazel。Created: 2008-01-31。Status: Accepted、Type: Standards Track）

## 変更履歴

- 2026-12-22: 初回登録
