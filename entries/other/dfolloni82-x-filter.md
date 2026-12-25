---
name: "x-filter"
genre: "other"
url: "https://github.com/dfolloni82/x-filter"
repo: "dfolloni82/x-filter"
license: "MIT"
stars: 13
language: "JavaScript"
created: "2026-12-16"
updated: "2026-12-16"
forks: 2
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 26
archived: false
flags: ["unverified"]
risk_notes: "API利用はTypeSafeアカウントに課金される。料金はREADMEに記載なし。APIキーは.envに平文で保存され、投稿本文・投稿者名・引用投稿・設定した条件がTypeSafeへ送信される。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133555451505648075"]
fetched_at: "2026-12-25T04:25:09.015650+00:00"
---

# x-filter

## 出来ること

- Xのホームタイムラインで、見たい話題と見たくない話題・人物を指定し、Jevの判定に応じて投稿を折りたたむ。折りたたんだ投稿はクリックで再表示できる。検索・プロフィール・会話は対象外。

## 目的・背景

- Xが表示する投稿から不要なものを減らすための拡張。READMEによると、新しい話題を推薦する機能はなく、AIの誤判定も起こりうる。判定失敗時は投稿を表示したままにし、30件連続で非表示になると確認を求めて停止する。

## 依存関係

- Jev（TypeSafe）のAPIキーが必要。コードは依存ライブラリなしのJavaScript。専用サーバー、データベース、ビルド工程は不要とREADMEに記載されている。

## 実行条件

- Chrome 123以降。Chromeの拡張機能画面でデベロッパーモードを有効にする。APIキーは.envに保存されるため、共有時は同ファイルを除外する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得し、.env.exampleを.envにコピーする。
2. TypeSafeコンソールでキーを作り、TYPESAFE_API_KEYに設定する。
3. chrome://extensionsでデベロッパーモードを有効にし、「パッケージ化されていない拡張機能を読み込む」から取得したフォルダを選ぶ。
4. x.com/homeを開き、拡張のパネルでQuero ver（見たい内容）またはNão quero ver（見たくない内容）を入力して保存する。
5. 投稿が消えすぎる場合はRigor do filtroをMostra mais側に動かす。

## 変更履歴

- 2026-12-25: 初回登録
