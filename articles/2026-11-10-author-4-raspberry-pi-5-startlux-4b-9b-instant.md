---
name: "4台のRaspberry Pi 5でStartlux 4B/9B Instantを動かした報告"
genre: "article"
url: "https://github.com/b4rtaz/distributed-llama/discussions/302"
published: "2026-11-10"
flags: ["unverified"]
risk_notes: "速度や応答時間は投稿者による報告で、独立検証は確認していない。9Bの例ではSystem1 API、モデル・トークナイザー、設定値（nbatches 256、max-seq-len 256、q80バッファ、4スレッド）を使用しており、一般的な推論性能を示すものではない。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ai_hakase_/status/2120369435374403620"]
fetched_at: "2026-12-01T12:25:37.138922+00:00"
---

# 4台のRaspberry Pi 5でStartlux 4B/9B Instantを動かした報告

## テーマ

- Distributed Llama v0.17.1を使い、4台のRaspberry Pi 5 8GBでStartlux 4B Instantおよび9B Instantの推論を行った構成・速度報告。

## 著者の主張

- 投稿者は、4台構成でStartlux 4B Instant Q40が17.50 tok/s、9B Instant Q40が9.35 tok/sだったと報告している。比較として、4Bの1台・2台構成はそれぞれ4.72、9.57 tok/s、9Bの2台構成は4.66 tok/sと記載。9Bの実行例では3台をworkerとして指定し、System1 APIを使用している。

## 裏取り・注意点

- Discussionの投稿には4台の機種、ソフトウェア版、ネットワーク構成、9Bのコマンド例、テストリクエストと応答例が掲載されている。速度は投稿者の報告値であり、独立した実測や再現確認はしていない。4Bと9Bでテスト条件の詳細が同一とは確認できず、他のモデルや設定にそのまま適用できる性能値ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料: https://github.com/b4rtaz/distributed-llama/discussions/302

## 変更履歴

- 2026-12-04: 初回登録
