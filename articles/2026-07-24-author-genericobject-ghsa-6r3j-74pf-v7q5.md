---
name: "GenericObject GHSA-6r3j-74pf-v7q5 セキュリティアドバイザリ"
genre: "article"
url: "https://github.com/pluginsGLPI/genericobject/security/advisories/GHSA-6r3j-74pf-v7q5"
published: "2026-07-24"
flags: ["unverified"]
risk_notes: "投稿本文の説明と公式アドバイザリには差があります。アドバイザリは、GenericObjectのtypesにUPDATE権限を持つ認証済み利用者が任意コードを注入できる問題とし、影響版を2.14.14、修正版を2.14.15と記載しています。投稿本文にある未認証での悪用、別の認可問題との組み合わせ、2.14.16への更新推奨、およびCISA KEV掲載は、このアドバイザリでは確認できていません。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138113297039999288"]
fetched_at: "2027-01-01T22:39:49.328714+00:00"
---

# GenericObject GHSA-6r3j-74pf-v7q5 セキュリティアドバイザリ

## テーマ

- GenericObjectの型名を通じた任意コード注入の脆弱性に関する、pluginsGLPI公式のセキュリティアドバイザリ。

## 著者の主張

- アドバイザリによると、GenericObjectのtypesオブジェクトにUPDATE権限を持つ認証済み利用者が任意コードを注入できる。GLPI 10互換のGenericObject 2.14.14が影響を受け、修正版として2.14.15への更新を案内している。

## 裏取り・注意点

- 公式アドバイザリ本文で影響版、必要権限、修正版を確認。投稿本文の未認証悪用や2.14.16への更新推奨は、この資料からは裏付けられない。実環境での悪用状況や修正の独立検証は確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- pluginsGLPI公式GitHub Security Advisory: https://github.com/pluginsGLPI/genericobject/security/advisories/GHSA-6r3j-74pf-v7q5

## 変更履歴

- 2027-01-01: 初回登録
