---
name: "6枚のIntel Arc B580で組んだメール分類用ローカル推論ノード"
genre: "article"
url: "https://www.reddit.com/r/LocalLLaMA/comments/1yt49gh/im_building_a_1600ts_email_filtering_node_out_of/"
published: "2026-12-25"
flags: ["unverified"]
risk_notes: "毎秒5〜10通以上という処理量や最適化の効果は投稿者の説明・見積もりで、独立した計測結果としては確認できていない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/twryunosuke/status/2136658863407477180"]
fetched_at: "2026-12-26T22:19:13.751480+00:00"
---

# 6枚のIntel Arc B580で組んだメール分類用ローカル推論ノード

## テーマ

- Intel Arc B580を6枚搭載したローカル推論ノードを、60万通のメール分類に使う構成と最適化の紹介。

## 著者の主張

- 投稿者は、PCIe x1の通信待ちを減らすためCPU側・GPU側およびカード間にdispatch queueを設け、複数GPUの稼働率を上げたと説明している。また、リクエストごとのbuffer割り当てによるOOMを避けるため、共有bufferを構築したと述べる。投稿者の見積もりでは、メールの長さに応じて毎秒5〜10通以上を処理できる。これらは投稿者による説明・見積もりである。

## 裏取り・注意点

- 投稿本文で確認できるのは構成と最適化についての投稿者の説明、および処理量の見積もり。独立した再現試験や実測の裏付けは確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [投稿本文](https://www.reddit.com/r/LocalLLaMA/comments/1yt49gh/im_building_a_1600ts_email_filtering_node_out_of/)

## 変更履歴

- 2026-12-26: 初回登録
