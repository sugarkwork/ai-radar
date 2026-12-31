---
name: "The Hacker News：Citrix NetScalerの認証迂回を使い94件のセッションを取得した攻撃報告"
genre: "article"
url: "https://thehackernews.com/2026/12/hacker-exploits-critical-citrix.html"
published: "2026-12-30"
flags: []
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138488519060570609"]
fetched_at: "2026-12-31T06:01:48.502448+00:00"
---

# The Hacker News：Citrix NetScalerの認証迂回を使い94件のセッションを取得した攻撃報告

## テーマ

- CVE-2026-19490によるCitrix NetScalerの認証迂回と、2026年12月24日に記録された大規模スキャン・悪用活動。

## 著者の主張

- Ravie Lakshmananは、SOCRadarの調査として、69か国のNetScaler 9,337件が調べられ、98件が脆弱と判定され、そのうち94件が有効なセッションCookieを返したと報じている。記事は、攻撃者がその後6台でroot権限取得を試みたものの、成功したとは確認されていないこと、AIエージェントが作業の一部に関与した可能性を示す兆候があることも伝えている。これらは記事が紹介するSOCRadarの評価であり、独立した実機検証ではない。

## 裏取り・注意点

- Citrixのセキュリティ情報では、CVE-2026-19490は特定のGatewayまたはAAA構成に関係する認証迂回として説明され、14.1系統は14.1-73.32より前、13.1系統は13.1-63.21より前などが影響対象とされている。SOCRadarは、94件という数字が攻撃者側の公開ファイルに基づき、被害組織から確認されたものではないと明記している。またSOCRadarが案内する更新後の現行最低版は14.1-73.64または13.1-64.43で、修正適用だけでは既存セッションが終了しないため、アクティブセッションの終了も推奨している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事：[The Hacker News](https://thehackernews.com/2026/12/hacker-exploits-critical-citrix.html)
調査報告：[SOCRadar](https://socradar.io/blog/cve-2026-19490-netscaler-mass-exploitation/)
製品の脆弱性情報：[Citrix Security Bulletin CTX696939](https://support.citrix.com/external/article/CTX696939/)

## 変更履歴

- 2026-12-31: 初回登録
