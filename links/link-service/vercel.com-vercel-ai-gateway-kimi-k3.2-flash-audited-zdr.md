---
name: "Vercel AI GatewayでKimi K3.2 FlashがAudited ZDR経由で利用可能に"
genre: "link-service"
url: "https://vercel.com/changelog/kimi-k3-2-flash-now-available-on-audited-zdr-in-ai-gateway"
pricing: "paid"
pricing_detail: "推論料金は入力$0.30/100万token、出力$1.20/100万token、キャッシュ入力$0.006/100万token。Vercelは推論にマークアップやプラットフォーム手数料を加えない。Audited ZDRのチーム全体適用は別途$0.10/請求対象1,000リクエスト。AI Gatewayには月$5のクレジットを含む無料枠があるが、公式モデル一覧では本モデルはFree Credit対象外。"
signup_required: true
flags: ["unverified"]
risk_notes: "Audited ZDRはチーム全体の設定で、per-request指定には対応しない。Standardには独立監査を経ていない一部の事業者も含まれ得る。Strictは独立監査済み事業者のみを許可する。ZDRの適用範囲はモデル、プロバイダー、ツール等で異なるため、送信データの条件は個別に確認が必要。"
type: "link"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/twryunosuke/status/2138577654710517896"]
fetched_at: "2027-01-01T12:01:51Z"
---

# Vercel AI GatewayでKimi K3.2 FlashがAudited ZDR経由で利用可能に

## 目的

- AI GatewayでKimi K3.2 Flashを呼び出す際、Audited ZDRのルーティング対象プロバイダーに限定するための提供告知。

## 何ができるか

- 公式変更履歴によると、モデルID `moonshotai/kimi-k3.2-flash` をAudited ZDRのStandardおよびStrictモードで利用でき、対象プロバイダー内でルーティングとフェイルオーバーを行う。非ZDRエンドポイントへのフォールバックはない。Audited ZDRはチーム設定で有効にする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- 公式告知の推論単価は入力$0.30/100万token、出力$1.20/100万token、キャッシュ入力$0.006/100万token。推論へのマークアップ・プラットフォーム手数料はなし。Audited ZDRのチーム全体適用は$0.10/請求対象1,000リクエスト。利用資格は有料Pro（トライアル中を除く）またはEnterprise、あるいはHobby/Proトライアルで購入済みAI Gatewayクレジットか有効なToken Passがあるチーム。

## 登録の要否

- 利用にはVercelチームのAI Gateway設定とAPI認証が必要。公式資料はAPIキーを使ったリクエストを前提としている。アカウント作成の詳細条件はこの告知には記載されていない。

## 変更履歴

- 2027-01-01: 初回登録
