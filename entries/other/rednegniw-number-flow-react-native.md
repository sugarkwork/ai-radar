---
name: "Number Flow React Native"
genre: "other"
url: "https://github.com/Rednegniw/number-flow-react-native"
repo: "Rednegniw/number-flow-react-native"
license: "MIT"
stars: 429
language: "TypeScript"
created: "2026-02-09"
updated: "2026-08-20"
forks: 10
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 36893
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2135324772015947954"]
fetched_at: "2026-12-22T17:32:54.005028+00:00"
---

# Number Flow React Native

## 出来ること

- READMEでは、各桁を個別に動かす数字のロール表示、デフォルトのViewベース描画とSkia描画、Intl.NumberFormatによる通貨・パーセント・単位などの書式、12時間／24時間表示やタイムスタンプ・カウントダウンに対応するTimeFlowを説明しています。Skia利用時のUIスレッド上の更新、アクセシビリティ通知とモーション低減、連続オドメーター表示も機能として挙げています。これらはREADME上の説明であり、独立した実機検証結果ではありません。

## 目的・背景

- READMEによると、React Native向けのアニメーション数値コンポーネントです。Web版NumberFlowのアニメーションパターン、イージング曲線、数字を回転させる方式を参考にした完全なReact Native再実装と説明されています。

## 依存関係

- READMEのインストール例ではnumber-flow-react-nativeとreact-native-reanimatedを導入します。デフォルトのView描画は追加依存関係なしと記載されています。Skia描画を使う場合は@shopify/react-native-skiaが必要です。

## 実行条件

- READMEにはReact Native向けのインストール例とTypeScriptの利用例があります。OSやReact Nativeのバージョン要件はREADMEに記載がありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`npm install number-flow-react-native react-native-reanimated`を実行します。Reactコンポーネントから`NumberFlow`をimportし、`value`に数値、`format`に書式、`style`に表示スタイルを指定します。例では`value={price}`と`format={{ style: "currency", currency: "USD" }}`を指定しています。

## 変更履歴

- 2026-12-22: 初回登録
