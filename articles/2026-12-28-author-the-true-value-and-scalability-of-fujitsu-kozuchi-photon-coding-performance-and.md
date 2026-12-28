---
name: "The True Value and Scalability of Fujitsu Kozuchi PHOTON: Coding Performance and PHOTONization of Existing VLMs"
genre: "article"
url: "https://blog-en.fltech.dev/entry//2026/12/28/fujitsu-kozuchi-photon-coding-vlm-photonization-en"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "指定された英語版ページは今回取得できなかった。公開日および記事内容は、同日公開の富士通研究所による日本語版で確認した。英語版固有の本文や差分は未確認。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/aki_miyabi_VRC/status/2137415984709595412"]
fetched_at: "2026-12-28T20:42:06.679382+00:00"
---

# The True Value and Scalability of Fujitsu Kozuchi PHOTON: Coding Performance and PHOTONization of Existing VLMs

## テーマ

- 富士通独自のPHOTONアーキテクチャを用いた35B規模モデルの開発と、既存VLMの視覚エンコーダへのPHOTON技術の展開。

## 著者の主張

- 著者は、PHOTON 35B A3B（Phase 1）がSWE-Bench Pro V2で69.70%を記録し、比較した6モデル中Qwen3.6-35B-A3Bに次ぐ結果だったと報告している。また、既存VLMの視覚エンコーダを再学習せずPHOTON化し、CPU 8コアの測定条件で4K相当画像1枚の処理時間を76.8秒から7.89秒に短縮したと説明。記事では、データ混合比の探索や学習基盤の最適化など、開発過程も紹介している。これらは著者・富士通による報告値であり、独立実測とは区別する。

## 裏取り・注意点

- 富士通研究所の日本語版記事で、公開日、評価方法、モデル比較表、視覚エンコーダの測定条件を確認。SWE評価は共通エージェント環境、統一した指示文・ツール・採点用テストを使い、各問1試行と記載されている。4K相当画像の処理時間は記事上、同一CPU環境・BF16で測定し、2回の測定値の平均としている。数値と効果は富士通の報告であり、独立再現は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 富士通研究所の日本語版記事（2026-12-28）：https://blog.fltech.dev/entry//2026/12/28/fujitsu-kozuchi-photon-coding-vlm-photonization-ja

## 変更履歴

- 2026-12-28: 初回登録
