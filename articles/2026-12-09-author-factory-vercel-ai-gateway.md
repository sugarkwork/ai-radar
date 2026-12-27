---
name: "FactoryでVercel AI Gatewayのクレジットを使う"
genre: "article"
url: "https://vercel.com/changelog/use-your-ai-gateway-credits-in-factory"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "料金について、記事は推論トークンにマークアップやプラットフォーム手数料がないと説明する一方、AI Gatewayの料金資料では無料枠は対象モデルとモデル別レート制限があり、全モデル利用にはクレジット購入が必要とされる。利用可能モデルと総費用は選択モデル・チームの課金条件による。記事記載の手順・機能は独立に実機検証していない（unverified）。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/KOF97AI/status/2131169152727683177"]
fetched_at: "2026-12-27T22:20:59.664660+00:00"
---

# FactoryでVercel AI Gatewayのクレジットを使う

## テーマ

- FactoryをVercel AI Gatewayに接続し、Gateway経由でモデルを利用する設定方法。

## 著者の主張

- VercelのChangelog記事は、Factoryの個人向けFreeプランで接続を利用でき、Vercelでサインインして課金先チームを選べば、Factoryのリクエストがそのチームに請求されAPIキーを別途作成・保存しなくてよいと説明する。Chat Completions API対応のAI Gatewayモデルが利用可能と記載。これは記事の説明であり、独立実測ではない。

## 裏取り・注意点

- 記事の手順: FactoryのFreeプランを開始してデスクトップアプリまたはブラウザを開き、接続画面で「Vercel AI Gateway」を選択。Vercelの同意画面で課金対象チームをAuthorize（SSO必須チームではAuthorize with SSO）し、Allow Access後、同じチームを選んでSaveする。後から設定する場合はSettings → BYOK。Droid CLIでは同じFactoryアカウントで`/login`し、`/model`を開くとAI GatewayモデルがCustom Modelsに表示される、と記事は案内する。記事によればリクエストはチーム予算と本人のユーザー予算に計上され、Overviewとログで利用量・ルーティングを確認できる。Vercel料金資料はトークンにマークアップなしとする一方、無料枠は月額クレジットとモデル別制限があり、全モデル利用には購入クレジットが必要と説明する。したがって投稿の「全対応モデルを利用可能」は接続上の互換性の説明であり、全モデルが無料枠内で使える意味とは確認できない。実用・再現性は未確認（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Vercel公式Changelog「Use your AI Gateway credits in Factory」およびVercel AI Gateway公式料金資料。

## 変更履歴

- 2026-12-27: 初回登録
