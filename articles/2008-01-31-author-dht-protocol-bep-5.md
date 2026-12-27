---
name: "DHT Protocol（BEP 5）"
genre: "article"
url: "https://www.bittorrent.org/beps/bep_0005.html"
published: "2008-01-31"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/joejossy_12/status/2131490919098507537"]
fetched_at: "2026-12-27T14:51:18.369824+00:00"
---

# DHT Protocol（BEP 5）

## テーマ

- BitTorrentのtrackerless torrentでpeerの連絡先を保存・探索するDHTプロトコルと、ノードのルーティングテーブル管理。

## 著者の主張

- 投稿者は、DHTが分散してpeer情報を保持し、ノードが応答しなくなった場合も探索を続ける設計のため、単一ノードへの依存を減らすと説明している。単一ノード停止時の影響についての説明は投稿者自身の見解。

## 裏取り・注意点

- BEP 5には、DHTノードが少数の連絡先をルーティングテーブルに保持すること、infohashに近いノードへ反復して問い合わせるpeer探索、応答状況に基づくgood/questionable/badの扱い、バケット上限K=8、15分間変更のないバケットのrefresh、およびクライアント再起動間のルーティングテーブル保存が記載されている。仕様はプロトコル設計の説明であり、個別のダウンロード速度やseedの存在を保証しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- BitTorrent.org, “DHT Protocol” (BEP 5)。Created: 2008-01-31。https://www.bittorrent.org/beps/bep_0005.html

## 変更履歴

- 2026-12-27: 初回登録
