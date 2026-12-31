---
name: "The BitTorrent Protocol Specification v2 (BEP 52)"
genre: "article"
url: "https://www.bittorrent.org/beps/bep_0052.html"
published: "2008-01-10"
flags: ["unverified"]
risk_notes: "BEP 52本文のStatusはDraft。Bit Faceのtorrent構成、記載されたデータ件数・容量、クライアント間でのファイル再利用について、この仕様ページは裏付けていない。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/joejossy_12/status/2138085851917603208"]
fetched_at: "2026-12-31T12:04:51.432474+00:00"
---

# The BitTorrent Protocol Specification v2 (BEP 52)

## テーマ

- BitTorrent Protocol v2のメタ情報形式、ファイルハッシュ、ピア間転送を定める仕様。

## 著者の主張

- 仕様では、v2の非空ファイルに16 KiBブロックを葉とするMerkle treeを構成し、SHA2-256を使う。ファイルはpiece境界に整列され、内容が同一のファイルは同じroot hashになる。これらは仕様上の性質であり、特定のクライアントがtorrent間で既存ファイルを再利用することまでは示さない。

## 裏取り・注意点

- 公式BEP本文で上記の仕様を確認。StatusはDraftと表示されている。Bit Faceのtorrent群に関する投稿者の集計値や、実際のクライアントによる再利用動作はこの資料の対象外で、ここでは独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- BitTorrent.org, “The BitTorrent Protocol Specification v2 (BEP 52)”. Created: 2008-01-10. https://www.bittorrent.org/beps/bep_0052.html

## 変更履歴

- 2026-12-31: 初回登録
