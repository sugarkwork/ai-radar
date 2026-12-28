---
name: "xmlseclibsの空HMAC鍵による署名偽造に関するVulnCheckアドバイザリ"
genre: "article"
url: "https://www.vulncheck.com/advisories/xmlseclibs-before-3.2.1-and-4.0.0-before-5.0.3-signature-forgery-via-empty-hmac-key"
published: "2026-12-26"
flags: ["unverified"]
risk_notes: "VulnCheckのアドバイザリはCVSS 9.1を記載しているが、投稿文にあるCVSS v3.1 7.4の評価はこのページでは確認できない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137195369067118849"]
fetched_at: "2026-12-28T04:14:00.567662+00:00"
---

# xmlseclibsの空HMAC鍵による署名偽造に関するVulnCheckアドバイザリ

## テーマ

- xmlseclibsのXML署名検証で、空または未設定のHMAC-SHA1鍵が受け入れられる脆弱性。

## 著者の主張

- VulnCheckは、未認証の攻撃者が公開された空鍵で有効なHMACを作り、認証アサーションなどの偽造XMLを署名済みとして受け入れさせ得ると説明している。影響範囲は3.2.1未満、および4.0.0以上5.0.3未満。アドバイザリ記載のCVSSは9.1。

## 裏取り・注意点

- 確認した一次資料はVulnCheckのアドバイザリ本文。CVE-2026-160417、影響バージョン範囲、脆弱性の説明、CVSS 9.1、修正関連資料への参照を確認した。投稿文にあるCVSS v3.1 7.4はこのアドバイザリ本文では確認できず、別評価の根拠は未確認。実環境での再現や影響確認は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [VulnCheck: xmlseclibs before 3.2.1 and 4.0.0 before 5.0.3 Signature Forgery via Empty HMAC Key](https://www.vulncheck.com/advisories/xmlseclibs-before-3.2.1-and-4.0.0-before-5.0.3-signature-forgery-via-empty-hmac-key)

## 変更履歴

- 2026-12-28: 初回登録
