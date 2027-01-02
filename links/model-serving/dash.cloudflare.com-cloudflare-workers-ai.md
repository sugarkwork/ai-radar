---
name: "Cloudflare Workers AI"
genre: "model-serving"
url: "https://dash.cloudflare.com/"
pricing: "freemium"
pricing_detail: "Workers Freeは1日10,000 Neuronsまで無料。日次枠超過分を利用するにはWorkers Paidが必要で、超過分は1,000 Neuronsあたり$0.011。一部モデルはWorkers Paidまたは前払いAI Gatewayクレジットが必要。"
signup_required: true
flags: ["unverified"]
risk_notes: "投稿の「テキストでは最大300リクエスト/分」は確認した公式資料で裏付けられず、登録内容には含めていない。Free枠内でも一部モデルには有料プランまたは前払いクレジットが必要。"
type: "link"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/MarkoKrulc/status/2130415479478989167"]
fetched_at: "2027-01-02T00:24:58Z"
---

# Cloudflare Workers AI

## 目的

- CloudflareアカウントのWorkers AIダッシュボード。REST APIなどからCloudflare上のAIモデルを利用する際の管理・設定先。

## 何ができるか

- 公式REST APIガイドでは、ダッシュボードでWorkers AI API tokenとAccount IDを取得し、認証付きリクエストでモデルを実行する手順が示されている。利用可能モデルはモデルカタログおよびプラン条件による。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- Workers Freeは1日10,000 Neuronsまで無料。日次枠は00:00 UTCにリセットされ、超過時は追加の処理がエラーになる。Workers Paidでは無料枠を超えた分が1,000 Neuronsあたり$0.011。一部モデルは有料プランまたは前払いAI Gatewayクレジットが必要。

## 登録の要否

- Cloudflareアカウントが必要。REST API利用にはAccount IDとAPI tokenも必要。

## 変更履歴

- 2027-01-02: 初回登録
