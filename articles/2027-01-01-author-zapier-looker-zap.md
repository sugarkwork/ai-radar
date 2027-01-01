---
name: "ZapierのLooker不正アクセスと顧客記録・Zap設定データの照会"
genre: "article"
url: "https://thehackernews.com/2027/01/zapier-breach-exposes-customer-records.html"
published: "2027-01-01"
flags: ["unverified"]
risk_notes: "影響を受けた利用者数と、照会された記録の正確な範囲は記事時点で未確定。認証情報が個別に保存・使用されたかも確認されていない。事案の詳細はZapierの説明に基づく報道であり、独立した実測ではない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138954915066347961"]
fetched_at: "2027-01-01T17:42:03.649638+00:00"
---

# ZapierのLooker不正アクセスと顧客記録・Zap設定データの照会

## テーマ

- Zapierの従業員アカウントを使ったLookerへの不正アクセスと、顧客記録およびZap設定データの照会について報じた記事。

## 著者の主張

- 記事は、第三者が従業員アカウントの権限を使い、2026年3月30日から7月27日に顧客記録とZap設定データを照会したとZapierが説明した、と報じる。氏名、メールアドレス、ハッシュ化されたパスワード、サポートチケットの一部が照会対象に含まれた。Zapの設定欄に直接記載されたAPIキー、トークン、パスワード等は漏えいした可能性があるとしている。

## 裏取り・注意点

- 記事本文で確認できるのはThe Hacker NewsによるZapierの説明の報道。Zapierの標準App Connections等に保管した認証情報については影響の証拠がないとする一方、Zap設定へ直接記載した認証情報は対象になり得ると区別している。影響利用者数と照会記録の正確な範囲は未確定で、個々の認証情報が保存・使用されたかも確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [The Hacker News: Zapier Breach Exposes Customer Records and May Have Compromised API Keys and Access Tokens](https://thehackernews.com/2027/01/zapier-breach-exposes-customer-records.html)

## 変更履歴

- 2027-01-01: 初回登録
