---
name: "Google Antigravity Apps：Cloud Runへのデプロイ、Starter Tierの手順と制限"
genre: "article"
url: "https://flaviocopes.com/antigravity-apps/"
published: "2026-12-27"
flags: ["unverified"]
risk_notes: "著者はライブアプリをデプロイしていないと明記しているため、記事中の操作結果や所要時間は独立実測ではない。Starter Tierの利用にはアカウント活動状況と対応地域の条件もある。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137341129050009866"]
fetched_at: "2026-12-28T02:09:27.751384+00:00"
---

# Google Antigravity Apps：Cloud Runへのデプロイ、Starter Tierの手順と制限

## テーマ

- Google Antigravity Appsを使い、Remote AgentsからGoogle Cloud RunへWebアプリをデプロイする方法と、無料Starter Tierの適用条件・制限を解説する記事。

## 著者の主張

- 著者は、Remote Agentsの会話からアプリをCloud Runへ配置し、`.cloud.run`のHTTPS URLを得られると説明。必要に応じてFirestore、Firebase Authentication、Firebase SQL Connectを組み合わせられるとしている。記事にはRemoteでの開始、Google Cloud接続、デプロイ依頼、規約とプロジェクトの確認、返されたURLの確認という流れがある。著者自身はライブアプリをまだデプロイしていないと明記している。

## 裏取り・注意点

- Google公式ドキュメントも、Remote Agentsからのデプロイ手順、個人Google AI ProまたはUltraアカウントの要件、Starter Tierの最大10アプリ共有枠、カード不要、対応サービスを掲載している。公式資料によればStarter Tierは過去または現在の有料Cloud Billingアカウントがある場合は利用できず、アカウント活動状況と対応地域の条件もある。ローカルセッションから直接デプロイはできない。記事の著者による実機デプロイ検証はなく、ここに記載した内容は手順・条件の資料照合であり、実運用結果の独立確認ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文：[Flavio Copes, Google Antigravity Apps: free Cloud Run hosting, setup, and limits](https://flaviocopes.com/antigravity-apps/)。手順・提供条件の照合：[Google Antigravity Docs, Deploy and host apps](https://antigravity.google/docs/apps/)。

## 変更履歴

- 2026-12-28: 初回登録
