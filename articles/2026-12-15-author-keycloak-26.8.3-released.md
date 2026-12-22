---
name: "Keycloak 26.8.3 released"
genre: "article"
url: "https://www.keycloak.org/2026/12/keycloak-2683-released"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "投稿にあるCVSS 9.6、外部ログイン環境でパスワードやMFAなしに管理者を偽装できるという詳細は、確認したリリース記事では裏付けられない。記事には、別レルムの管理者を偽装できる「impersonation」ロールの権限昇格問題が修正項目として記載されている。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ShuaiMilo/status/2135149118544884108"]
fetched_at: "2026-12-22T01:27:02.308028+00:00"
---

# Keycloak 26.8.3 released

## テーマ

- Keycloak 26.8.3のリリースとセキュリティ修正。

## 著者の主張

- 公式リリース記事は、26.8.3で複数のセキュリティ問題を修正したと記載。例として「impersonation」ロールで他レルムの管理者を偽装できる権限昇格問題（CVE-2026-133431）を挙げている。

## 裏取り・注意点

- 確認できた一次資料はKeycloak公式の26.8.3リリース記事。記事は公開日を2026年12月15日とし、修正済み問題を列挙している。投稿にあるCVSS 9.6や、外部ログイン環境でパスワード・MFAなしに管理者を偽装できるという説明は、この記事からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Keycloak公式リリース記事: https://www.keycloak.org/2026/12/keycloak-2683-released

## 変更履歴

- 2026-12-22: 初回登録
