---
name: "Build and publish live web apps straight from Antigravity!"
genre: "article"
url: "https://discuss.ai.google.dev/t/build-and-publish-live-web-apps-straight-from-antigravity/218876"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "告知記事ではStarter Tierの地域・アカウント適格条件の詳細が省略されている。公式ガイドによると、利用には対応地域に加えてアカウント活動状況や過去・現在のCloud Billing利用状況などの条件がある。Firestoreの日次クォータなど、Starter Tier固有の制限もあるため、利用前に公式ガイドを確認すること。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/TiagerBao/status/2138494626252349461"]
fetched_at: "2026-12-31T22:53:09.520495+00:00"
---

# Build and publish live web apps straight from Antigravity!

## テーマ

- Google AntigravityのRemote AgentsからWebアプリを作成・公開する「Antigravity Apps」の告知。

## 著者の主張

- 投稿者は、チャット内でCloud Runへのホスティング、`.cloud.run` URL、Cloud Firestore、Firebase AuthenticationによるGoogleログインをまとめて設定できると説明している。CLIでは`agy --remote-agent`でRemote Agentsを開始し、`/plugin`からGoogle Cloud: Antigravity Appsに接続する手順を案内。個人のGoogle AI Pro/Ultraアカウント向けに、条件を満たせば最大10個の無償アプリを利用でき、カード登録は不要としている。

## 裏取り・注意点

- Google Antigravity公式ガイドは、Remote Agentsでアプリ作成・公開を依頼し、同じ個人GoogleアカウントでGoogle Cloud: Antigravity Appsに接続する手順を記載。CLIでは`agy --remote-agent`で開始し、`/plugin`から接続する。ガイドはStarter Tierの対象を個人のGoogle AI Pro/Ultraに限定し、Free、Google AI Plus、職場・学校アカウントは対象外としている。無償枠はStarter Tierプロジェクトあたり最大10アプリ、サービスごとの最大1インスタンスなどの制約がある。実際のデプロイや利用条件は検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料: [Google AI Developers Forumの告知](https://discuss.ai.google.dev/t/build-and-publish-live-web-apps-straight-from-antigravity/218876)。手順・適格条件・制限の照合: [Google Antigravity公式ガイド](https://antigravity.google/docs/apps/)。

## 変更履歴

- 2027-01-01: 初回登録
