---
name: "ShipFree V2"
genre: "other"
url: "https://github.com/revokslab/ShipFree"
repo: "revokslab/ShipFree"
license: "MIT"
stars: 1714
language: "TypeScript"
created: "2025-02-01"
updated: "2026-10-17"
forks: 471
open_issues: 9
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3707
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載に基づく紹介で、実際の動作や再現性は未確認。READMEではテンプレート本体を無料と説明する一方、テンプレートのプレミアム版販売機能も記載されている。投稿文の「zero cost to start」は費用条件の詳細がREADMEから確認できないため、費用が一切かからないとは確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xTekki/status/2133351470850339117"]
fetched_at: "2026-12-26T06:16:14.129711+00:00"
---

# ShipFree V2

## 出来ること

- READMEはShipFreeをShipFastの無料代替テンプレートと説明し、SEO、Better-Authによる認証、Stripe・Polar・Autumn Billing・Dodo Payments・Commet・Creemの決済連携、Resend・Postmark・Plunk・Nodemailerによるメール送信、Next.js・TailwindCSS・BaseUIのUI、Drizzle ORMとPostgresを挙げている。next-intlによる国際化は英語・フランス語・スペイン語を標準対応として記載。

## 目的・背景

- READMEによると、ShipFreeはShipFastの無料代替として、SaaS開発を簡素化・効率化する目的で作られたテンプレート。

## 依存関係

- README記載の技術・連携先はNext.js、Bun、Stripe、Drizzle ORM、Postgres、TailwindCSS、BaseUI、Better-Auth、next-intl、および決済・メールプロバイダー各種。利用に必要な各サービスのアカウントや環境変数の全条件は、提示されたREADME本文だけでは確認できない。

## 実行条件

- READMEはBunをランタイムおよびパッケージマネージャーとして挙げている。対応OS、必要なバージョン、完全なセットアップ条件は提示されたREADME本文に記載がなく不明。

対応言語: README記載のi18n標準対応言語は英語、フランス語、スペイン語。（出典: https://github.com/revokslab/ShipFree）
日本語対応: READMEが標準対応として明記するのは英語・フランス語・スペイン語。日本語の標準対応は記載されておらず、追加ロケール手順はあるが、日本語用翻訳の同梱は確認できない。（出典: https://github.com/revokslab/ShipFree）

## 最短手順

- READMEの国際化手順では、`i18n/routing.ts` の `locales` に言語コードを追加し、`messages/` に翻訳JSONを作り、`components/language-switcher.tsx` の `localeNames` に表示名を加える。プレミアム購入機能を削除する場合は、READMEが列挙する関連フォルダー・ファイル、価格ページのimportとボタン、`config/env.ts` と `.env` の `PREMIUM_PURCHASE_` 変数、Stripe側のWebhook設定を削除・更新するよう案内している。

## 変更履歴

- 2026-12-26: 初回登録
