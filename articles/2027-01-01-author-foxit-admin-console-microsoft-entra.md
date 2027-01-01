---
name: "Foxit Admin Console侵害とMicrosoft Entra連携シークレットの対応"
genre: "article"
url: "https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html"
published: "2027-01-01"
flags: ["unverified"]
risk_notes: "影響を受けた顧客数、アクセスされたデータの全範囲、他の連携やFoxitシステムへの影響は記事公開時点で調査中。Huntressの試行・成功ログイン数は同社の観測として記事が引用しており、Foxit側の独立確認とは区別する。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2138954915066347961"]
fetched_at: "2027-01-01T17:40:34.217783+00:00"
---

# Foxit Admin Console侵害とMicrosoft Entra連携シークレットの対応

## テーマ

- Foxit Admin Consoleへの組織的なサイバー攻撃と、Microsoft Entra IDのSSO／ディレクトリ同期用クライアントシークレットに関する影響および対応。

## 著者の主張

- 記事はFoxitの説明として、攻撃者がFoxit Admin Consoleのテナント間認可脆弱性を悪用し、一部顧客の連携設定と認証情報へアクセスしたと伝える。Foxitは緊急ホットフィックスを公開したが、修正しても既存の認証情報は失効しないため、対象となる管理者にシークレットの失効、ディレクトリ同期の一時停止、アプリ権限・活動の確認、監査ログとサインインログの保存を案内した。記事によれば、シークレット削除はディレクトリ同期を止める一方、エンタープライズアプリも無効にしない限りSSOサインインは継続する。露出したシークレットでアクセス可能な情報は、アプリ権限に左右されると説明している。

## 裏取り・注意点

- これはインシデント報道記事であり、Foxitの声明・案内を記事が引用している。記事の説明では影響顧客数やアクセスデータの全範囲は未確定。Huntressによるサインイン試行数などの記載は同社の観測として引用されたもので、Foxitによる独立した確認と混同しないこと。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- The Hacker News, “Foxit Confirms Admin Console Breach, Urges Microsoft Entra Users to Revoke App Secrets” (2027-01-01). https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html

## 変更履歴

- 2027-01-01: 初回登録
