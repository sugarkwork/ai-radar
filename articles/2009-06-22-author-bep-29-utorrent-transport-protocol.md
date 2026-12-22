---
name: "BEP 29: uTorrent Transport Protocol"
genre: "article"
url: "https://www.bittorrent.org/beps/bep_0029.html"
published: "2009-06-22"
flags: ["unverified"]
risk_notes: "unverified。仕様文書の説明と公開情報を確認したもので、現在のクライアントでの挙動や実用上の効果、再現性は独立に確認していない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/joejossy_12/status/2135118417132740685"]
fetched_at: "2026-12-22T06:08:56.843184+00:00"
---

# BEP 29: uTorrent Transport Protocol

## テーマ

- BitTorrentのuTP（UDP上のトランスポートプロトコル）と、遅延を用いた輻輳制御。

## 著者の主張

- 仕様文書は、モデムの送信バッファが埋まることで対話型通信に遅延が生じる問題と、従来の対処としてアップロード速度を回線容量のおよそ80%に制限する方法を説明する。uTPはキュー遅延を制御に用い、遅延が大きくなると送信を抑える設計で、文書は実装上の目標遅延を100 msとしている。

## 裏取り・注意点

- 公式BEP 29で確認できるのはプロトコル設計と文書上の説明であり、現行クライアントでの実装状況や個別環境での効果を示す実測ではない。投稿の「swarm health」の説明は投稿者の整理として扱う。BEP 3はBitTorrentのピアプロトコルがTCPまたはuTP上で動作すると記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- BEP 29（公式仕様、Arvid Norberg、Created: 22-Jun-2009）: https://www.bittorrent.org/beps/bep_0029.html
BEP 3（公式BitTorrentプロトコル仕様）: https://www.bittorrent.org/beps/bep_0003.html

## 変更履歴

- 2026-12-22: 初回登録
