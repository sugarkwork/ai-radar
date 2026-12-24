---
name: "RevenueCat PaywallsのExit Offerの設定方法とApp Review上の注意"
genre: "article"
url: "https://www.revenuecat.com/blog/engineering/exit-offers-in-revenuecat-paywalls"
published: "2026-03-06"
flags: ["unverified"]
risk_notes: "記事はRevenueCatによる説明で、コンバージョンや収益の改善効果を独立に実測した資料ではない。元投稿にある「一度だけ50%割引」「5分後の再通知」「イラクでの初回購入」などの個別設定・結果は、この記事では確認できない。iOSの審査リスクは記事公開時点の著者の説明であり、審査結果を保証しない。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136045374062416230"]
fetched_at: "2026-12-24T20:24:31.917652+00:00"
---

# RevenueCat PaywallsのExit Offerの設定方法とApp Review上の注意

## テーマ

- RevenueCat PaywallsのExit Offer（メインのペイウォールを閉じようとした利用者に代替オファーを表示する機能）の概要、設定方法、対応する表示API、およびApp Store審査に関する注意点。

## 著者の主張

- RevenueCatのCharlie Chapmanは、割引プランや異なる契約期間などのExit Offerで、購入せずに離脱しようとする利用者に別の選択肢を提示できると説明する。DashboardのPaywall Builderで別のOfferingをExit Offerとして指定でき、対応する表示方法を使えばコード変更なしで利用できるという。RevenueCatは、iOSでは審査拒否の報告があるため慎重に扱い、Androidでの検討を勧めている。これらは記事におけるRevenueCatの説明・推奨であり、独立した効果測定ではない。

## 裏取り・注意点

- RevenueCat公式ドキュメントでも、Exit Offer用OfferingとPaywallを用意してメインPaywallに設定する手順、およびiOS・クロスプラットフォームではpresentPaywallまたはpresentPaywallIfNeeded、AndroidではPaywallDialogまたはPaywallActivityを使う条件が確認できる。埋め込み型のPaywallView等では動作しないとされる。元投稿にある一度限りの50%割引、5分後の再通知、個別アプリの初回購入や価格設定はこの記事から確認できない。実用・再現性や収益効果の独立検証は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- RevenueCat公式記事「Exit Offers in RevenueCat Paywalls」およびRevenueCat公式ドキュメント「Create an in-app paywall」「Display an in-app paywall」。

## 変更履歴

- 2026-12-24: 初回登録
