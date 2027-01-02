---
name: "Server Links: Let Agents on Different OpenBot Servers Work Together"
genre: "agent-framework"
url: "https://openbot.run/guides/server-links"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "手順と仕様は公式ガイドの記載に基づくもので、実環境での動作は独立検証されていません。記事ではリンクが双方向かつ広いアクセス権を与えると説明されているため、信頼できるサーバー間に限定する必要があります。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/twryunosuke/status/2137708426998542758"]
fetched_at: "2027-01-02T02:39:57.713046+00:00"
---

# Server Links: Let Agents on Different OpenBot Servers Work Together

## テーマ

- OpenBotの別サーバー上にいるエージェントへタスクを渡し、結果を会話に戻すServer Linksの設定と利用方法を解説する公式ガイド。自分が所有するサーバー同士のリンクと、別アカウントのサーバーから特定エージェントを共有する接続方法を扱う。

## 著者の主張

- 著者は、Server Linksで同一アカウント所有のサーバー間に双方向の接続を作り、エージェントが相手サーバーのMCPツールを利用できると説明している。記事には設定手順、タスクの開始・結果確認、ファイル送受信の上限、接続先ごとの権限設定、リンク解除方法が示されている。

## 裏取り・注意点

- 公式ガイド本文で公開日と手順を確認。記事によると、リンクは双方のサーバー上のエージェントに広いアクセスを与え、チャットやルーティンなども操作対象になり得る。受信タスク時に利用できないツールやファイル転送の制限も記載されている。これらは記事の説明であり、実環境での動作確認や独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [OpenBot公式ガイド](https://openbot.run/guides/server-links)

## 変更履歴

- 2027-01-02: 初回登録
