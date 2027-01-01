---
name: "Kitesurf"
genre: "link-service"
url: "https://kitesurf.dev/"
pricing: "freemium"
pricing_detail: "公式プレイグラウンドはアカウントなしで試せると案内。自前のCloudflare Workersへデプロイする場合はWorkers Paidプランが必要。"
signup_required: false
flags: ["unverified"]
risk_notes: "投稿にある38ページの性能比較値、WPTの通過数、Playwright対応範囲、および動画・WebGL・ログイン状態・ボット対策への制約は、今回確認した公式ページでは裏付けられなかったため掲載しない。Cloudflare公式は実験的なエンジンと説明している。Cloudflare Workersへ自前デプロイする場合はWorkers Paidプランが必要。"
type: "link"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/mingzi206/status/2138899710970900500"]
fetched_at: "2027-01-01T19:07:00Z"
---

# Kitesurf

## 目的

- AIエージェント向けの実験的なステートレス・ブラウザーエンジン。

## 何ができるか

- Cloudflare Workers上でページを取得し、JavaScriptを実行してレイアウト・描画する。公式サイトではページのHTML、スクリーンショット、PDFの表示・取得を案内し、Chrome DevTools Protocol（CDP）対応を説明している。公開プレイグラウンドを利用できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 料金

- 公開プレイグラウンドはアカウントなしで試せる。Cloudflareアカウントへ自前デプロイする場合はWorkers Paidプランが必要。

## 登録の要否

- 公開プレイグラウンドの利用に登録は不要。自前デプロイにはCloudflareアカウントが必要。

## 変更履歴

- 2027-01-01: 初回登録
