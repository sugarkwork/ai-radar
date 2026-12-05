---
name: "httpSMS"
genre: "other"
url: "https://github.com/NdoleStudio/httpsms"
repo: "NdoleStudio/httpsms"
license: "AGPL-3.0"
stars: 6387
language: "Go"
created: "2022-05-29"
updated: "2026-11-24"
forks: 1177
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 45057
archived: false
flags: ["unverified"]
risk_notes: "暗号化や送信機能の実機検証は未実施。READMEはAES-256によるエンドツーエンド暗号化を説明しているが、その有効性は独立確認していない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ruyi3699/status/2119974574351585408"]
fetched_at: "2026-11-26T16:23:13.797109+00:00"
---

# httpSMS

> 出典の確認日時: 2026-11-26 16:22 UTC ～ 2026-11-26 16:23 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Android phoneをSMSゲートウェイとしてHTTP API経由でSMSを送受信する。受信SMSを指定したWebhookへ転送でき、送信レート制限やメッセージ有効期限も設定できるとREADMEは説明している。

## 目的・背景

- 作者は、仮想電話番号を購入できない国でも携帯電話を使ってAPIからSMSを送受信する方法を求めて開発したと述べている。

## 依存関係

- セルフホスト構成ではFirebase Cloud Messaging、Firebase Authentication、SMTPメールサービス、Cloudflare Turnstileを設定する。Android端末へのアプリ導入も必要。

## 実行条件

- AndroidアプリをインストールしたAndroid phoneが必要。セルフホストではFirebase等の外部サービス設定が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のセルフホスト手順に従い、Firebase、SMTPメールサービス、Cloudflare Turnstileを設定し、コードを取得して環境変数を設定後にビルド・起動する。Androidアプリもビルドして端末に導入する。

## 変更履歴

- 2026-12-05: 初回登録
