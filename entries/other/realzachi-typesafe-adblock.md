---
name: "TypeSafe Fun AdBlocker"
genre: "other"
url: "https://github.com/realZachi/typesafe-adblock"
flags: ["unverified"]
risk_notes: "作者は実用的な広告ブロッカーではないと明記。広告の見逃しや誤削除があり、トラッキング・マルウェア・動画広告への対策はない。API利用は自己負担で、具体的な料金はREADMEに記載されていない。"
repo: "realZachi/typesafe-adblock"
stars: 95
forks: 11
open_issues: 1
size_kb: 59
language: "JavaScript"
created: "2026-09-17"
updated: "2026-09-17"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2136092259921571958"]
fetched_at: "2026-12-25T01:00:41.717015+00:00"
---

# TypeSafe Fun AdBlocker

## 出来ること

- 広告らしいDOM要素を抽出し、Jevに広告かどうかを確率で判定させるChrome拡張。既定の閾値0.70以上で要素を削除する。ポップアップでハイライト表示への切り替え、閾値調整、再スキャンができる。

## 目的・背景

- コードによる候補抽出と閾値処理に、小型モデルの意味判定を組み合わせる実験用プロジェクト。作者による2026-09-17の報告では手書き候補11/11正解、テスト画面で広告8/8除去、誤削除0件。一般サイトでの性能を示す独立実測ではない。

## 依存関係

- ChromeのManifest V3拡張とTypeSafe APIキーを使用。判定にはPOST /v1/systemoneのjev-latestを指定する。バックエンドはなく、キーはchrome.storage.syncに保存される。

## 実行条件

- Chromeの開発者モードを使用。API呼び出しごとに利用料金が発生し得る。READMEによれば、ページのホスト名・タイトルと候補の要約情報がapi.typesafe.aiへ送信される。候補に入らない広告は判定できず、クロスオリジンiframeは全体を削除する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. chrome://extensions を開き、開発者モードを有効にする。
2. 「パッケージ化されていない拡張機能を読み込む」でリポジトリのフォルダーを選ぶ。
3. 拡張のポップアップにTypeSafe APIキーを入力し、Testを押す。
4. ページを開き、必要に応じてHighlight onlyで判定を確認する。

## 変更履歴

- 2026-12-25: 初回登録
