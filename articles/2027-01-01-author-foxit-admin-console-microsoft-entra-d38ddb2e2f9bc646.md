---
name: "Foxit Admin Console侵害とMicrosoft Entra連携用シークレットへの対応"
genre: "article"
url: "https://www.scyscan.com/news/foxit-confirms-admin-console-breach-urges-microsoft-entra-users-to-revoke-app-secrets/"
published: "2027-01-01"
flags: ["unverified"]
risk_notes: "影響を受けた顧客数とアクセスされたデータの全範囲は調査中。Huntressのサインイン件数は同社が観測した範囲の報告であり、全顧客の被害総数ではない。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138954915066347961"]
fetched_at: "2027-01-01T17:41:13.417321+00:00"
---

# Foxit Admin Console侵害とMicrosoft Entra連携用シークレットへの対応

## テーマ

- Foxit Admin Consoleで発生したテナント間認可の問題と、Microsoft Entra ID連携用クライアントシークレットへの対応を扱うセキュリティ記事。

## 著者の主張

- 記事は、攻撃者がFoxit Admin Consoleのテナント間認可の脆弱性を悪用し、一部顧客の連携設定と認証情報へアクセスしたとFoxitが説明したと報じている。Foxitは緊急修正を公開したが、修正だけでは既存のシークレットは失効しないため、影響する顧客に取り消しなどの対応を求めたとしている。記事はまた、Huntressが自社の監視範囲で観測したEntraアプリへの不正サインインを紹介している。

## 裏取り・注意点

- ScyScanの掲載情報では、Foxitの説明としてテナント間認可の問題、顧客連携設定と認証情報へのアクセス、緊急修正、既存シークレットが自動失効しない点を確認できる。Huntressの件数は同社の観測範囲に関する報告であり、全影響顧客数を示すものではない。被害顧客数とアクセスされたデータの全範囲は調査中と記事に記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [ScyScan: Foxit Admin Console Breach: 237 Successful Entra Sign-Ins, Hotfix Leaves Secrets Live](https://www.scyscan.com/news/foxit-confirms-admin-console-breach-urges-microsoft-entra-users-to-revoke-app-secrets/)

## 変更履歴

- 2027-01-01: 初回登録
