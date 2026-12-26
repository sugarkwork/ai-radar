---
name: "authentik: フェデレーションJWTのユーザー名照合に関するセキュリティアドバイザリ"
genre: "article"
url: "https://github.com/goauthentik/authentik/security/advisories/GHSA-6v2c-352p-ghmw"
published: "2026-11-25"
flags: []
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2136828923946365347"]
fetched_at: "2026-12-26T16:48:24.285330+00:00"
---

# authentik: フェデレーションJWTのユーザー名照合に関するセキュリティアドバイザリ

## テーマ

- authentikのフェデレーションOIDC連携で、OAuth2プロバイダーが受け付けるJWTのユーザー名照合により既存ユーザーとして扱われる問題についての公式セキュリティアドバイザリ。

## 著者の主張

- advisoryは、フェデレーションOIDCソースからのJWTが、そのJWTに含まれるユーザー名を持つ既存ユーザーに一致し得ると説明している。影響対象は、OAuth2プロバイダーがフェデレーションOIDCソースのJWTを受け付ける構成に限られる。そのようなソースに任意のユーザー名を含むJWTを発行させられる者は、当該プロバイダーのトークンが受け入れられる場所で既存ユーザーとして操作でき、そのユーザーのアカウントはサービスアカウントにもなると記載されている。修正版はauthentik 2026.5.9および2026.8.7。更新までの回避策として、連携OIDCソースに設定したIDプロバイダーの利用者が自分のユーザー名またはニックネームを設定できないようにすることを推奨している。

## 裏取り・注意点

- 対象リポジトリの公式GitHub Security Advisoryで、公開日、影響する構成、影響版、修正版、回避策を確認した。advisory記載の影響版は2026.5.8以前および2026.8.6以前。CVSS v3は8.7、CVEは「No known CVE」と記載されている。これはadvisoryの記述であり、独立した実機検証結果ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- goauthentik/authentik 公式GitHub Security Advisory: https://github.com/goauthentik/authentik/security/advisories/GHSA-6v2c-352p-ghmw

## 変更履歴

- 2026-12-26: 初回登録
