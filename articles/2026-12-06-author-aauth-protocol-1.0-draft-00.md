---
name: "AAuth Protocol 1.0 – draft 00"
genre: "article"
url: "https://openid.net/specs/aauth-protocol-1_0-00.html"
published: "2026-12-06"
flags: ["unverified"]
risk_notes: "draft 00の仕様草案。本文に記載された方式の実用性や再現性は独立に確認していない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/twryunosuke/status/2136795410962534557"]
fetched_at: "2026-12-26T22:03:39.710181+00:00"
---

# AAuth Protocol 1.0 – draft 00

## テーマ

- AIエージェントが自身の識別情報を示し、人の代理としてリソースへアクセスする際の認証・認可プロトコル草案。

## 著者の主張

- 仕様は、エージェントの識別、署名付きリクエスト、本人サーバーによる同意やミッション管理、リソースへのアクセス認可を定義すると説明している。投稿文は、エージェントを識別し、本人の同意とサービス側のアクセス制御を連携させる案として紹介している。

## 裏取り・注意点

- 一次資料では、エージェントごとの識別子と署名鍵、HTTP Message Signatureで署名するリクエスト、リソースアクセスの複数モードが定義されている。本人サーバーが同意やミッションを管理し、アクセスサーバーと連携する構成も説明される。これはOpenID Foundationのdraft 00であり、仕様草案に記された機能・手順の確認であって、実装の稼働や実用性を独立に検証したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- OpenID Foundation, AAuth Protocol 1.0 – draft 00: https://openid.net/specs/aauth-protocol-1_0-00.html

## 変更履歴

- 2026-12-26: 初回登録
